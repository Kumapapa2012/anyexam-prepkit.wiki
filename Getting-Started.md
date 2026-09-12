# Getting Started

同梱のサンプル試験カートリッジを動かすまでの手順。所要 5 分程度。

> 🚀 **手元に立てる前に、どんなものか見たいなら → [サンプル試験のデモ](https://sample-exam-fi6t4ooshq-an.a.run.app/)**
> 同じカートリッジが動いている。登録不要、「デモ開始」ボタン1つですぐ解ける。

## 前提

| 項目 | 内容 |
|---|---|
| Python | 3.12 以上（Docker イメージは `python:3.12-slim`） |
| 依存パッケージ | `Flask==3.0.3` / `gunicorn==23.0.0` のみ（`core/server/requirements.txt`） |
| ブラウザ | 音声・動画・Web Audio・Service Worker を使うため、モダンブラウザ |

Node.js やフロントエンドのビルドツールは不要。`core/app/` は素の HTML/CSS/JS で、
そのまま配信される。

## 1. 取得と依存インストール

```bash
git clone https://github.com/Kumapapa2012/anyexam-prepkit.git
cd anyexam-prepkit
pip install -r core/server/requirements.txt
```

## 2. カートリッジのビルド

`dist/` はリポジトリにコミットされていない（`.gitignore` 対象）ので、初回は必ずビルドする。

```bash
python core/tools/build_cartridge.py cartridges/sample-exam
```

成功すると次のように出力される。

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

「実比率」は問題バンクの実際の内訳、「目標」は `cartridge.json` の `sections[].ratio`
（本番モードの出題比率）。この2つは一致していなくても構わない（バンクは多めに持ってよい）。

出力の読み方の詳細は [ビルドパイプライン](Build-Pipeline) を参照。

## 3. サーバーの起動

```bash
python core/server/app.py
```

`http://127.0.0.1:8000/` を開く。

- 待受を変えたい場合は環境変数 `PORT` / `HOST`（既定 `127.0.0.1:8000`）
- `cartridges/` にカートリッジが **1つだけ** なら `CARTRIDGE_DIR` は省略できる。
  2つ以上ある場合は指定が必須で、未指定だと起動時に
  `カートリッジを特定できません（N件）。CARTRIDGE_DIR を設定してください。` で失敗する

```bash
# bash
CARTRIDGE_DIR=cartridges/sample-exam python core/server/app.py
```

```powershell
# PowerShell
$env:CARTRIDGE_DIR = "cartridges/sample-exam"
python core/server/app.py
```

## 4. 初回ログイン

初回は「新規登録」タブでユーザー名（1〜24文字）とパスワード（6文字以上）を作る。
成績はこのユーザーに紐付いてサーバーの SQLite（既定 `core/server/data/records.db`）に保存される。

- `SIGNUP_CODE` を設定していると、登録に招待コードの入力が要る
- `DEMO_MODE=1` の場合、新規登録は塞がれ「デモ開始」ボタン1つで使い捨てユーザーが作られる
  （→ [運用](Operations)）

## Docker で動かす

```bash
docker compose up -d --build      # http://<HOST>:8000/
```

`dist/` はイメージビルド中に生成される。配信するカートリッジは `docker-compose.yml` の
`build.args.CARTRIDGE` で指定する。公開する場合の必須設定は [デプロイ](Deployment) を参照。

## 次に読む

- 何ができるアプリなのか、構造を知りたい → [アーキテクチャ](Architecture)
- 自分の試験用に作り替えたい → [カートリッジ作成チュートリアル](Cartridge-Tutorial)
- うまく動かない → [FAQ](FAQ)
