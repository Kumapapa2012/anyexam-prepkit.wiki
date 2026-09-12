# 問題ファイルの形式

`build.sources` の glob にマッチする JSON ファイルの形式。
1ファイルに何問入れても、何ファイルに分けてもよい（ビルド時に1本へ統合される）。

## ファイル全体

```json
{
  "title": "テクノロジ系",
  "questions": [ { /* 問題 */ }, { /* 問題 */ } ]
}
```

| キー | 必須 | 内容 |
|---|---|---|
| `title` | | ファイルの見出し。`dump_for_classify.py` の表示に使われる程度で、アプリには出ない |
| `questions` | ○ | 問題の配列 |

## 問題オブジェクト

| キー | 必須 | 型 | 内容 |
|---|---|---|---|
| `id` | ○ | 数値 | **問題の一意な識別子**。成績記録の主キー。後から変えない |
| `type` | | `"single"` \| `"multi"` | 省略時は `single` |
| `section` | | セクションコード | 所属セクション。`cartridge.json` の `sections` のキー |
| `question` | ○ | 文字列 | 問題文（プレーンテキスト）。改行は `\n` |
| `questionHtml` | | 文字列 | 問題文の HTML 版。あれば原文表示で優先される |
| `media` | | 配列 | 問題文に添えるメディア |
| `choices` | ○ | 配列 | 選択肢 |
| `correct` | ○ | 文字列の配列 | 正解の `key`。`single` でも配列で書く |
| `explanation` | | 文字列 | 解説（プレーンテキスト） |
| `explanationHtml` | | 文字列 | 解説の HTML 版 |
| `explanationMedia` | | 配列 | 解説に添えるメディア |

`section` を書いておくと、分類ラベルファイルもキーワード分類も不要になる（推奨）。
セクション決定の優先順位は [ビルドパイプライン](Build-Pipeline) を参照。

ビルド後、各問題には `quiz`（元ファイル名から拡張子を除いたもの）と `section` が付与される。

### 選択肢オブジェクト

| キー | 必須 | 内容 |
|---|---|---|
| `key` | ○ | 選択肢の識別子（`"a"`, `"b"`, … 慣例）。`correct` から参照される |
| `text` | ○ | 選択肢の文言（プレーンテキスト） |
| `html` | | HTML 版。あれば原文表示で優先される |
| `media` | | 選択肢そのものに付けるメディア（画像を選ばせる問題など） |

選択肢内のメディアは縮小表示される（画像・動画は高さ上限 120px）。

---

## 単一選択と複数選択

### `single`（既定）

選択肢を1つだけ選ぶ。回答が `correct` のいずれかに含まれていれば正解。

```json
{
  "id": 1001,
  "type": "single",
  "section": "tech",
  "question": "2進数 1011 を10進数で表したものはどれか。",
  "choices": [
    { "key": "a", "text": "9" },
    { "key": "b", "text": "11" },
    { "key": "c", "text": "13" }
  ],
  "correct": ["b"],
  "explanation": "8+0+2+1 = 11。"
}
```

### `multi`

選択肢がトグルになり、**`correct` との集合完全一致だけを正解**とする
（選び漏れも選びすぎも誤答。判定は `app.js` の `isCorrect()`）。

サンプル試験の実物（`cartridges/sample-exam/data/q-multi.json`）:

```json
{
  "id": 2001,
  "type": "multi",
  "section": "multi",
  "question": "素数をすべて選びなさい（3つ）。",
  "choices": [
    { "key": "a", "text": "51" },
    { "key": "b", "text": "53" },
    { "key": "c", "text": "57" },
    { "key": "d", "text": "59" },
    { "key": "e", "text": "61" }
  ],
  "correct": ["b", "d", "e"],
  "explanation": "51 = 3 × 17、57 = 3 × 19 なので素数ではありません。…"
}
```

> ⚠ **正解の個数はアプリからは表示されない。**
> 「3つ選びなさい」のような指示は必ず `question` に含めること。

採点後は、選び漏らした正解に印が付く（復習画面では `✓（選び漏れ）`）。
なお `type` は `"multi"` のほか `"multiple"` も複数選択として扱われる。

---

## メディア（画像・音声・動画）

`media` / `choices[].media` / `explanationMedia` に配列で指定する。

### メディアオブジェクト

