# `cartridge.json` リファレンス

カートリッジの唯一の設定ファイル。手で編集する。
`cartridges/<id>/cartridge.json` に置き、`build_cartridge.py` が読む。

追加仕様の `extensions`、`build.extensionData`、`reference`、
`session.recordTiming` / `examAudioPlays` / `notice`、および `exam` の表示設定は
[Cartridge Extensions](Cartridge-Extensions) にまとめている。設定例・省略時の動作もそちらを参照。
以下のサンプルは拡張を使わず、そのまま動作する。

> **書式について**：JSON なのでコメントは書けない。ただし
> **`_` で始まるキーはビルド時に除去される**（`build_cartridge.py` の `strip_meta()`）ので、
> `"_memo": "…"` のようにメモを残せる。これは補助データファイル（ラベル・訳文など）でも同じ。

## 全体像（サンプル試験の実物）

`cartridges/sample-exam/cartridge.json`:

```json
{
  "id": "sample-exam",
  "app": {
    "title": "サンプル試験",
    "headingHtml": "サンプル<br/>試験",
    "subtitle": "このフレームワークでできることの見本",
    "shortName": "サンプル",
    "description": "単一選択・複数選択・画像・音声動画をひととおり収めたサンプル試験",
    "lang": "ja",
    "themeColor": "#58cc02",
    "backgroundColor": "#ffffff"
  },
  "exam": { "passRate": 0.6, "questionCount": 30, "timeLimitSec": 3600 },
  "session": { "normalLength": 10 },
  "sections": {
    "single": { "name": "単一選択問題", "ratio": 0.3333 },
    "multi": { "name": "複数選択問題", "ratio": 0.3333 },
    "image": { "name": "画像問題", "ratio": 0.1667 },
    "av": { "name": "音声動画問題", "ratio": 0.1667 }
  },
  "build": {
    "sources": "data/q-*.json",
    "assets": "assets",
    "fallbackSection": "single",
    "keywords": {}
  }
}
```

`build` 以外のキーはそのまま `dist/cartridge.json` に入り、ブラウザへ配信される。
**`build` はビルド時にだけ使われ、クライアントへは配信されない。**

---

## `id`

カートリッジ識別子。ディレクトリ名と揃える。

## `app` — ブランディングと PWA マニフェスト

反映先は `core/app/js/cartridge.js` の `Cartridge.apply()` と、
ビルド時に生成される `dist/manifest.webmanifest`（`build_manifest()`）。

| キー | 必須 | 反映先 |
|---|---|---|
| `title` | ○ | `document.title`、マニフェストの `name`。未設定時は `id` |
| `headingHtml` | | ホーム画面の見出し。**HTML を書ける**（改行は `<br/>`）。未設定なら `title` |
| `subtitle` | | ホーム画面の副題（プレーンテキスト） |
| `shortName` | | マニフェストの `short_name`。未設定なら `title` |
| `description` | | マニフェストの `description` |
| `lang` | | `<html lang>` とマニフェストの `lang`。既定 `ja` |
| `themeColor` | | `<meta name="theme-color">` とマニフェストの `theme_color`。既定 `#58cc02` |
| `backgroundColor` | | マニフェストの `background_color`。既定 `#ffffff` |

マニフェストの `start_url` / `scope` / `display` / `orientation` / `icons` は
ビルダーが固定値で生成する（アイコンは `core/app/icons/` の SVG 2点）。

## `exam` — 本番モード

| キー | 型 | 内容 |
|---|---|---|
| `passRate` | 0〜1 | 合格ライン。結果画面の合否判定と文言に使う |
| `questionCount` | 整数 | 本番モードの出題数 |
| `timeLimitSec` | 秒 | 本番モードの制限時間 |

セッション選択のラベルはここから自動生成される
（`本番モード（30問・60分）`。分は `Math.round(timeLimitSec / 60)`）。

## `session`

| キー | 型 | 内容 |
|---|---|---|
| `normalLength` | 整数 | 通常セッションの問題数。既定 `10` |

## `sections` — セクション定義

`{ セクションコード: { name, ratio } }` の形。

| キー | 内容 |
|---|---|
| `name` | 画面に出す表示名（結果画面のセクション内訳、成績画面） |
| `ratio` | **本番モードの出題比率**。合計 1.0 にする |

セクションコードは問題の `section` フィールドと対応する識別子で、画面には出ない。

`ratio` は本番モードと出題タイプ「本番比率」でのみ使われる（`pickRatio()`）。
問題バンクの実際の内訳と一致している必要はない
（バンクは多めに持ち、本番はそこから比率で抜き出す、という運用ができる）。

セクションが1つも定義されていないカートリッジは作れない（ビルダーが `cart["sections"]` を必須で読む）。

---

## `build` — ビルド専用設定

`dist/cartridge.json` には出力されないので、ここに書いた内容がブラウザに渡ることはない。

| キー | 型 | 既定 | 内容 |
|---|---|---|---|
| `sources` | 文字列（glob） | **必須** | 問題ファイルの glob。カートリッジからの相対パス |
| `labels` | **ファイルパス** | なし | 分類ラベルファイル |
| `answerOverrides` | **ファイルパス** | なし | 正解の差し替えファイル |
| `explanationOverrides` | **ファイルパス** | なし | 解説の差し替えファイル |
| `translations` | **ファイルパスの配列** | `[]` | 訳文ファイル群 |
| `fallbackSection` | セクションコード | `sections` の先頭キー | キーワード分類が0点だったときの既定セクション |
| `keywords` | オブジェクト | `{}` | 重み付きキーワードによる自動分類の定義 |
| `assets` | ディレクトリ名 | `assets` | メディアを置くディレクトリ。`dist/` へそのままコピーされる |
| `precacheMaxBytes` | 整数 | `2097152`（2MB） | 起動時に先読みするメディアの上限バイト数 |

