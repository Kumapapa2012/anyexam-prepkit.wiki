# 運用

公開後の日常的な作業。

## デモモード

`DEMO_MODE=1` を設定すると、不特定多数に URL を渡す公開デモ向けの挙動になる。

| 通常モード | デモモード |
|---|---|
| 新規登録タブあり | **新規登録タブと入力欄を伏せる**。`POST /api/register` も 403 |
| 「ログイン」ボタン | **「デモ開始」ボタン1つ** |
| ユーザーを自分で作る | 押すと `demo{エポック秒}` を自動作成して即ログイン |

- パスワードはランダム生成され、クライアントには返されない → **同じユーザーで再ログインはできない**
- 毎回新しいユーザーになるので**成績は常に空から始まる**。セッションが有効な間は通常どおり記録される
- 同じ秒に複数人が開始した場合は短いランダム文字を足して衝突を避ける
- 学習画面と動作そのものは通常モードと変わらない

デモユーザーは使い捨てなので DB に溜まる。定期的な掃除は下記「デモユーザーの掃除」を参照。

## ユーザー管理

SQLite を直接操作する。`$DB` は `DB_PATH` に合わせて読み替えること
（既定 `core/server/data/records.db`、Docker なら `/srv/data/records.db`）。

### 一覧

```bash
sqlite3 $DB "SELECT id, name, datetime(created_at/1000, 'unixepoch', 'localtime') FROM profiles;"
```

### パスワード変更（即時反映・再起動不要）

```bash
sudo docker exec <container> python3 -c "
from werkzeug.security import generate_password_hash
import sqlite3, os
conn = sqlite3.connect(os.environ['DB_PATH'])
cur = conn.execute('UPDATE profiles SET password_hash=? WHERE name=?',
    (generate_password_hash('新パスワード'), 'ユーザー名'))
conn.commit()
print(f'変更完了: {cur.rowcount}件')
"
```

パスワードのハッシュ化に werkzeug が要るため、`sqlite3` コマンドではなく
コンテナ内の Python で実行する。

### ユーザー削除

**外部キー制約が無い**ので、`records` と `activity` も手で消す。

```bash
sqlite3 $DB "
BEGIN;
DELETE FROM records  WHERE profile_id=<id>;
DELETE FROM activity WHERE profile_id=<id>;
DELETE FROM profiles WHERE id=<id>;
COMMIT;
"
```

### デモユーザーの掃除

デモユーザーは `demo` + エポック秒（+ ランダム文字）という名前になる。
30日より古いものを消す例:

```bash
sqlite3 $DB "
BEGIN;
DELETE FROM records  WHERE profile_id IN (SELECT id FROM profiles WHERE name LIKE 'demo%' AND created_at < (strftime('%s','now') - 2592000) * 1000);
DELETE FROM activity WHERE profile_id IN (SELECT id FROM profiles WHERE name LIKE 'demo%' AND created_at < (strftime('%s','now') - 2592000) * 1000);
DELETE FROM profiles WHERE name LIKE 'demo%' AND created_at < (strftime('%s','now') - 2592000) * 1000;
COMMIT;
"
```

実行前に `SELECT COUNT(*) FROM profiles WHERE name LIKE 'demo%' AND …;` で件数を確認すること。
なお通常モードでも `demo…` という名前のユーザーは登録できるので、消す前に一覧で確かめる。

### ユーザー自身によるリセット

アプリの成績画面から `POST /api/reset` を呼べる。自分の `records` と `activity` が全消去され、
プロフィールは残る。管理者が代行する必要はない。

## バックアップ

SQLite は WAL モードで動いているので、`.db` ファイルだけをコピーしても
`-wal` に未反映の書き込みが残っていることがある。`sqlite3` の `.backup` を使う。

```bash
sqlite3 $DB ".backup '/backup/records-$(date +%Y%m%d).db'"
```

Docker の場合、`docker-compose.yml` のバインドマウント
（`./core/server/data:/srv/data`）ごとバックアップしてもよいが、
稼働中なら `.backup` のほうが安全。

```bash
docker exec <container> sqlite3 /srv/data/records.db ".backup '/srv/data/backup.db'"
docker cp <container>:/srv/data/backup.db ./records-backup.db
```

> Cloud Run 構成ではファイルシステムが揮発性のため、バックアップ対象にできる永続データが無い
> （→ [デプロイ](Deployment)）。

## フロントエンドを更新したとき

`core/app/` の HTML/CSS/JS を変更したら、**`core/app/sw.js` の `CACHE` 版数を必ず上げる。**

```js
const CACHE = 'quiz-v16';   // → 'quiz-v17'
```

Service Worker は `activate` で `CACHE` 以外のキャッシュをすべて削除するので、
版数を上げることが配信中クライアントへの強制更新になる。
版数を据え置くと、ネットワーク優先の取得が成功する限り新しいファイルは届くが、
オフライン時や取得失敗時に古いキャッシュが混ざり、原因の分かりにくい不整合になる。

カートリッジ（問題データ）だけを変更した場合は、`build_cartridge.py` を実行して
`dist/` を作り直せばよい（`cartridge.json` / `questions.json` はネットワーク優先で取得される）。
確実に配りたいときは、あわせて版数を上げる。

## 問題データを差し替えるときの注意

`records.qid` はカートリッジの問題 ID をそのまま持っている。
**問題 ID を振り直すと、過去の成績が別の問題に紐付く。**

- 問題文の修正・解説の追加 → ID を変えなければ成績はそのまま引き継がれる
- 問題の削除 → その ID の記録は DB に残るが、どの問題にも対応しなくなる（実害はないが増え続ける）
- 問題の入れ替え → **ID を再利用しない**。新しい ID を振る

大きく作り直す場合は、利用者に `POST /api/reset` を促すか、
運用側で `records` を消すことを検討する。

## 使い方ガイドのリンク

ログイン画面とホームに出る「📖 使い方ガイド」のリンク先は
`core/app/js/config.js` で変える。

```js
window.APP_CONFIG = {
  userGuide: {
    url: 'https://kumapapa2012.github.io/anyexam-prepkit/user_guide/index.html',
    label: '📖 使い方ガイド',
  },
  // ...
};
```

- `url` を `''` にするとリンク自体を出さない
- 自前のガイドを用意したなら、その URL に差し替える
- 編集後は `sw.js` の `CACHE` 版数を上げる

## 応援メッセージの編集

デイリーストリークのマイルストーンと文言は `core/app/js/config.js` に集約されている。

```js
window.APP_CONFIG = {
  streak: {
    milestones: [
      { at: 3, messages: ['その調子！がんばって！', 'まだまだこれから！', ...] },
      { at: 7, every: 7, messages: ['いい調子だね！これからも続けて！', ...] },
    ],
  },
};
```

- `at` に一致したとき、または `every` 指定時は `at` 以降 `every` の倍数のときに発火
- `messages` から1つがランダムに選ばれる
- その日初めて達成したときだけ表示される
- 条件に複数一致した場合は**配列の後ろにあるものが優先**される

編集後は `sw.js` の `CACHE` 版数を上げる。

## ログ

専用のロギング設定は無い。gunicorn の標準出力・標準エラーがそのままログになる。

```bash
docker compose logs -f quiz
```

フロント側のエラー（記録 POST の失敗、メディアの読み込み失敗、不正な `src` など）は
ブラウザのコンソールに `console.warn` / `console.error` で出る。

## 関連

- [デプロイ](Deployment)
- [サーバー API](Server-API) — DB スキーマ
- [FAQ](FAQ)
