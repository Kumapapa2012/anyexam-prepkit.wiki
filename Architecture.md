# アーキテクチャ

## 設計の中心にある考え方：コアは試験を知らない

このフレームワークの唯一の設計方針は、**試験固有の情報をコアに一切持ち込まない**こと。

- 試験名・合格ライン・問題数・制限時間・セクション定義・問題そのもの → すべて **カートリッジ**
- 画面・出題ロジック・採点・記録・認証・配信 → すべて **コア**

コアが試験固有の値に触れる場所は `core/app/js/cartridge.js` の1ファイルだけで、
そこから `app.js` の `applyCartridge()` へ流し込まれる。
別の試験に対応したいときは `cartridges/` にディレクトリを1つ足すだけでよく、
`core/` は触らない。

## ディレクトリ構成

```
anyexam-prepkit/
├── core/                       試験非依存のフレームワーク
│   ├── app/                    静的 PWA（フロントエンド）
│   │   ├── index.html          7つの画面をすべて含む単一 HTML
│   │   ├── sw.js               Service Worker（オフライン）
│   │   ├── css/style.css
│   │   ├── icons/              PWA アイコン（SVG）
│   │   └── js/                 app / cartridge / storage / media / audio / mascot / config
│   ├── server/                 Flask + SQLite バックエンド
│   │   ├── app.py              配信＋認証＋成績 API（1ファイル）
│   │   └── requirements.txt    Flask, gunicorn のみ
│   └── tools/
│       ├── build_cartridge.py  カートリッジ → dist/ のビルダー
│       └── dump_for_classify.py 分類確認用のダンプ
├── cartridges/
│   └── sample-exam/            1試験＝1ディレクトリ
├── deploy/cloudrun/compose.yaml
├── Dockerfile / docker-compose.yml
└── README.md / LICENSE
```

## 3つの層

### 1. フロントエンド（`core/app/`）— 静的 PWA

ビルドステップなし、フレームワークなし、依存パッケージなし。素の HTML/CSS/JS。

`index.html` に7つの `<section class="screen">` がすべて入っていて、`app.js` の `show(id)` が
`hidden` クラスを付け外しして切り替える（SPA だがルーターは持たない）。
詳細は [フロントエンド内部](Frontend-Internals)。

### 2. バックエンド（`core/server/app.py`）— Flask + SQLite

1プロセスで3つの役割を兼ねる。

| 役割 | 実装 |
|---|---|
| 静的アプリの配信 | `Flask(static_folder=APP_DIR, static_url_path="")` と `GET /` |
| カートリッジの配信 | `GET /cartridge/<path:filename>` が `CARTRIDGE_DIR/dist/` を返す |
| 認証つき成績 API | `/api/*`（`login_required` デコレータ、Flask 署名付きセッションクッキー） |

DB は SQLite（WAL モード、`busy_timeout=4000`）。テーブルは `profiles` / `records` / `activity` の3つ。
詳細は [サーバー API](Server-API)。

### 3. ビルダー（`core/tools/build_cartridge.py`）

カートリッジの問題ファイル群を1本に統合し、セクションへ分類して `dist/` を出力する。
`dist/` は生成物なので `.gitignore` 対象で、Docker イメージのビルド時にも実行される。
詳細は [ビルドパイプライン](Build-Pipeline)。

## 起動時のデータフロー

```
[ビルド時]
  cartridge.json + data/q-*.json + assets/
        │  build_cartridge.py
        ▼
  dist/cartridge.json      … build キーを除いた定義 + count + assets(先読み一覧)
  dist/questions.json      … 統合・分類済みの全問題
  dist/manifest.webmanifest… app セクションから生成した PWA マニフェスト
  dist/assets/             … メディア一式のコピー

[ブラウザ起動時]
  index.html
    └─ app.js 末尾: Cartridge.load()
         ├─ GET /cartridge/cartridge.json ──┐ Promise.all で並行取得
         └─ GET /cartridge/questions.json ──┘
              ▼
         applyCartridge(c)
           ├─ QUESTIONS / SECTIONS / PASS / EXAM_N / EXAM_SEC / NORMAL_N を設定
           ├─ Cartridge.apply(c)  … title, lang, theme-color, 見出し, 副題
           ├─ Media.precache(c.assets) … Service Worker へ先読み指示
           └─ セッション選択のラベル生成（「通常（10問）」「本番モード（30問・60分）」）
              ▼
         setTimeout(boot, 600)   … ローダー演出を挟んで起動
           ├─ bind() … イベントハンドラ登録
           ├─ initHome() … GET /api/me でログイン状態を確認
           └─ serviceWorker.register('sw.js')
```

ローダーに `問題データを読み込めませんでした。再読み込みしてください。` が出る場合は
`Cartridge.load()` が失敗している（＝`dist/` が未生成、あるいは `CARTRIDGE_DIR` が違う）。

## 認証とセッション

- ユーザー名＋パスワード。パスワードは `werkzeug.security.generate_password_hash` でハッシュ保存
- ログイン状態は Flask の署名付きセッションクッキーで保持（`HttpOnly`、`SameSite=Lax`、有効期間30日）
- 署名鍵は `SECRET_KEY`。**未設定だと起動のたびにランダム生成される**ため、再起動で全員ログアウトになる
- `COOKIE_SECURE=1` で Secure 属性を付ける（HTTPS 配信時）

## サブパス配信（nginx 等のリバースプロキシ配下）

`URL_PREFIX=/app-quiz` を設定すると、`GET /` が `index.html` の `</head>` の直前に
`<script>window._API_BASE="/app-quiz";</script>` を差し込んで返す。
フロント側（`storage.js` / `cartridge.js` / `media.js`）はすべて
`const API = window._API_BASE || ''` を基準に URL を組み立てるため、これだけでプレフィックスに追従する。

Service Worker は固定の `/api/` ではなく **登録スコープ基準**（`SCOPE + 'api/'`）で API を判別するので、
サブパス配信でも API がキャッシュされることはない。

あわせて `COOKIE_PATH=/app-quiz/` を設定し、クッキーのスコープを合わせる。

## オフラインの扱い

| 対象 | 方針 |
|---|---|
| アプリ本体（HTML/CSS/JS/アイコン） | Service Worker が install 時にプリキャッシュ |
| 問題データ（`cartridge.json` / `questions.json`） | 同上 |
| メディア（画像・音声・動画） | 起動後に `postMessage({type:'precache'})` で後追いキャッシュ。**2MB 超は対象外**（既定値） |
| `/api/*` | **キャッシュしない**。常にネットワーク直行 |

キャッシュ戦略はネットワーク優先（成功なら最新を返しつつキャッシュ更新、失敗時のみキャッシュ）。
したがって**成績の記録はオンライン時のみ**で、オフラインでは学習画面は動くが記録は残らない。

フロントを変更したら `core/app/sw.js` の `const CACHE = 'quiz-v17'` の版数を上げること
（→ [運用](Operations)）。
