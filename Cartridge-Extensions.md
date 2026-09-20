# Cartridge Extensions — カートリッジ拡張 API v1

Extensionは、コアを書き換えずに試験固有の動作を追加する仕組み。
設定で表現できる方針は `cartridge.json`、独自の出題処理はHook、表示スタイルはCSSに置く。
参考ページは従来の `assets/` 内に置ける。

## 既存カートリッジとの互換性

拡張指定は任意。サンプルカートリッジへの変更は不要。
設定・Hookを省略すると、標準の出題選択・分野名表示、制限のない音声再生、回答単位の成績保存を使う。
タイマーの実経過時間管理は共通機能。英検の45分などの値はカートリッジが指定する。

## 構成と設定

```text
cartridges/my-exam/
├─ cartridge.json
├─ extensions/
│  ├─ exam.js
│  └─ style.css
├─ data/
│  ├─ q-main.json
│  └─ papers.json
└─ assets/
   └─ reference.html
```

既存の `cartridge.json` に以下を追加・統合する。抜粋なので、`id`・`sections`・
`build.sources` など既存の必要な項目を削除しない。

```json
{
  "session": {
    "normalLength": 10,
    "recordTiming": "finish",
    "examAudioPlays": 1,
    "notice": "途中の再読み込みでは、未終了の成績を保存しません。"
  },
  "extensions": {
    "apiVersion": 1,
    "module": "extensions/exam.js",
    "styles": ["extensions/style.css"]
  },
  "reference": { "path": "assets/reference.html", "label": "参考資料を見る" },
  "build": { "extensionData": { "papers": "data/papers.json" } }
}
```

設定だけで足りる場合は `extensions` を省略できる。CSSだけなら `module` を省略できる。
`extensions` を指定する場合、`apiVersion: 1` は必要。

## Hookの例：固定順の本番モード

`data/papers.json` の例。IDは問題ファイルの実在IDと型も一致させる。
この例を使う場合は `exam.questionCount` を `3` にする。

```json
[
  { "id": "paper-a", "title": "第1回", "questionIds": [1001, 1002, 1003] }
]
```

`extensions/exam.js`:

```javascript
export const apiVersion = 1;

export function examModes({ data }) {
  return data.papers.map(p => ({
    id: p.id,
    title: p.title,
    description: '元の問題順で出題'
  }));
}

export function selectQuestionIds({ modeId, data }) {
  if (modeId === 'exam') return null; // 標準の比率抽出を使用
  const paper = data.papers.find(p => modeId === 'exam:' + p.id);
  if (!paper) throw new Error('指定された試験回がありません');
  return paper.questionIds;
}

export function questionLabel({ question, sectionName }) {
  return [sectionName, question.source?.label].filter(Boolean).join(' · ');
}
```

`extensions/style.css` の例:

```css
.q-text .reading-passage { font-weight: 400; line-height: 1.7; }
```

この例のCSSは `questionHtml` 内で `reading-passage` クラスを使う場合に適用される。
CSSは同じページ全体に作用するため、試験固有のクラスに対象を絞る。

## Hookの契約

| Hook | 引数 | 戻り値・呼び出し時点 |
|---|---|---|
| `examModes` | `{data, exam}` | 起動時に `{id, title, description?}[]` を返し、標準本番に追加する |
| `selectQuestionIds` | `{modeId, count, questions, sections, data}` | 本番開始時に出題順のID配列、または標準抽出を使う `null` を返す |
| `questionLabel` | `{question, sectionName}` | 問題描画時に上部の表示文字列を返す |

- `data` は `build.extensionData` で読み込んだJSON。形式はカートリッジが定義する。
- 標準本番の `modeId` は `exam`、追加モードは `exam:<id>`。
- 追加モードのIDは英数字・ハイフン・アンダースコアのみで、一意にする。
- 選択ID配列は `count` と同じ件数、すべて実在し、重複がないこと。追加モードも `exam` の問題数・制限時間を共用する。
- 必要なHookだけexportできる。通常練習の選択には `selectQuestionIds` を呼ばない。
- Hookは同期関数。Promiseは返さない。追加のデータは事前に `build.extensionData` へ宣言する。
- 引数はコピーされ再帰的に凍結される。内部セッション状態やDOMは渡さない。
- 任意のコア関数の置換には対応しない。戻り値を介して動作を指定する。

