# カートリッジ作成チュートリアル

自分の試験用カートリッジを1つ作る通し手順。ここでは例として
「応用情報技術者試験」風のカートリッジ `my-exam` を作る。

前提として [Getting Started](Getting-Started) を済ませ、サンプル試験が動く状態にしておく。

## 準備するもの

作業を始める前に、次の2つを手元に揃えておく。カートリッジの2つの成果物に
そのまま対応する。

| 用意するもの | 中身 | 変換先 |
|---|---|---|
| **試験の要綱** | 出題範囲（セクション）とその比重、本番の問題数、制限時間、合格ライン | `cartridge.json` |
| **問題データ** | 問題文・選択肢・正解・解説を集めた構造化データ（JSON / XML / CSV など） | `data/*.json` |

試験の要綱は、たいてい主催団体の公式シラバスや試験要項に載っている。
比重が「%」や「出題数」で書かれている場合は、合計 1.0 になる小数へ直して
`sections[].ratio` に入れる。

問題データは既存の問題集・過去問・自作のいずれでもよいが、
**問題文・選択肢・正解・解説が機械的に取り出せる形**になっていることが重要。
PDF や紙しかない場合は、まずそこからテキストを起こす作業が先に要る。

画像・音声・動画を使う問題があるなら、素材ファイルも用意する
（→ Step 4）。著作権のあるものを持ち込まないよう注意する。

### コーディングエージェントの活用を勧める

カートリッジ作成の実作業は、**手元の構造化データをこのフレームワークのスキーマへ
機械的に変換する**ことがほとんどで、Claude Code や Codex などの
コーディングエージェントが得意とする作業。手で1問ずつ書き写すのは現実的ではない。

エージェントに作業させるときは、次を渡すと精度が上がる。

- このページと [問題ファイルの形式](Question-Format)、
  [cartridge.json リファレンス](Cartridge-Reference) の内容
- 雛形としての `cartridges/sample-exam/`（実際に動いている実例）
- 変換元の問題データと、試験の要綱

> ⚠ **生成されたデータは必ず検証すること。**
> 正解キーの取り違え、問題 ID の重複、`sections` に無いセクションコードといった誤りは、
> ビルドも起動も通ってしまい、**「正解が間違っている問題」として静かに残る**。
> Step 5 のビルドログと、下のチェックで必ず確かめる。

```bash
# 問題ID の重複と総数を確認（重複があれば行が出る）
python -c "
import json,glob,collections
ids=[q['id'] for f in glob.glob('cartridges/my-exam/data/q-*.json')
     for q in json.load(open(f,encoding='utf-8'))['questions']]
print('総問題数:', len(ids))
for i,n in collections.Counter(ids).items():
    if n>1: print('ID重複:', i, n, '件')
"
```

```bash
# 正解キーが選択肢に存在するか、セクションコードが有効かを確認
python -c "
import json,glob
sections=set(json.load(open('cartridges/my-exam/cartridge.json',encoding='utf-8'))['sections'])
for f in glob.glob('cartridges/my-exam/data/q-*.json'):
    for q in json.load(open(f,encoding='utf-8'))['questions']:
        keys={c['key'] for c in q['choices']}
        bad=[k for k in q['correct'] if k not in keys]
        if bad: print(q['id'],'正解キーが選択肢にない:',bad)
        if not q['correct']: print(q['id'],'正解が空')
        if 'section' in q and q['section'] not in sections:
            print(q['id'],'未定義のセクション:',q['section'])
"
```

そのうえで、実際にアプリを起動して**何問かは人の目で解いて確かめる**。
特に複数選択問題は、正解の個数が問題文の指示と合っているかを見る。

## カートリッジの中身

```
cartridges/<id>/
  cartridge.json   … 試験の定義（唯一の設定ファイル・手編集）
  data/            … 問題ファイルと補助データ
  assets/          … 問題で使う画像・音声・動画（任意）
  tools/           … その試験用の取込・整形スクリプト（任意）
  dist/            … ビルド成果物（.gitignore 対象・手で触らない）
```

手で書くのは `cartridge.json` と `data/` の中身だけ。`dist/` はビルダーが作る。

## Step 1. 雛形をコピーする

`cartridges/sample-exam` は素材がすべて自作で、雛形としてコピーして使える。

```bash
cp -r cartridges/sample-exam cartridges/my-exam
rm -rf cartridges/my-exam/dist cartridges/my-exam/tools
rm cartridges/my-exam/data/*.json cartridges/my-exam/README.md
```

```powershell
# PowerShell
Copy-Item -Recurse cartridges/sample-exam cartridges/my-exam
Remove-Item -Recurse -Force cartridges/my-exam/dist, cartridges/my-exam/tools -ErrorAction SilentlyContinue
Remove-Item cartridges/my-exam/data/*.json, cartridges/my-exam/README.md
```

`assets/` の中身も自分の素材に入れ替える（使わないなら空にしてよい）。

## Step 2. `cartridge.json` を書く

`id` はディレクトリ名と揃える。`sections` の `ratio` は本番モードの出題比率で、合計 1.0 にする。

```json
{
  "id": "my-exam",
  "app": {
    "title": "応用情報 対策",
    "headingHtml": "応用情報<br/>対策",
    "subtitle": "午前問題の練習",
    "shortName": "応用情報",
    "description": "応用情報技術者試験 午前の練習アプリ",
    "lang": "ja",
    "themeColor": "#2b6cb0",
    "backgroundColor": "#ffffff"
  },
  "exam":    { "passRate": 0.6, "questionCount": 80, "timeLimitSec": 9000 },
  "session": { "normalLength": 10 },
  "sections": {
    "tech":   { "name": "テクノロジ系", "ratio": 0.625 },
    "manage": { "name": "マネジメント系", "ratio": 0.125 },
    "strat":  { "name": "ストラテジ系", "ratio": 0.25 }
  },
  "build": {
    "sources": "data/q-*.json",
    "assets": "assets",
    "fallbackSection": "tech",
    "keywords": {}
  }
}
```

