# サーバー API

実装は `core/server/app.py`（Flask + SQLite、1ファイル）。

## 認証モデル

- ユーザー名＋パスワード。パスワードは `werkzeug.security.generate_password_hash` でハッシュ保存
- ログイン状態は Flask の署名付きセッションクッキー（`session["uid"]` / `session["uname"]`）
- **ユーザーの指定はすべてセッションから行う**。リクエストボディでユーザーを指定する API は無い
- 記録系 API は `@login_required`。未ログインなら `401 {"error": "authentication required"}`

クッキーの設定:

| 設定 | 値 |
|---|---|
| `SESSION_COOKIE_HTTPONLY` | `True` |
| `SESSION_COOKIE_SAMESITE` | `Lax` |
| `SESSION_COOKIE_SECURE` | 環境変数 `COOKIE_SECURE=1` のとき `True` |
| `SESSION_COOKIE_PATH` | 環境変数 `COOKIE_PATH`（既定 `/`） |
| `PERMANENT_SESSION_LIFETIME` | 30日 |

入力の制約: `USERNAME_MAX = 24`、`PASSWORD_MIN = 6`。

## エンドポイント一覧

| メソッド | パス | 認証 | 用途 |
|---|---|---|---|
| POST | `/api/register` | — | 新規登録＋自動ログイン |
| POST | `/api/login` | — | ログイン |
| POST | `/api/logout` | — | ログアウト |
| GET | `/api/me` | — | 現在のユーザーとサーバーのモード |
| POST | `/api/demo` | — | 使い捨てユーザーを作って即ログイン（`DEMO_MODE=1` のみ） |
| GET | `/api/records` | 要 | 自分の全記録 |
| POST | `/api/records` | 要 | 1問の結果を記録（upsert 集計） |
| GET | `/api/activity` | 要 | 自分の活動日リスト |
| POST | `/api/activity` | 要 | 当日を活動日として記録 |
| POST | `/api/reset` | 要 | 自分の記録＋活動日を全消去 |
| GET | `/cartridge/<path>` | — | カートリッジ `dist/` の配信 |
| GET | `/manifest.webmanifest` | — | PWA マニフェスト |
| GET | `/` | — | アプリ本体（`index.html`） |

---

## 認証系

### `POST /api/register`

```json
{ "username": "kuma", "password": "s3cret!", "code": "招待コード" }
```

```json
{ "ok": true, "user": "kuma" }
```

| 状況 | 応答 |
|---|---|
| `DEMO_MODE=1` | `403 {"error": "デモモードでは新規登録できません"}` |
| `SIGNUP_CODE` 設定時に `code` 不一致 | `403 {"error": "招待コードが正しくありません"}` |
| ユーザー名が 1〜24 文字でない | `400 {"error": "ユーザー名は1〜24文字で入力してください"}` |
| ユーザー名に制御文字 | `400 {"error": "ユーザー名に使えない文字が含まれています"}` |
| パスワードが 6 文字未満 | `400 {"error": "パスワードは6文字以上にしてください"}` |
| ユーザー名重複 | `409 {"error": "そのユーザー名は既に使われています"}` |

成功時はそのままログイン状態になる。

### `POST /api/login`

```json
{ "username": "kuma", "password": "s3cret!" }
```

```json
{ "ok": true, "user": "kuma" }
```

失敗時は `401 {"error": "ユーザー名またはパスワードが違います"}`
（ユーザーが存在しない場合も同じ応答）。

### `POST /api/logout`

ボディ不要。`{ "ok": true }`。セッションを破棄する。

### `GET /api/me`

```json
{ "user": "kuma", "demo": false }
```

未ログインなら `user` は `null`。**このエンドポイントは 401 を返さない**（起動時の状態確認に使う）。
`demo` はサーバーが `DEMO_MODE=1` で動いているかを示し、フロントの UI 切替に使われる。

### `POST /api/demo`

`DEMO_MODE=1` のときだけ有効。ボディ不要。

```json
{ "ok": true, "user": "demo1757653200" }
```

`demo{エポック秒}` のユーザーを作り、ランダムパスワード（クライアントには返さない）を
設定して即ログインする。同じ秒に衝突した場合は短いランダム文字を付けて最大 20 回リトライし、
それでも作れなければ `500`。無効時は `403 {"error": "デモモードではありません"}`。

---

## 記録系

### `GET /api/records`

自分の全記録をマップで返す。

```json
{
  "1001": { "a": 5, "c": 4, "w": 1, "last": true,  "ts": 1757653200000 },
  "1002": { "a": 2, "c": 0, "w": 2, "last": false, "ts": 1757653260000 }
}
```

| フィールド | 内容 |
|---|---|
| `a` | 挑戦回数（attempts） |
| `c` | 正解回数 |
| `w` | 誤答回数 |
| `last` | 直近が正解か（`true`/`false`/未挑戦は `null`） |
| `ts` | 最終更新時刻（エポックミリ秒） |

キーは問題 ID の文字列。この形のままフロントの `Store` にキャッシュされ、
「間違え優先」出題（`pickWeak()`）と成績画面の根拠になる。

### `POST /api/records`

```json
{ "qid": 1001, "correct": true }
```

```json
{ "ok": true }
```

`ON CONFLICT(profile_id, qid) DO UPDATE` による upsert 集計で、
`attempts += 1`、`correct` / `wrong` のいずれかに `+1`、`last_correct` と `updated_at` を更新する。
`qid` が無いと `400 {"error": "qid required"}`。

