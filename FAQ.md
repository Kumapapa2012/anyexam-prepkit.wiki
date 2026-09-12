# FAQ・トラブルシューティング

## 起動・ビルド

### `RuntimeError: カートリッジを特定できません（N件）。CARTRIDGE_DIR を設定してください。`

`CARTRIDGE_DIR` 未設定時、サーバーは `cartridges/` 配下で `cartridge.json` を持つディレクトリを探し、
**ちょうど1つでなければ**このエラーで起動を止める。

```bash
CARTRIDGE_DIR=cartridges/my-exam python core/server/app.py
```

```powershell
$env:CARTRIDGE_DIR = "cartridges/my-exam"
python core/server/app.py
```

件数が 0 の場合は、`cartridge.json` の置き場所が間違っている
（`cartridges/<id>/cartridge.json` である必要がある）。

### 画面が「問題データを読み込めませんでした。再読み込みしてください。」で止まる

`Cartridge.load()` が `/cartridge/cartridge.json` か `/cartridge/questions.json` の取得に失敗している。

1. **`dist/` を作ったか**。`dist/` はコミットされていないので、初回は必ずビルドが要る
   ```bash
   python core/tools/build_cartridge.py cartridges/<id>
   ```
2. `CARTRIDGE_DIR` が意図したカートリッジを指しているか
3. ブラウザの開発者ツール → Network で `/cartridge/cartridge.json` の応答（404 かどうか）を確認

### `問題ファイルが見つかりません: data/q-*.json`

`build.sources` の glob が1件もマッチしていない。カートリッジディレクトリからの相対パスで、
実際のファイル名と合っているか確認する。

### `⚠ メディアが見つかりません（N件）`

ビルドは失敗しないが、そのメディアは配信・先読みの対象外になる。原因は次のいずれか。

| メッセージ | 原因 |
|---|---|
| `assets/foo.png` | ファイルが実在しない（綴りミス、置き場所違い） |
| `assets/foo.png（カートリッジ内の相対パスではありません）` | 絶対パス、`://` を含む URL、`..` を含むパス |

`src` はカートリッジルートからの相対パス（例 `assets/foo.png`）で書く。
外部 URL は使えない（フロント側の `safeSrc()` でも拒否される）。

## カートリッジ・問題データ

### 問題に `section` を書いたのに、ビルドログで「キーワード分類」に数えられる

問題の `section` は、**`cartridge.json` の `sections` に存在するコードのときだけ**採用される。
存在しないコードは無視されてキーワード分類へ落ちる。セクションコードの綴りを確認する。

分類の優先順位は [ビルドパイプライン](Build-Pipeline) を参照。

### 訳文を指定したのに「訳文適用: 0 問」になる

- 訳文ファイルのキーが問題 ID と一致していない（キーは**文字列としての問題 ID**）
- `build.translations` は**配列**。文字列を直接書いていないか確認する
  ```json
  "translations": ["data/ja.json"]
  ```
- 選択肢の訳は、**元の選択肢と要素数が一致するときだけ**適用される（問題文・解説とは独立）

### `build.labels` を書いたらビルドが `TypeError: unsupported operand type(s) for /` になる

`labels` / `answerOverrides` / `explanationOverrides` の値は
**マップそのものではなくファイルパス**。

```json
"build": { "labels": "data/labels.json" }
```

`data/labels.json` の中身がマップ。

```json
{ "1001": "tech", "1002": "manage" }
```

（README では「`{問題ID: セクションコード}`」と書かれているが、実装はファイルパスを期待する。）

### 本番モードでセクションの比率どおりに出題されない

`pickRatio()` はセクションごとに `Math.round(問題数 × ratio)` 問を抜き出すが、
**そのセクションの在庫が足りなければ他セクションから補充される**。
セクション別問題数（ビルドログの表）が、本番出題数 × 比率を満たしているか確認する。

`ratio` の合計が 1.0 でない場合も想定外の配分になる。

### 複数選択で全部選んでも不正解になる

`multi` は**集合の完全一致**でしか正解にならない。選びすぎも誤答。
正解の個数はアプリに表示されないので、`question` に「（3つ選択）」のような指示を書くこと。

### 動画がオフラインで再生できない

