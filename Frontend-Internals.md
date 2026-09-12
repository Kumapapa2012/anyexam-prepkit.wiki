# フロントエンド内部

`core/app/` の中身。素の HTML/CSS/JS で、ビルドステップも依存パッケージも無い。
ファイルを編集して `sw.js` の `CACHE` 版数を上げれば、それが反映になる。

## モジュール構成

読み込み順は `index.html` の `<script>` の並び。後のモジュールが前のグローバルを使う。

| ファイル | グローバル | 役割 |
|---|---|---|
| `js/config.js` | `window.APP_CONFIG` | UI 文言・リンクの設定（使い方ガイドの URL、ストリークのマイルストーン） |
| `js/cartridge.js` | `window.Cartridge` | カートリッジの取得とブランディング反映。**コアが試験固有の値に触れる唯一の場所** |
| `js/media.js` | `window.Media` | 画像・音声・動画の描画、停止、先読み |
| `js/mascot.js` | `window.Mascot` | マスコット「アジー」の SVG 描画 |
| `js/audio.js` | `window.Sound` | Web Audio による効果音の合成 |
| `js/storage.js` | `window.Store` | API クライアント＋記録・活動日のキャッシュ |
| `js/app.js` | （即時実行・非公開） | 画面遷移・出題選択・クイズ進行・結果・成績 |
| `sw.js` | — | Service Worker（オフライン） |

## 画面

`index.html` に7つの `<section class="screen">` が並び、`app.js` の `show(id)` が
`hidden` クラスを付け外しして切り替える（ルーターは無い）。

| ID | 画面 |
|---|---|
| `screen-home` | ホーム（ログイン／新規登録、ストリークバッジ、成績へ） |
| `screen-setup` | セッション設定（出題タイプ・問題数の選択） |
| `screen-quiz` | 出題（問題・選択肢・フィードバック・タイマー） |
| `screen-examlist` | 本番モードの解答一覧（見直しフラグ付き） |
| `screen-result` | 結果（スコア・合否・セクション内訳・ストリーク） |
| `screen-review` | 復習（誤答の一覧と解説） |
| `screen-stats` | 成績（通算の統計とセクション別正答率） |

## 起動シーケンス

```
Cartridge.load()                       … cartridge.json と questions.json を並行取得
  └─ applyCartridge(c)
       ├─ QUESTIONS, SECTIONS, PASS, EXAM_N, EXAM_SEC, NORMAL_N を設定
       ├─ Cartridge.apply(c)           … title / lang / theme-color / 見出し / 副題
       ├─ Media.precache(c.assets)     … Service Worker へ先読み指示
       └─ セッション選択のラベルを生成
  └─ setTimeout(boot, 600)             … ローダー演出
       ├─ bind()                       … 全イベントハンドラを登録
       ├─ initHome()                   … GET /api/me でログイン状態を確認
       ├─ startPendingQ()              … URL の ?id=<qid> があればその問題を直接起動
       └─ serviceWorker.register('sw.js')
```

カートリッジの取得に失敗すると、ローダーに
`問題データを読み込めませんでした。再読み込みしてください。` が出て起動しない。

## 出題選択アルゴリズム

`buildSession()` が状態に応じて3つのうち1つを呼ぶ。本番モードは常に `pickRatio()`。

### `pickRandom(n)`

問題バンク全体をシャッフルして先頭 n 問。

### `pickRatio(n)` — 本番比率

セクションごとに `Math.round(n * ratio)` 問ずつ抜き出す。
端数で n に足りなければ残りプールからランダムに補充し、多ければ削る。最後に全体をシャッフルする。

在庫が足りないセクションがあると、そのぶんは他セクションから補充される（比率どおりにならない）。

### `pickWeak(n)` — 間違え優先

各問題に重みを付けて降順ソートし、上位 n 問を採る。

| 条件 | 重み |
|---|---|
| 記録なし（未挑戦） | `100 + random()` — **最優先** |
| 記録あり | `誤答率 × 60 + (直近が誤答なら 20) + (挑戦2回未満なら 10) + random()` |

`random()`（0〜1）が同点のタイブレークになる。誤答率は `wrong / attempts`。
つまり「未挑戦 → よく間違える → 直近で間違えた → 挑戦回数が少ない」の順に優先される。

記録は `Store.records()` のキャッシュから読むので、
セッション開始前に `Store.loadRecords()` が済んでいる必要がある。

## 採点

