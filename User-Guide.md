# ユーザーガイドの組み込み

学習者向けユーザーガイドは、試験ごとのカートリッジに同梱する。
アプリとガイドを同じデプロイ単位で管理できるため、試験ごとの説明や画面写真を
別サイトへ分離せず更新できる。

サンプル試験の実装は
[`cartridges/sample-exam/user_guide/`](https://github.com/Kumapapa2012/anyexam-prepkit/tree/main/cartridges/sample-exam/user_guide)
を参照。

## 配置

カートリッジ直下に `user_guide/` を作り、入口を `index.html` にする。
CSS、JavaScript、画像もこのフォルダ配下に置く。

```text
cartridges/my-exam/
├── cartridge.json
├── user_guide/
│   ├── index.html
│   ├── getting-started.html
│   └── assets/
│       ├── styles.css
│       └── images/
└── ...
```

ガイド内のページ、CSS、画像、アプリへの戻り先は相対リンクで指定する。
これにより、ルート配信とサブパス配信のどちらでも同じファイルを使える。

## 有効化

`cartridge.json` に `userGuide` を追加する。

```json
{
  "userGuide": {
    "enabled": true,
    "label": "📖 試験アプリの使い方"
  }
}
```

`enabled: true` のとき、ビルダーは `user_guide/index.html` の存在を確認し、
ガイド一式を `dist/user_guide/` へコピーする。`label` はログイン画面とホームに表示する文言。
設定を省略したカートリッジではユーザーガイドのリンクを表示しない。

## 配信と画面動作

サーバーは次の URL を提供する。

| URL | 動作 |
|---|---|
| `/user_guide` | `/user_guide/` へリダイレクト |
| `/user_guide/` | `user_guide/index.html` を表示 |
| `/user_guide/<path>` | ガイド内のHTML、CSS、JavaScript、画像を表示 |

`URL_PREFIX` を設定した環境では、そのサブパスを含む URL になる。
ログイン画面とホームのガイドリンクは常に別タブで開き、`rel="noopener"` を指定する。
ガイド専用の Docker コンテナ、ポート、GitHub Pages は不要。

## ビルドと確認

```bash
python core/tools/build_cartridge.py cartridges/my-exam
```

起動後、次を確認する。

1. ログイン画面とホームに指定したラベルが表示される
2. リンクが別タブで `/user_guide/` を開く
3. ガイド内のページ、CSS、画像が表示される
4. ガイドからアプリへ戻るリンクが正しい
5. `/user_guide` が末尾スラッシュ付き URL へリダイレクトされる

ガイドを更新した場合も、カートリッジを再ビルドしてアプリを再デプロイする。
オフライン利用者へ確実に更新を配る必要がある場合は、`core/app/sw.js` のキャッシュ版数も上げる。

## 既存の外部ガイドから移行する

1. 外部サイトのHTML、CSS、JavaScript、画像をカートリッジの `user_guide/` へ移す
2. 外部サイトを指すリンクを相対リンクまたは `/user_guide/` への導線へ置き換える
3. `cartridge.json` の `userGuide.enabled` を有効にする
4. ビルド後に全ページと画像を確認する
5. 新しいアプリを公開した後、旧サイトの公開設定を停止する

旧 URL を先に停止すると既存利用者のリンク切れが起きるため、新しいアプリの反映を確認してから停止する。
