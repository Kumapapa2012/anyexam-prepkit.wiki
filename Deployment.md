# デプロイ

## 公開前チェックリスト

不特定多数に URL を渡す前に、必ず確認する。

- [ ] **`SECRET_KEY` を固定の長いランダム値に設定した**
      未設定だと起動のたびにランダム生成され、再起動やスケールアウトで全員ログアウトになる
      ```bash
      python -c "import secrets;print(secrets.token_hex(32))"
      ```
- [ ] **`SIGNUP_CODE` を設定した**（招待制にする場合）／または **`DEMO_MODE=1` にした**（公開デモの場合）
      どちらもしないと、URL を知っている誰でも登録できる
- [ ] **HTTPS 経由なら `COOKIE_SECURE=1`**
- [ ] `DB_PATH` が**永続化された場所**を指している（コンテナの揮発領域でないこと）
- [ ] カートリッジを最新の内容でビルドした（`docker compose build` なら自動）
- [ ] フロントを変更したなら `core/app/sw.js` の `CACHE` 版数を上げた（→ [運用](Operations)）

---

## Docker Compose（NAS・自宅サーバー向け）

```bash
docker compose up -d --build      # http://<HOST>:8000/
```

`docker-compose.yml`:

```yaml
services:
  quiz:
    build:
      context: .
      args:
        CARTRIDGE: sample-exam        # 配信するカートリッジ
    image: anyexam-prepkit
    container_name: anyexam-prepkit
    ports:
      - "8000:8000"
    volumes:
      - ./core/server/data:/srv/data  # SQLite を永続化
    environment:
      - TZ=Asia/Tokyo
      # - SECRET_KEY=ここに長いランダム文字列
      # - SIGNUP_CODE=好きな合言葉
      # - COOKIE_SECURE=1
    restart: unless-stopped
```

公開時はコメントアウトされている3つを有効にする。

### カートリッジの切り替え

`build.args.CARTRIDGE` を変えて **再ビルド**する（`dist/` はイメージビルド時に生成されるため、
`up -d` だけでは反映されない）。

```bash
docker compose up -d --build
```

コマンドラインから指定する場合:

```bash
docker build --build-arg CARTRIDGE=my-exam -t anyexam-prepkit .
```

### Dockerfile の要点

```dockerfile
FROM python:3.12-slim
WORKDIR /srv
COPY core/server/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
COPY core/ ./core/
COPY cartridges/ ./cartridges/

ARG CARTRIDGE=sample-exam
RUN python core/tools/build_cartridge.py "cartridges/${CARTRIDGE}"

ENV APP_DIR=/srv/core/app \
    CARTRIDGE_DIR=/srv/cartridges/${CARTRIDGE} \
    DB_PATH=/srv/data/records.db

EXPOSE 8000
WORKDIR /srv/core/server
CMD exec gunicorn -b 0.0.0.0:${PORT:-8000} -w 2 --timeout 60 --preload app:app
```

- `dist/` はコミットされないので、イメージビルド中に生成する
- gunicorn 2 ワーカー。SQLite は WAL モードで低負荷の同時書込みに対応する
- 待受ポートは `PORT` があればそれに従う（Cloud Run など実行環境がポートを指定する場合に追従）
- `--preload` でワーカー起動前にアプリを読み込む（`init_db()` が1回で済む）

---

## Cloud Run（公開デモ向け）

`DEMO_MODE=1` で動かす公開デモ向けの構成。`SECRET_KEY` は鍵なのでファイルに書かず、
デプロイ時に渡す。

### 初回デプロイ

`Dockerfile` の `ARG CARTRIDGE` は既定が `sample-exam` なので、build-arg を渡さなくても
サンプル試験のイメージになる。リポジトリのルートから実行する。

```bash
SECRET_KEY=$(python -c "import secrets;print(secrets.token_hex(32))")
gcloud run deploy sample-exam --source . --region asia-northeast1 --allow-unauthenticated --set-env-vars "TZ=Asia/Tokyo,DEMO_MODE=1,COOKIE_SECURE=1,DB_PATH=/srv/data/records.db,SECRET_KEY=$SECRET_KEY"
```

```powershell
# PowerShell
$key = python -c "import secrets;print(secrets.token_hex(32))"
gcloud run deploy sample-exam --source . `
  --region asia-northeast1 --allow-unauthenticated `
  --set-env-vars "TZ=Asia/Tokyo,DEMO_MODE=1,COOKIE_SECURE=1,DB_PATH=/srv/data/records.db,SECRET_KEY=$key"
```

`PORT` は Cloud Run が予約変数として渡すので指定しない（`Dockerfile` の `CMD` が
`${PORT:-8000}` で追従する）。