```js
const isMulti = (q) => q.type === 'multi' || q.type === 'multiple';

function isCorrect(q, ans) {
  if (!ans || !ans.length) return false;
  if (!isMulti(q)) return q.correct.includes(ans[0]);
  return ans.length === q.correct.length && ans.every((k) => q.correct.includes(k));
}
```

- 単一選択：選んだキーが `correct` に含まれていれば正解
- 複数選択：**要素数が一致し、かつ全要素が `correct` に含まれる**＝集合の完全一致
- 未回答は常に誤答

回答 `state.answers[i]` は選択キーの配列（未回答は `null`）。
複数選択のトグルは選択順に依存しないよう、選択肢の並び順にそろえて保持される。

`computeScore()` は正解数・パーセント（四捨五入）・合否（`pct / 100 >= PASS`）と
セクション別内訳を返す。

## 通常モードと本番モード

`examUI()` = `state.exam && state.phase !== 'remed'` が本番専用 UI の出し分けを決める
（復習ループ中は本番でも通常モードと同じ流れになる）。

| | 通常モード | 本番モード |
|---|---|---|
| 問題数 | `session.normalLength`（既定10） | `exam.questionCount` |
| 制限時間 | なし | `exam.timeLimitSec`。残り10分（600秒）で `warn` 表示、0で自動終了 |
| 回答直後 | 正誤フィードバックと解説を表示 | 表示せず次へ進む |
| 見直しフラグ | なし | あり（`screen-examlist` で一覧・ジャンプ） |
| 記録の送信 | 回答ごとに `Store.record()` | 同左（`next()` の中） |
| 出題選択 | ユーザーが選ぶ（ランダム／本番比率／間違え優先） | 常に `pickRatio()` |

## 復習ループ

セッションで誤答があると、全問正解するまで誤答を繰り返し出題できる。

```
finish()
  ├─ 復習対象か？ … state.remedEligible（セットアップ起動の通常セッション）
  │                  かつ 時間切れでない かつ 全問回答済み かつ 誤答あり
  ├─ Yes → showResult(score, {mode:'pending'})   … スコアは確定、ストリーク付与は保留
  │          └─ ユーザーが「復習する」→ startRemediation()
  │                └─ startRemedRound(誤答のみ)  … phase='remed'、round++
  │                     └─ finishRemedRound()
  │                          ├─ まだ誤答あり → startRemedRound(残りの誤答)  ← ループ
  │                          └─ 全問正解 → exitRemediation({mode:'final', remedDone:true})
  │                                          … ストリーク付与
  └─ No → showResult(score, {mode:'final'})
```

- **スコアは最初のセッションで確定**する。復習ラウンドの結果はスコアに影響しない
- 復習を中断した場合は `mode: 'aborted'` で結果画面に戻り、**ストリークは付与されない**
- 本番モードでも、結果画面の「間違えた問題を復習」から同じループに入れる
  （`startExamRemediation()`）
- 復習中の進捗表示は `復習2回目 3 / 5` の形

`exitRemediation()` が元のセッション（`origQs` / `origAnswers`）を復元するので、
復習後も `screen-review` には最初の誤答一覧が表示される。

## デイリーストリーク

日付判定はすべて**端末のローカルタイムゾーン**（`storage.js` の `localDay()`）。

```js
streakInfo() {
  const todayDone = activity.has(localDay());
  const d = new Date();
  if (!todayDone) d.setDate(d.getDate() - 1);   // 今日未達成なら昨日から数える
  let streak = 0;
  while (activity.has(localDay(d))) { streak++; d.setDate(d.getDate() - 1); }
  return { streak, todayDone };
}
```

- 1日に1回でもセッションを完了すれば当日達成（`markActivity()` → `POST /api/activity`）
- 今日まだ未達成でも、昨日までの連続は「継続中」として数える
  （ホームのバッジが `dim` クラスで薄く表示され、`（今日もやろう！）` が付く）
- 応援メッセージは**その日初めての達成時のみ**。条件と文言は `js/config.js`
- 条件に複数のマイルストーンが一致した場合、配列の後ろのものが優先される（`.pop()`）

## `Store`（`js/storage.js`）

API クライアントとキャッシュ。`window._API_BASE` を基準に URL を組み立てる。