フロントは**キャッシュを即時更新してから非同期に POST** するので、
このリクエストの失敗は画面をブロックしない（`console.warn` のみ）。

### `GET /api/activity`

活動日（ローカルタイムゾーンの日付）の配列を昇順で返す。

```json
["2026-09-10", "2026-09-11", "2026-09-12"]
```

### `POST /api/activity`

```json
{ "day": "2026-09-12" }
```

`INSERT OR IGNORE` なので同じ日を何度送っても増えない。
`day` は `^\d{4}-\d{2}-\d{2}$` に一致しないと `400 {"error": "day must be YYYY-MM-DD"}`。

> 日付は**クライアントのローカルタイムゾーン**で決めた文字列をそのまま保存する。
> サーバー側で日付を計算しないため、端末のタイムゾーンをまたいで使うと連続日数がずれ得る。

### `POST /api/reset`

自分の `records` と `activity` を全削除する。`{ "ok": true }`。
プロフィール自体は残るのでログイン状態は続く。

---

## 配信系

### `GET /cartridge/<path:filename>`

`CARTRIDGE_DIR/dist/` を配信する。フロントは `cartridge.json` / `questions.json` /
`assets/*` をここから取る。

### `GET /manifest.webmanifest`

`CARTRIDGE_DIST/manifest.webmanifest` を返す。
PWA の `scope` / `start_url` をアプリのルート基準に保つため、`/cartridge/` 配下ではなく
ルートで配信している。

### `GET /`

`APP_DIR/index.html` を返す。`URL_PREFIX` が設定されている場合のみ、
`</head>` の直前に次を差し込んでから返す。

```html
<script>window._API_BASE="/app-quiz";</script>
```

静的ファイル（CSS/JS/アイコン）は Flask の `static_folder=APP_DIR, static_url_path=""` で配信される。

---

## データベース

SQLite。パスは `DB_PATH`（既定 `core/server/data/records.db`）。
接続ごとに `PRAGMA journal_mode=WAL` と `PRAGMA busy_timeout=4000` を設定する
（gunicorn 2 ワーカーでの同時書込みに対応するため）。

```sql
CREATE TABLE IF NOT EXISTS profiles(
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  name          TEXT UNIQUE NOT NULL,
  password_hash TEXT,
  created_at    INTEGER NOT NULL      -- エポックミリ秒
);

CREATE TABLE IF NOT EXISTS records(
  profile_id   INTEGER NOT NULL,
  qid          INTEGER NOT NULL,
  attempts     INTEGER NOT NULL DEFAULT 0,
  correct      INTEGER NOT NULL DEFAULT 0,
  wrong        INTEGER NOT NULL DEFAULT 0,
  last_correct INTEGER,               -- 0/1/NULL
  updated_at   INTEGER NOT NULL,      -- エポックミリ秒
  PRIMARY KEY(profile_id, qid)
);

CREATE TABLE IF NOT EXISTS activity(
  profile_id INTEGER NOT NULL,
  day        TEXT NOT NULL,           -- 'YYYY-MM-DD'（クライアントのローカルTZ）
  PRIMARY KEY(profile_id, day)
);
```

- スキーマは起動時の `init_db()` で自動作成される（マイグレーションツールは無い）
- 旧スキーマ対応として、`profiles` に `password_hash` 列が無ければ `ALTER TABLE` で追加する
- **外部キー制約は張られていない**。ユーザーを手で削除するときは `records` と `activity` も
  一緒に消すこと（→ [運用](Operations)）
- `records.qid` はカートリッジの問題 ID。カートリッジを差し替えても記録は残るので、
  **問題 ID を作り直すと過去の成績が別問題に紐付く**点に注意

## 環境変数

| 変数 | 既定 | 用途 |
|---|---|---|
| `APP_DIR` | `../app` | 静的アプリのパス |
| `CARTRIDGE_DIR` | `cartridges/` 配下の唯一のカートリッジ | 配信するカートリッジ。複数ある場合は指定必須 |
| `DB_PATH` | `./data/records.db` | SQLite ファイル |
| `SECRET_KEY` | ランダム生成 | セッション署名鍵。**本番では固定必須** |
| `SIGNUP_CODE` | なし | 設定すると新規登録に招待コードを要求 |
| `DEMO_MODE` | なし | `1` でデモモード |
| `COOKIE_SECURE` | `0` | `1` で Secure クッキー |
| `COOKIE_PATH` | `/` | セッションクッキーのパス |
| `URL_PREFIX` | なし | サブパス配信時のプレフィックス |
| `PORT` / `HOST` | `8000` / `127.0.0.1` | ローカル実行時の待受 |

`CARTRIDGE_DIR` 未設定時は `cartridges/` 配下で `cartridge.json` を持つディレクトリを探し、
**ちょうど1つでなければ起動時に例外**になる。

```
RuntimeError: カートリッジを特定できません（2件）。CARTRIDGE_DIR を設定してください。
```

## オフライン方針

- 記録は**サーバーのみ**。オフラインでは記録できない（学習画面自体は動く）
- Service Worker は `/api/` をキャッシュしない（登録スコープ基準で判定）
- 詳細は [アーキテクチャ](Architecture)

## 関連

- [フロントエンド内部](Frontend-Internals) — API を呼ぶ側（`storage.js`）
- [運用](Operations) — ユーザー管理の SQL
- [デプロイ](Deployment) — 環境変数の設定
