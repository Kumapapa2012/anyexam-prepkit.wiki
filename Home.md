# anyexam-prepkit Wiki

**anyexam-prepkit** は、試験対策アプリを「コア＋カートリッジ」の2層で作るフレームワーク。

試験ごとの問題データと設定を **カートリッジ**（`cartridges/<id>/` というフォルダ1つ）にまとめ、
**コア**（`core/`）がそれを読み込んで練習アプリとして動かす。コアは試験の中身を一切知らないため、
カートリッジを差し替えるだけで別の試験に対応できる。同梱の
[サンプル試験カートリッジ](https://github.com/Kumapapa2012/anyexam-prepkit/tree/main/cartridges/sample-exam)
をそのまま動かして、何ができるか確かめられる。

構成は静的 PWA（素の HTML/CSS/JS、ビルド不要）＋ Flask + SQLite の1プロセス。
単一選択／複数選択、画像・音声・動画つきの問題、3種類の出題アルゴリズム、本番モード（時間制限つき）、
誤答の復習ループ、ユーザー別の成績記録、デイリーストリーク、オフライン学習、デモモードを備える。

> 🚀 **まず動くものを見たいなら → [サンプル試験のデモ](https://sample-exam-fi6t4ooshq-an.a.run.app/)**
> 登録不要、「デモ開始」ボタン1つで 60 問の練習を始められる。`DEMO_MODE=1` の Cloud Run で動いていて、
> 成績は残らない（→ [運用](Operations)）。

> 🎓 **この Wiki は、カートリッジを作る人・アプリを運用する人向けです。**
> 学習者向けユーザーガイドは各カートリッジに同梱し、アプリのログイン画面・ホームから
> 同一 URL 配下の `/user_guide/` を別タブで開きます。
> 組み込み方は [ユーザーガイドの組み込み](User-Guide) を参照してください。

---

## 目的別の読み始め方

| やりたいこと | 読むページ |
|---|---|
| ブラウザで動くものを見たい | [サンプル試験のデモ](https://sample-exam-fi6t4ooshq-an.a.run.app/)（別サイト） |
| とりあえず動かしてみたい | [Getting Started](Getting-Started) |
| 自分の試験のカートリッジを作りたい | [カートリッジ作成チュートリアル](Cartridge-Tutorial) → [問題ファイルの形式](Question-Format) |
| `cartridge.json` の項目を調べたい | [cartridge.json リファレンス](Cartridge-Reference) |
| コアを変更せず試験独自の動作を追加したい | [Cartridge Extensions](Cartridge-Extensions) |
| ビルドで問題が正しく分類されない | [ビルドパイプライン](Build-Pipeline) |
| 公開・デプロイしたい | [デプロイ](Deployment) |
| ユーザー管理・バックアップをしたい | [運用](Operations) |
| コアの実装を読みたい・手を入れたい | [アーキテクチャ](Architecture) → [フロントエンド内部](Frontend-Internals) → [サーバー API](Server-API) |
| エラーで詰まった | [FAQ・トラブルシューティング](FAQ) |
| 学習者向けガイドをカートリッジに組み込みたい | [ユーザーガイドの組み込み](User-Guide) |

## ページ一覧

### はじめに
- **[Getting Started](Getting-Started)** — インストールからサンプル試験の起動まで
- **[アーキテクチャ](Architecture)** — コア／カートリッジ分離の考え方と3層構成

### カートリッジを作る
- **[カートリッジ作成チュートリアル](Cartridge-Tutorial)** — ゼロから1つ作る通し手順
- **[cartridge.json リファレンス](Cartridge-Reference)** — 設定キーの全仕様
- **[Cartridge Extensions](Cartridge-Extensions)** — 設定・Hook・追加CSS、既存カートリッジとの互換性
- **[ユーザーガイドの組み込み](User-Guide)** — カートリッジ内のガイドをアプリと同じURLで配信
- **[問題ファイルの形式](Question-Format)** — 問題・選択肢・メディアのスキーマ
- **[ビルドパイプライン](Build-Pipeline)** — `build_cartridge.py` の挙動と分類ロジック

### 運用する
- **[デプロイ](Deployment)** — Docker / Cloud Run / サブパス配信 / 公開前チェック
- **[運用](Operations)** — ユーザー管理・デモモード・バックアップ・キャッシュ更新

### 開発者向け
- **[サーバー API](Server-API)** — エンドポイント仕様と DB スキーマ
- **[フロントエンド内部](Frontend-Internals)** — 画面遷移・出題アルゴリズム・各モジュール

### 困ったとき
- **[FAQ・トラブルシューティング](FAQ)**

---

このアプリの実装状況を正とした説明を心がけている。記述とコードが食い違っていたら
[Issue](https://github.com/Kumapapa2012/anyexam-prepkit/issues) で知らせてほしい。