`build.precacheMaxBytes`（既定 2MB）を超えるファイルは先読みされない。
ビルドログに次の行が出ていれば対象外になっている。

```
    先読み対象外（3072 KB）: assets/lecture.mp4
```

対処は次のいずれか。

- 動画を 2MB 以下に再エンコードする
- `cartridge.json` の `build.precacheMaxBytes` を上げる（初回起動が重くなる）
- オンライン専用と割り切る

### 問題を差し替えたら過去の成績が変な問題に紐付いた

`records.qid` はカートリッジの問題 ID をそのまま保持している。
**問題 ID を再利用すると、以前その ID だった問題の成績を引き継いでしまう。**
問題を入れ替えるときは新しい ID を振ること（→ [運用](Operations)）。

## 画面・動作

### フロントを変更したのに反映されない

Service Worker のキャッシュが残っている。`core/app/sw.js` の版数を上げる。

```js
const CACHE = 'quiz-v16';   // → 'quiz-v17'
```

開発中に手早く確認したいだけなら、開発者ツールの Application → Service Workers で
「Update on reload」を有効にするか、Unregister してからリロードする。

### 音が鳴らない

効果音は Web Audio で合成しており、ブラウザの自動再生制限で
**最初のユーザー操作までは `AudioContext` が起動しない**。画面をタップ・クリックしてから確認する。
端末側のミュート設定も確認する。

### 連続日数（ストリーク）がずれる

日付判定は**端末のローカルタイムゾーン**で行い、その文字列（`YYYY-MM-DD`）をそのまま保存する。
サーバーは日付を計算しない。タイムゾーンの異なる端末を行き来すると、連続日数がずれ得る。

なお「今日まだ未達成」の場合、昨日までの連続を「継続中」として数える仕様
（バッジが薄く表示され `（今日もやろう！）` が付く）。

### オフラインで解いた分が記録に残らない

**仕様どおり**。記録はサーバーの SQLite のみで、オフライン記録はサポートしていない。
学習画面は Service Worker でオフライン表示できるが、`/api/` はキャッシュされない。

## 認証・運用

### 再起動したら全員ログアウトになった

`SECRET_KEY` が未設定だと、起動のたびにランダムな署名鍵が生成される。
本番では固定の長いランダム値を設定する。

```bash
python -c "import secrets;print(secrets.token_hex(32))"
```

複数インスタンスで動かす場合も**全台で同じ値**が要る。

### `403 デモモードでは新規登録できません`

`DEMO_MODE=1` で動いている。デモモードでは新規登録が塞がれ、
「デモ開始」ボタンで使い捨てユーザーを作る運用になる。通常の登録をさせたいなら `DEMO_MODE` を外す。

### デモモードで作ったユーザーに再ログインできない

**仕様どおり**。パスワードはランダム生成され、クライアントには返されない。
セッションが切れるとそのユーザーには戻れず、成績も辿れなくなる。

### パスワードを忘れたユーザーがいる

リセット用の画面は無い。運用側で SQLite を直接更新する（→ [運用](Operations)）。

### ユーザーを削除したら記録が残った

外部キー制約が無いので、`profiles` を消しても `records` / `activity` は残る。
3テーブルまとめて削除する（→ [運用](Operations)）。

### Cloud Run にデプロイしたら成績が消えた

Cloud Run のファイルシステムは揮発性で、インスタンスの入れ替えやスケールアウトで
SQLite ごと失われる。`deploy/cloudrun/compose.yaml` は `DEMO_MODE=1` の
**デモ用途を前提**にしている。成績を残す運用には永続ストレージが要る（→ [デプロイ](Deployment)）。

### サブパスで公開したら API が 404 になる

`URL_PREFIX` を設定する（`index.html` に `window._API_BASE` が注入され、フロントの
API・カートリッジ取得先が揃う）。あわせて `COOKIE_PATH` をサブパスに合わせる。
→ [デプロイ](Deployment)

## それでも解決しない

- サーバー側：`docker compose logs -f quiz`（またはコンソール出力）
- クライアント側：ブラウザの開発者ツール Console / Network
- 再現手順を添えて [Issue](https://github.com/Kumapapa2012/anyexam-prepkit/issues) へ
