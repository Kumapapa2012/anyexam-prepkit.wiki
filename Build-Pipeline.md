# ビルドパイプライン

`core/tools/build_cartridge.py` は、カートリッジの手書きデータを
アプリが配信する `dist/` に変換する唯一のビルダー。試験非依存。

```bash
python core/tools/build_cartridge.py cartridges/<id>
```

引数はカートリッジのディレクトリ（`cartridge.json` を含むもの）。

## Extensionを含むビルド

`extensions` の宣言があれば、指定した単一JSモジュールとCSSを `dist/extensions/` へコピーし、
先読み対象に追加する。`apiVersion` は `1`。外部URLや親ディレクトリ参照は使わず、
リソースをカートリッジ内の `extensions/` 配下に置く。JSの依存ファイルの自動収集・バンドルは行わない。

`build.extensionData` は `{名前: JSONファイルの相対パス}` を受け取り、読み込んだJSONを
配信用 `cartridge.json` の `extensionData[名前]` に格納する。内部形式はカートリッジが定義し、
問題IDの有効性・件数・重複は問題選択Hookの実行時に検証する。
元データのパスや `build` 自体は配信設定から除外するが、JSONの内容はブラウザーへ配信される。

設定・Hook・CSSを変更したら再ビルドが必要。実装例とロード順は
[Cartridge Extensions](Cartridge-Extensions) を参照。

## 処理の流れ

```
cartridge.json を読む
   └─ sections（必須） / build（任意）を取り出す
   └─ fallback = build.fallbackSection、無ければ sections の先頭キー

補助データを読む（いずれも build に指定があるときだけ）
   ├─ labels               … 分類ラベル      {qid: section}
   ├─ answerOverrides      … 正解の差し替え  {qid: [key,…]}
   ├─ explanationOverrides … 解説の差し替え  {qid: "text"}
   └─ translations[]       … 訳文（qid 単位でマージ。後のファイルが優先）
   ※ すべて _ 始まりのキーは除去される（strip_meta）

build.sources の glob にマッチした問題ファイルをファイル名順に読む
   └─ 1件も無ければエラー終了

各問題について
   ├─ セクションを決定（後述の優先順位）
   ├─ quiz  = 元ファイル名（拡張子なし）を付与
   ├─ section を付与
   ├─ answerOverrides があれば correct を置換
   ├─ explanationOverrides があれば explanation と explanationHtml を置換
   └─ translations があれば question_ja / choices[].text_ja / explanation_ja を合成

メディアを処理
   ├─ media / explanationMedia / choices[].media から src と poster を収集（重複なし・出現順）
   ├─ パスの妥当性と実在を検証（不正・欠落は警告）
   ├─ precacheMaxBytes 以下のものだけ先読み一覧に入れる
   └─ build.assets ディレクトリを dist/ へ丸ごとコピー（コピー前に出力先を削除）

dist/ を出力
   ├─ cartridge.json        … build キーを除去 + count + assets（先読み一覧）
   ├─ questions.json        … {count, questions:[…]}（統合済み全問題）
   └─ manifest.webmanifest  … app セクションから生成
```

## セクション決定の優先順位

問題1つにつき、次の順で最初に決まったものが採用される。

| 優先 | 条件 | 出典 |
|---|---|---|
| 1 | 問題 ID が `build.labels` のラベルファイルにある | ラベルファイル |
| 2 | 問題自身の `section` が `sections` に存在するコード | 問題ファイル |
| 3 | 重み付きキーワードによる自動分類（`classify()`） | `build.keywords` |
| 4 | 上記すべて 0 点 | `build.fallbackSection` |

> 問題自身の `section` が `sections` に**無いコード**だった場合は無視され、
> キーワード分類へ落ちる。セクションコードの綴りミスが「なぜかキーワード分類される」形で
> 現れるので、ビルドログの内訳で確認するとよい。

### キーワード分類（`classify()`）

判定対象は `question + " " + explanation + " " + 全選択肢の text` を連結した文字列。
**小文字化して部分一致**を取り、セクションごとに重みを合計して最高点を採用する。
全セクションが 0 点なら `fallbackSection`。

```json
"keywords": {
  "manage": [["プロジェクト", 3], ["工程", 2], ["WBS", 5]],
  "strat":  [["経営", 3], ["ROI", 5]]
}
```

`sections` に存在しないセクションコードのエントリは無視される。