> ⚠ **`labels` / `answerOverrides` / `explanationOverrides` の値は「ファイルパス」**です。
> マップそのものではありません（`build_cartridge.py` はこの値を
> `load_json(root / build["labels"])` のようにパスとして開きます）。
> マップを直接書くと `TypeError: unsupported operand type(s) for /` になります。
> 正しくは**その形のマップを収めた JSON ファイルのパス**（カートリッジからの相対パス）です。

### `sources`

```json
"sources": "data/q-*.json"
```

glob にマッチしたファイルがファイル名順（`sorted`）に読まれる。
1件もマッチしないとビルドは
`問題ファイルが見つかりません: data/q-*.json` で失敗する。

各ファイルは `{ "title": …, "questions": [ … ] }` の形（→ [問題ファイルの形式](Question-Format)）。
ファイル名（拡張子なし）は各問題の `quiz` フィールドとして `dist/questions.json` に記録される。

### `labels` — 分類ラベルファイル

```json
"labels": "data/labels.json"
```

`data/labels.json`:

```json
{
  "_memo": "問題ID → セクションコード。ここに書いた問題は最優先で分類される",
  "1001": "tech",
  "1002": "manage"
}
```

**キーは問題 ID の文字列**（JSON のキーなので数値でも文字列になる）。
問題ファイルに `section` を直接書ける場合はラベルファイルは不要。

### `answerOverrides` — 正解の差し替え

出典側の正解設定が誤っているときに、元データを書き換えずに直す。

```json
"answerOverrides": "data/answer-fix.json"
```

```json
{
  "1001": ["b"],
  "1002": ["a", "c"]
}
```

値は正解キーの配列。問題の `correct` を丸ごと置き換える。

### `explanationOverrides` — 解説の差し替え

解説が欠落・プレースホルダの問題を補う。

```json
"explanationOverrides": "data/expl-fix.json"
```

```json
{
  "1001": "8+0+2+1 = 11 となる。\n2進数の各桁の重みは 8,4,2,1。"
}
```

値はプレーンテキスト。`explanation` を置き換えると同時に、
HTML エスケープして改行を `<br>` にしたものが `explanationHtml` にも設定される。

### `translations` — 訳文

**配列**で複数ファイルを指定でき、問題 ID 単位でマージされる（後のファイルが優先）。

```json
"translations": ["data/ja-1.json", "data/ja-2.json"]
```

```json
{
  "1001": {
    "question": "この文章の主旨として最も適切なものはどれか。",
    "choices": ["選択肢Aの訳", "選択肢Bの訳", "選択肢Cの訳", "選択肢Dの訳"],
    "explanation": "解説の訳"
  }
}
```

- `question` → `question_ja`
- `choices`（配列。**元の選択肢と同じ要素数のときだけ適用される**）→ 各 `choices[].text_ja`
- `explanation` → `explanation_ja`

原文は保持され、画面の 🌐 ボタンで原文／訳文を切り替える。
訳が無い問題は自動的に原文にフォールバックする。

### `fallbackSection` / `keywords` — 自動分類

`labels` にも問題の `section` にも該当がない問題を、キーワードの重み合計で分類する。

```json
"fallbackSection": "tech",
"keywords": {
  "manage": [["プロジェクト", 3], ["工程", 2], ["WBS", 5]],
  "strat":  [["経営", 3], ["ROI", 5], ["マーケティング", 3]]
}
```

`[キーワード, 重み]` のペアの配列。判定対象は
`question + explanation + 全選択肢の text` を連結した文字列で、**大文字小文字は区別しない**。
最高点のセクションを採用し、全セクションが0点なら `fallbackSection` になる。

問題ファイルに `section` を書けるなら、そちらのほうが確実。

### `assets`

メディアを置くディレクトリ名。既定 `assets`。
ビルド時に `dist/<この名前>/` へディレクトリごとコピーされる
（コピー前に既存の出力先は削除される）。

`src` に書くパスはカートリッジルートからの相対パスなので、
既定なら `"src": "assets/foo.png"` となる。

### `precacheMaxBytes`

起動時に Service Worker へ先読みさせるメディアの上限バイト数。既定 2097152（2MB）。

これを超えるファイルも `dist/` へコピーされ、オンラインでは通常どおり再生できるが、
**先読み一覧（`dist/cartridge.json` の `assets`）には入らないためオフラインでは再生できない**。
初回起動を重くしないための措置。ビルド時に対象外になったファイルが一覧表示される。

---

## ビルダーが自動で足すキー（`dist/cartridge.json`）

| キー | 内容 |
|---|---|
| `count` | 統合後の総問題数 |
| `assets` | 先読み対象メディアの `src` 一覧（重複なし・出現順） |

## 関連

- [問題ファイルの形式](Question-Format)
- [ビルドパイプライン](Build-Pipeline)
- [カートリッジ作成チュートリアル](Cartridge-Tutorial)