各キーの意味は [cartridge.json リファレンス](Cartridge-Reference) を参照。
JSON にコメントは書けないが、`_` で始まるキーはビルド時に無視されるので
`"_memo": "…"` をメモ代わりに置ける。

## Step 3. 問題ファイルを作る

`build.sources` の glob（この例では `data/q-*.json`）に合うファイル名にする。
セクションごとにファイルを分けると管理しやすい。

`cartridges/my-exam/data/q-tech.json`:

```json
{
  "title": "テクノロジ系",
  "questions": [
    {
      "id": 1001,
      "type": "single",
      "section": "tech",
      "question": "2進数 1011 を10進数で表したものはどれか。",
      "choices": [
        { "key": "a", "text": "9" },
        { "key": "b", "text": "11" },
        { "key": "c", "text": "13" },
        { "key": "d", "text": "15" }
      ],
      "correct": ["b"],
      "explanation": "8+0+2+1 = 11。"
    },
    {
      "id": 1002,
      "type": "multi",
      "section": "tech",
      "question": "OSI 基本参照モデルの第3層で動作するものをすべて選べ。（2つ選択）",
      "choices": [
        { "key": "a", "text": "ルータ" },
        { "key": "b", "text": "スイッチングハブ" },
        { "key": "c", "text": "IP" },
        { "key": "d", "text": "TCP" }
      ],
      "correct": ["a", "c"],
      "explanation": "第3層はネットワーク層。ルータと IP が該当する。"
    }
  ]
}
```

押さえておく点：

- **`id` は全カートリッジ内で一意な数値**。成績記録の主キーになるので、後から変えない
- **`section`** を問題に直接書いておけば、分類ラベルファイルもキーワード分類も要らない（推奨）
- **`type": "multi"` は集合完全一致でしか正解にならない**。選び漏れも選びすぎも誤答。
  正解の個数はアプリ側に表示されないので、「2つ選択」のような指示は**問題文に書く**
- `type` を省略すると `single` 扱い

スキーマ全項目は [問題ファイルの形式](Question-Format) を参照。

## Step 4. メディアを付ける（任意）

画像・音声・動画を `assets/` に置き、`media` / `choices[].media` / `explanationMedia` から参照する。

```json
{
  "id": 1003,
  "section": "tech",
  "question": "図のネットワーク構成で、PC-A から PC-B への通信が通る機器はどれか。",
  "media": [
    { "kind": "image", "src": "assets/network.svg", "alt": "ネットワーク構成図",
      "caption": "社内 LAN の構成" }
  ],
  "choices": [ { "key": "a", "text": "ルータ R1" } ],
  "correct": ["a"],
  "explanation": "…"
}
```

`src` は **カートリッジ内の相対パスのみ**。外部 URL・絶対パス・`..` を含むパスは
ビルド時に弾かれ、描画もされない。

## Step 5. ビルドする

```bash
python core/tools/build_cartridge.py cartridges/my-exam
```

出力を確認する。

- `分類: … / 問題ファイル指定 N 問 / キーワード分類 0 問` — `section` を書いていれば
  すべて「問題ファイル指定」に入るのが正常
- `⚠ メディアが見つかりません` — `src` の綴りかファイルの置き場所を確認
- セクション別の問題数の表 — バンクの内訳。目標比率で本番出題するだけの問題数があるか確認

## Step 6. 起動して確認する

`cartridges/` に2つ以上カートリッジがあると `CARTRIDGE_DIR` の指定が必須になる。

```bash
CARTRIDGE_DIR=cartridges/my-exam python core/server/app.py
```

```powershell
$env:CARTRIDGE_DIR = "cartridges/my-exam"
python core/server/app.py
```

`http://127.0.0.1:8000/` を開き、以下を確認する。

- [ ] ホーム画面の見出し・副題・タブのタイトルが `app` の内容になっている
- [ ] セッション選択に「通常（10問）」「本番モード（80問・150分）」と出る
- [ ] 本番モードを開始し、セクションの比率どおりに出題される
- [ ] 複数選択問題で、選び漏れが誤答になり「選び漏れ」の印が付く
- [ ] メディアが表示・再生される
- [ ] 結果画面の合否判定が `passRate` どおり

## Step 7. 配信するカートリッジを切り替える（Docker）

`docker-compose.yml` の `build.args.CARTRIDGE` を `my-exam` に変える。

```yaml
services:
  quiz:
    build:
      context: .
      args:
        CARTRIDGE: my-exam
```

詳細は [デプロイ](Deployment)。

## 応用：問題データを外部から取り込む場合

既存の問題集を機械的に変換する場合は、変換スクリプトを `cartridges/<id>/tools/` に置くのが慣例
（サンプル試験の `tools/make_images.py` / `make_media.py` がその例）。
変換結果に `section` を埋め込めない場合は、`build.labels` の分類ラベルファイルか
`build.keywords` のキーワード分類を使う（→ [ビルドパイプライン](Build-Pipeline)）。

出典の正解や解説に誤りがある場合は、元データを書き換えずに
`build.answerOverrides` / `build.explanationOverrides` で上書きできる。
英語の問題に和訳を付ける場合は `build.translations` を使う（原文は保持され、画面のボタンで切り替わる）。