分類が意図どおりか確かめるには、問題を1行ずつ眺められるダンプツールを使う。

```bash
python core/tools/dump_for_classify.py cartridges/my-exam/data/q-tech.json
python core/tools/dump_for_classify.py cartridges/my-exam/data/q-tech.json 500   # 解説の表示文字数
```

出力（問題ID / 問題文 / 選択肢 / 解説を各1行に圧縮）:

```
### q-tech  (20問)
[1001] Q: 2進数 1011 を10進数で表したものはどれか。
   A: 9 / 11 / 13 / 15
   E: 8+0+2+1 = 11。
```

## メディアの検証

`check_media()` が次を弾く（`⚠ メディアが見つかりません` として一覧表示）。

- 絶対パス（`/` で始まる）
- スキーム付き URL（`://` を含む）
- パス要素に `..` を含むもの
- ファイルが実在しないもの

弾かれたメディアは先読み一覧に載らない。**ビルド自体は失敗しない**ので、
警告が出たら必ず確認すること。

### 先読み（precache）の閾値

`build.precacheMaxBytes`（既定 2097152 = 2MB）以下のファイルだけが
`dist/cartridge.json` の `assets` に載り、起動後に Service Worker へ先読みされる。
超えたものはログに出る。

```
    先読み対象外（3072 KB）: assets/lecture.mp4
```

配信自体はされるので、オンラインなら通常どおり再生できる。オフラインでは再生できない。

## 出力

### `dist/cartridge.json`

`cartridge.json` から `build` を除いたものに、次の2つを足したもの。

| キー | 内容 |
|---|---|
| `count` | 統合後の総問題数 |
| `assets` | 先読み対象メディアの `src` 一覧 |

### `dist/questions.json`

```json
{ "count": 60, "questions": [ /* 全問題（quiz / section 付与済み） */ ] }
```

インデントなしで出力される（配信サイズを抑えるため）。

### `dist/manifest.webmanifest`

`app` セクションから生成される PWA マニフェスト。
`start_url` (`./index.html`) / `scope` (`./`) / `display` (`standalone`) /
`orientation` (`portrait`) / `icons`（`core/app/icons/` の SVG 2点）は固定値。

### `dist/<build.assets>/`

`assets` ディレクトリの丸ごとコピー。**コピー前に出力先が削除される**ので、
`dist/assets/` に手で置いたファイルは消える。

## ビルドログの読み方

```
分類: ラベル 0 問 / 問題ファイル指定 60 問 / キーワード分類 0 問
解説オーバーライド適用: 0 問
訳文適用: 0 問
メディアをコピー: 17 ファイル → dist/assets/
問題から参照されているメディア: 17 件（先読み 17 件 / 上限 2048 KB）
✓ ビルド完了: 全60問 → .../cartridges/sample-exam/dist
セクション                        問題数     実比率     目標
--------------------------------------------------
単一選択問題                    20   33.3%    33%
複数選択問題                    20   33.3%    33%
画像問題                      10   16.7%    17%
音声動画問題                    10   16.7%    17%
```

| 行 | 見るべきところ |
|---|---|
| `分類:` | 意図した内訳になっているか。`section` を全問に書いたのに「キーワード分類」が0でないなら綴りミスの疑い |
| `訳文適用:` | 訳文ファイルを指定したのに 0 なら、問題 ID のキーが合っていない |
| `メディアをコピー` | `dist/assets/` へ入ったファイル数（**参照されていないファイルも含む**） |
| `参照されているメディア` | 問題から実際に参照されている件数。先読み件数との差が「2MB 超で先読み対象外」の数 |
| セクション表の「問題数」 | バンクの内訳。本番モードの出題数×目標比率を満たす在庫があるか |
| 「実比率」と「目標」 | 一致していなくてよい。目標は本番モードの出題比率 |

## いつビルドするか

- 問題ファイル・`cartridge.json`・`assets/` を変更したとき（**毎回**）
- 初回セットアップ時（`dist/` はコミットされていない）
- Docker イメージのビルド時（`Dockerfile` の `RUN python core/tools/build_cartridge.py …` が自動実行）

フロントエンド（`core/app/`）だけを変更した場合、ビルドは不要。
代わりに `core/app/sw.js` の `CACHE` 版数を上げる（→ [運用](Operations)）。

## 関連

- [cartridge.json リファレンス](Cartridge-Reference)
- [問題ファイルの形式](Question-Format)
- [FAQ](FAQ)