### 2 回目以降（更新デプロイ）

**`--set-env-vars` は付けない。** 付けると渡した値で全置換になり、`SECRET_KEY` が
変わって既存セッションが全部切れる。省略すればサービスに設定済みの環境変数がそのまま残る。

```bash
gcloud run deploy sample-exam --source . --region asia-northeast1
```

フロントを変更した場合は、先に `core/app/sw.js` の `CACHE` 版数を上げてからデプロイすること
（→ [運用](Operations)）。

### `gcloud run compose up` について

`deploy/cloudrun/compose.yaml` は Docker Compose 形式の同等の構成で、本来は次で上げられる。

```bash
export SECRET_KEY=$(python -c "import secrets;print(secrets.token_hex(32))")
cd deploy/cloudrun && gcloud run compose up compose.yaml --allow-unauthenticated --region asia-northeast1
```

> ⚠ **こちらは環境によっては使えない。**
> `run-compose` という gcloud コンポーネントが要るが、これはコンポーネントカタログに
> 載っていない環境がある（例: Windows / Cloud SDK 584.0.0 では
> `gcloud components install run-compose` が no-op で終わり、
> `ERROR: run-compose binary not installed` になる）。
> 動かない場合は上の `gcloud run deploy --source` を使う。結果は同じ。

`SECRET_KEY` が未設定なら compose 側でデプロイが中止される（`${SECRET_KEY:?…}`）。
毎回別の鍵にすると、デプロイのたびに既存セッションが無効になる。
維持したいなら同じ値を使い回すか、Secret Manager に置く。

### ルートの `docker-compose.yml` との違い

| 項目 | NAS 向け | Cloud Run 向け |
|---|---|---|
| ボリューム | `./core/server/data` をバインドマウント | **なし**（ファイルシステムが揮発性） |
| `COOKIE_SECURE` | 任意 | `1`（HTTPS 前提） |
| `DEMO_MODE` | 未設定 | `1` |
| `PORT` | `8000` を公開 | Cloud Run が予約変数として渡す（compose では指定不可） |

> ⚠ **Cloud Run では成績データが失われる。**
> SQLite はコンテナ内の書き込み可能領域に置かれ、インスタンスの入れ替えやスケールアウトで消える。
> `DEMO_MODE=1` と組み合わせた**デモ用途に限ること**。
> 成績を残したい公開運用をするなら、永続ボリューム（Cloud Run のボリュームマウント等）か
> 別のデータベースが要る。

---

## リバースプロキシ配下のサブパス配信

`https://example.com/app-quiz/` のようにサブパスで公開する場合、次の2つを設定する。

| 変数 | 値の例 | 役割 |
|---|---|---|
| `URL_PREFIX` | `/app-quiz` | `index.html` に `window._API_BASE` を注入し、フロントの API・カートリッジ取得先を揃える |
| `COOKIE_PATH` | `/app-quiz/` | セッションクッキーのスコープを合わせる |

`URL_PREFIX` は末尾スラッシュを落として扱われる。

nginx 側の例:

```nginx
location /app-quiz/ {
    proxy_pass         http://127.0.0.1:8000/;
    proxy_set_header   Host              $host;
    proxy_set_header   X-Forwarded-Proto $scheme;
}
```

Service Worker は固定の `/api/` ではなく登録スコープ基準で API を判別するので、
サブパスでも API がキャッシュされることはない。

---

## 環境変数まとめ

| 変数 | 既定 | 用途 |
|---|---|---|
| `APP_DIR` | `../app` | 静的アプリのパス |
| `CARTRIDGE_DIR` | `cartridges/` 配下の唯一のカートリッジ | 配信するカートリッジ。複数あるなら指定必須 |
| `DB_PATH` | `./data/records.db` | SQLite ファイル |
| `SECRET_KEY` | ランダム | セッション署名鍵。**本番では固定必須** |
| `SIGNUP_CODE` | なし | 設定すると新規登録に招待コードを要求 |
| `DEMO_MODE` | なし | `1` でデモモード |
| `COOKIE_SECURE` | `0` | `1` で Secure クッキー |
| `COOKIE_PATH` | `/` | セッションクッキーのパス |
| `URL_PREFIX` | なし | サブパス配信時のプレフィックス |
| `PORT` / `HOST` | `8000` / `127.0.0.1` | ローカル実行時の待受 |
| `TZ` | — | コンテナのタイムゾーン（compose では `Asia/Tokyo`） |

## 関連

- [運用](Operations) — 公開後の日常運用
- [サーバー API](Server-API) — 認証とデータベース
- [FAQ](FAQ)