拡張JSはアプリと同じ権限で動く信頼済みコードであり、サンドボックスではない。
Hook内でDOM・ストレージ・コアの内部状態を直接操作しない。

## 設定一覧

| 設定 | 指定時の動作 | 省略時 |
|---|---|---|
| `session.recordTiming` | `finish`：終了時保存。`answer`：回答単位保存 | 回答単位保存 |
| `session.examAudioPlays` | `1`：本番音声を1回に制限 | 制限なし |
| `session.notice` | モード選択画面の共通説明文 | 非表示 |
| `exam.enabled` | `false`：本番選択を無効化 | 有効 |
| `exam.randomLabel` | 標準本番の名前 | 本番モード |
| `exam.description` | 標準本番の説明文 | 従来の説明 |
| `exam.practiceNotice` | モード選択画面の補足 | 非表示 |
| `exam.unavailableLabel` | 無効化した本番の名前 | 本番モード（準備中） |
| `exam.passRate` | `null`：合否表示を無効化。数値：従来の合格基準 | 従来の既定値（0） |
| `exam.resultNote` | 合否表示を無効化したときの説明 | 学習用の正答率です。 |
| `reference.path`, `reference.label` | ホーム・モード選択画面から参考ページへリンク | リンクなし |
| `userGuide.enabled`, `userGuide.label` | `enabled: true` でカートリッジ内の `user_guide/` をビルドし、使い方リンクをアプリ配下の `/user_guide/` に切替 | 共通リンクなし（非表示） |

内蔵ユーザーガイドの詳しい配置と確認手順は [ユーザーガイドの組み込み](User-Guide) を参照。

`session.examAudioPlays` は現状、1回制限のみを提供する。2回などの任意回数指定には未対応。
通常練習・復習は聞き直し可能。本番は再生開始後に停止・離脱すると再開できない。
再生開始前に失敗した場合は再試行できる。

`finish` では未終了の回答をメモリに保持し、再読み込みや「記録せずにホームへ」で破棄する。
明示的な途中結果表示と本番の時間切れは終了として扱い、回答済みの成績を記録する。
ストリークは既存の完了・復習完了処理で付与する。更新済みのストリークや確定済みの成績を再読み込みで取り消すことはない。
通常練習の全問終了後に復習を選択中の場合、成績は確定済みでもストリークはまだ付与されていないことがある。

## ビルド・起動・検証

```bash
python core/tools/build_cartridge.py cartridges/my-exam
```

`CARTRIDGE_DIR` に `cartridges/my-exam` を指定してサーバーを起動する。
複数カートリッジ環境の起動方法は [Getting Started](Getting-Started) を参照。

ビルドは宣言したJS/CSSを `dist/extensions/` にコピーし、先読み対象にする。
`build.extensionData` のJSONは配信用カートリッジへ組み込むため、秘密情報は入れない。
モジュールの依存ファイルを自動収集・バンドルしないので、JSは単一ファイルにまとめる。
JS/CSS・設定・データの変更後は再ビルドしてページを読み込み直す。

ブラウザーはモジュールとCSSの読み込み完了を待ってから学習画面を起動する。
バージョン不一致や読み込み失敗は起動エラー。不正な問題ID・件数・重複は本番開始を止める。
エラー時はブラウザーのコンソールと `dist/` 内の生成ファイルを確認する。

実装後は、追加モードの順序・採点、通常練習、音声の再訪時の挙動、途中破棄、既存カートリッジの動作を確認する。
英検3級はこのAPIを使い、過去問3回の固定順出題・出典表示・長文スタイルと、1回再生・終了時保存を設定している。
サンプルは拡張なしの互換性確認用として、そのまま利用できる。