| キー | 必須 | 内容 |
|---|---|---|
| `kind` | ○ | `"image"` \| `"audio"` \| `"video"`。**これ以外は描画されない** |
| `src` | ○ | カートリッジ内の相対パス（例 `assets/foo.svg`） |
| `poster` | | 動画のポスター画像（`kind: "video"` のみ） |
| `alt` | | 代替テキスト。画像は `alt`、音声・動画は `aria-label` になる |
| `alt_ja` | | `alt` の日本語版。言語切替に追随する |
| `caption` | | 図のキャプション（`<figcaption>`） |
| `caption_ja` | | `caption` の日本語版 |

### `src` の制約

`src` と `poster` は**カートリッジ内の相対パスのみ**。
以下はビルド時に警告され、フロント側（`media.js` の `safeSrc()`）でも描画が拒否される。

- 絶対パス（`/foo.png`）
- スキーム付き URL / プロトコル相対 URL（`https://…`、`//…`）
- `..` を含むパス

ビルド時に実在チェックが走り、見つからないファイルは
`⚠ メディアが見つかりません（N件）` として一覧表示される。

### 例：問題文に動画を付ける

サンプル試験の実物（`cartridges/sample-exam/data/q-av.json`）:

```json
{
  "id": 4001,
  "type": "single",
  "section": "av",
  "question": "Watch the news clip. What did Marimo-chan take?",
  "media": [
    { "kind": "video", "src": "assets/news.mp4", "poster": "assets/news-poster.jpg",
      "alt": "猫耳の女の子が焼き魚を盗んだと伝える架空のニュース映像" }
  ],
  "choices": [
    { "key": "a", "text": "A bowl of rice" },
    { "key": "b", "text": "Her papa's grilled fish" }
  ],
  "correct": ["b"],
  "explanation": "ナレーションは「has stolen her papa's grilled fish…」と伝えています。"
}
```

### 例：選択肢そのものが画像

`cartridges/sample-exam/data/q-image.json`:

```json
{
  "id": 3001,
  "type": "single",
  "section": "image",
  "question": "Read the description and choose the picture that matches it.\n\n\"The traffic light is red, and a red car is waiting on the road.\"",
  "choices": [
    { "key": "a", "text": "Picture A",
      "media": [ { "kind": "image", "src": "assets/street-1a.svg", "alt": "赤信号と赤い車の街角" } ] },
    { "key": "b", "text": "Picture B",
      "media": [ { "kind": "image", "src": "assets/street-1b.svg", "alt": "青信号と青い車の街角" } ] }
  ],
  "correct": ["a"],
  "explanation": "説明にある通り、信号が赤で、車が赤いのは Picture A です。"
}
```

### 再生の挙動

- **自動再生しない**。必ず操作 UI（`controls`）を出す
- 同時に複数は鳴らない（`play` イベントで他を停止）
- 採点時・次の問題へ進むとき・画面を離れるときに自動停止する
- `preload="metadata"`（冒頭のみ取得。再生されるまで本体は落とさない）
- 読み込みに失敗したメディアは枠ごと取り除かれる（壊れた表示を残さない）

### オフライン再生と 2MB の壁

参照メディアは起動時に Service Worker へ先読みされ、オフラインでも再生できる。
ただし **`build.precacheMaxBytes`（既定 2MB）を超えるファイルは先読みされない**。
配信・オンライン再生は通常どおり可能。閾値は `cartridge.json` で変更できる。

---

## 訳文（多言語）

問題ファイルに直接 `_ja` フィールドを書くのではなく、`build.translations` の
訳文ファイル経由でビルド時に合成する（→ [cartridge.json リファレンス](Cartridge-Reference)）。
合成後のフィールドは次のとおりで、原文は保持される。

| 合成されるキー | 元 |
|---|---|
| `question_ja` | 訳文ファイルの `question` |
| `choices[].text_ja` | 訳文ファイルの `choices[i]` |
| `explanation_ja` | 訳文ファイルの `explanation` |

画面の 🌐 ボタンで原文／訳文を切り替える。訳が無い問題は原文にフォールバックする。

---

## HTML を使うときの注意

`questionHtml` / `choices[].html` / `explanationHtml` はそのまま `innerHTML` に流し込まれる。
カートリッジは自分で管理するデータなので許容しているが、外部から取り込んだ HTML を
無検査で入れないこと。プレーンテキストの `question` / `text` / `explanation` 側は
エスケープされる。

なお**メディアだけは `innerHTML` を経由せず** `createElement` で組み立てられ、
描画後に DOM へ差し込まれる（`media.js`）。

## 関連

- [cartridge.json リファレンス](Cartridge-Reference)
- [ビルドパイプライン](Build-Pipeline)
- [カートリッジ作成チュートリアル](Cartridge-Tutorial)