| メソッド | 内容 |
|---|---|
| `me()` | `GET /api/me`。ログイン名とサーバーのデモモードを取得。失敗しても例外を投げない |
| `login()` / `register()` / `demoStart()` / `logout()` | 認証 |
| `loadRecords()` | `GET /api/records` をキャッシュへ。**セッション開始・成績表示の前に呼ぶ** |
| `records()` | キャッシュの同期アクセス `{qid:{a,c,w,last,ts}}` |
| `record(qid, correct)` | **キャッシュを即時更新してから非同期 POST**。失敗は `console.warn` のみ |
| `reset()` | `POST /api/reset` とキャッシュ破棄 |
| `loadActivity()` / `markActivity()` / `streakInfo()` | 活動日とストリーク |
| `summary(questions)` | キャッシュから通算統計とセクション別集計を算出 |

記録が「キャッシュ即時 + 非同期 POST」なので、**オフラインでは画面上は記録されたように見えるが
サーバーには残らない**。オフライン記録は設計上サポートしていない。

## `Media`（`js/media.js`）

- `innerHTML` を使わず `createElement` だけで DOM を組み立てる（HTML 断片を持ち込ませない）
- `safeSrc()` がカートリッジ内の相対パス以外を拒否（`://`、`//` 始まり、先頭 `/`、`..`）
- 自動再生しない。`controls` 必須、`preload="metadata"`
- `play` イベントで `Media.stopAll(自分)` を呼び、同時に複数鳴らない
- 読み込み失敗時は `<figure>` ごと DOM から取り除き、空になったコンテナを隠す
- `precache(srcs)` が Service Worker へ `postMessage({type:'precache', urls})` を送る

`app.js` 側では、選択肢のメディアは `innerHTML` で組んだボタン内の `.cmedia` へ
描画後に差し込む（`renderChoiceMedia()`）。

## `Sound`（`js/audio.js`）

Web Audio の `OscillatorNode` で効果音を合成する。**音源ファイルは無い**のでオフラインでも鳴る。

| メソッド | 音 |
|---|---|
| `correct()` | E5 → B5（triangle） |
| `wrong()` | G3 → D#3（sawtooth） |
| `finish()` | C-E-G-C のアルペジオ |
| `tap()` | 440Hz の短い音 |

`unlock()` を初回ユーザー操作で呼んで `AudioContext` を起こす
（ブラウザの自動再生制限への対応）。`enable(false)` で無効化できる。

## `Mascot`（`js/mascot.js`）

マスコット「アジー」をインライン SVG で描く。表情は
`neutral` / `happy` / `sad` / `celebrate` の4種で、`happy` と `celebrate` では頬の赤みが付き、
`sad` では目の形が変わる。SVG なので軽量でオフラインでも表示される。

## 言語切替

`state.lang`（`'ja'` / `'en'`）を `localStorage` の `af_lang` に保存する。

| 表示 | `lang === 'ja'` かつ訳がある | それ以外 |
|---|---|---|
| 問題文 | `question_ja` | `questionHtml` または `question` |
| 選択肢 | `text_ja` | `html` または `text` |
| 解説 | `explanation_ja` | `explanationHtml` または `explanation`、無ければ `（解説なし）` |
| メディアの代替テキスト | `alt_ja` / `caption_ja` | `alt` / `caption` |

クイズ画面での切替は、回答状態を保ったままテキストだけ差し替える（`refreshQuizLang()`）。

## Service Worker（`sw.js`）

```js
const CACHE = 'quiz-v17';
```

- **install**：`ASSETS` 配列（HTML/CSS/JS/アイコン/カートリッジの JSON/マニフェスト）をプリキャッシュ
- **activate**：`CACHE` 以外のキャッシュをすべて削除 → **版数を上げることが強制更新になる**
- **message**：`{type:'precache', urls}` を受けてメディアを後追いキャッシュ（1件の失敗で全体を落とさない）
- **fetch**：GET のみ対象。ネットワーク優先で、成功応答（`res.ok`）だけキャッシュに保存する。
  失敗時のみキャッシュへフォールバックし、ヒットしなければ**ナビゲーションだけ** `index.html` で代替
  （画像や音声に HTML を返さない）
- API 判定は登録スコープ基準（`SCOPE + 'api/'`）なので、サブパス配信でも API はキャッシュされない

## 変更するときの注意

- `core/app/` を触ったら **`sw.js` の `CACHE` 版数を上げる**（→ [運用](Operations)）
- 新しい JS ファイルを足したら `index.html` の `<script>` と `sw.js` の `ASSETS` の両方に加える
- 試験固有の値をコアに書かない。カートリッジから来るべき値は `applyCartridge()` を通す
- UI 文言のうち可変にしたいものは `js/config.js` へ

## 関連

- [アーキテクチャ](Architecture)
- [サーバー API](Server-API)
- [問題ファイルの形式](Question-Format)
