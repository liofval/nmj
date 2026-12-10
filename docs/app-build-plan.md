# チケットサイト 実装の進め方（プロトタイプ → アプリ）

[チケットサイトのプロトタイプ](ticket/)（`docs/ticket/`、12/8 のカラフル版）を、[実装計画](implementation-plan.md)の構成（Hono・HonoX・Cloudflare Workers・PostgreSQL）で動くアプリにする手順。実装計画が「何で作るか・どの段階で何を完成とするか」を決めているのに対し、この文書は「プロトタイプのどこをどう移すか・どの画面をいつ作るか」を決める。

コードはまだ書いていない。技術の選定は提案で、[着手前に決めること](#着手前に決めること)の確認後に確定する。

## 前提

- アプリのコードは**このリポジトリとは別のリポジトリ**に置く。この `nmj` は資料（GitHub Pages）のまま残す。
- 日程は[メディア開発スケジュール](schedule-ticket.html)（12/3 版）に合わせる。1/15 に無料申込の通し操作、2/5 に有料申込の Sandbox 検証、2/25 に公開判定。
- 接続検証は 12/7〜12/11 の予定だったが、12/10 時点で未着手。12/18 までに終える前提で下の工程を組んだ。後ろの工程の余裕はこの分だけ減る。
- 記事・フォロー・保存・一斉通知は、スケジュールどおり初回公開の必須機能に含めない（[画面の対応表](#画面とルートの対応)で「後続」とした）。

## アプリのリポジトリ

| 項目 | 案 |
| --- | --- |
| 名前・置き場所 | `liofval/nmj-tickets`（決定。非公開） |
| パッケージ管理 | pnpm。Node は LTS を `.nvmrc` で固定 |
| ビルド・開発サーバー | HonoX（Vite）。`wrangler dev` で Workers と同じ実行環境で確認 |
| DB | ローカルは Docker の PostgreSQL。検証・本番はマネージド PostgreSQL ＋ Hyperdrive |
| テスト | 業務ルールは Vitest、Workers 上の API は `@cloudflare/vitest-pool-workers`、通し操作は Playwright |
| CI | GitHub Actions で型検査・テスト・ビルド。マイグレーションの適用は CI と分ける |

ディレクトリは[実装計画の「実装する単位」](implementation-plan.md#実装する単位)を使い、プロトタイプから移す分を次のように足す。

```text
app/
  routes/            画面（下の対応表のURL）
  islands/           ブラウザで動く部分（検索・申込フォーム・受付など）
  components/        Header・Footer・カード・ピルなど。プロトタイプの共通部品
  styles/            プロトタイプの CSS をそのまま移す
  lib/format.ts      日付・金額の表示（NMT.fmt）
  server/            API・認証・業務処理・DBアクセス（実装計画どおり）
public/assets/       プロトタイプの assets/ と badge
prisma/schema.prisma docs/schema.prisma v0.5 から始める
```

`schema.prisma` は、アプリのリポジトリへ移した時点でそちらを正とする。`docs/schema.prisma` と [DB 設計](db-design.md)には移した日と移動先を書き、以後は更新しない。

## プロトタイプの移し方

プロトタイプは静的 HTML で、画面ごとのスクリプトが `data.js`（localStorage のモック DB）を呼び、HTML 文字列を組み立てている。これを「サーバーで HTML を作り、操作が必要な所だけブラウザで動かす」形に分ける。

| プロトタイプ | アプリ | 移し方 |
| --- | --- | --- |
| `style.css` と画面群の CSS（`events` `flow` `media` `org` `manage`） | `app/styles/` | **そのまま移す**。トークン・クラス名・ブレークポイントを変えない。画面群ごとにルートのレイアウトで読み込む |
| `common.js` のヘッダー3種・フッター | `components/` の `Header` `HeaderV2` `HeaderOrg` `Footer` | `data-header` の種類と `data-active` を props にする。ログイン状態はサーバーから渡す |
| `common.js` の画面部品（カード・ピル・QR など） | `components/` | HTML 文字列 → JSX。`ui.esc()` は JSX の自動エスケープに置き換わる |
| `common.js` のモーダル・確認・トースト | `islands/` | 破壊的操作の確認（キャンセルが左）などの決まりは保つ |
| 各画面の `NMT.ready(...)` の中身 | `routes/` のサーバー側処理 ＋ 必要な所だけ island | 表示だけの部分はサーバーで作る |
| `data.js` の参照・一覧の関数 | `server/repositories/` | 名前と引数をできるだけ保ち、画面側の書き換えを減らす |
| `data.js` の操作（申込・決済・受付…） | `server/services/` ＋ API | 失敗を日本語の Error で返す決まりは保つ。権限は API 側で必ず確かめる |
| `NMT.fmt`・`NMT.LABEL`・`NMT.AREAS` | `lib/format.ts` ほか | ほぼそのまま TypeScript にする |
| `tests/ticket-data.test.js`（45件） | 業務ルールのテスト | v0.5 と食い違うもの（複数枠など）を直してから、サービス層のテストとして移す |
| DEMO バー・「いま」の固定・localStorage | なくす | 開発環境だけ、シードの利用者で入れる開発用ログインを用意する |
| `checkout.html` のモック決済 | Stripe Checkout へのリダイレクト | 2/5 の段階で置き換える。それまでは無料枠だけ |
| Top の名札（`../badge.html` を iframe） | `public/` の静的ページ | 当面は iframe のまま移す |

island にするのは、ブラウザで操作して画面がその場で変わる所だけ。

- 検索ボックスと「カレンダーで選ぶ…」（トップ・イベント一覧）
- 保存・フォローのボタン（後続）
- 申込の枠選択 → 質問 → 確認
- イベント作成・編集フォーム（枠・質問の追加と削除）
- 受付の QR 読み取りと手動受付
- モーダル・確認・トースト・SP のメニュー

## 画面とルートの対応

URL はファイル名と `?id=` から、意味の分かるパスに変える。「段階」は[スケジュールの完成条件](schedule-ticket.html)に合わせた。

| 区分 | 画面 | プロトタイプ | アプリの URL | 段階 |
| --- | --- | --- | --- | --- |
| 公開 | Home | `index.html` | `/` | 1/15 |
| 公開 | イベント一覧（カード・リスト）・検索 | `events.html` `events-list.html` | `/events`（`?view=list`、検索条件は今の引数） | 1/15 |
| 公開 | イベント詳細 | `event.html` | `/events/:id` | 1/15 |
| 公開 | 主催者ページ | `organizer.html` | `/o/:slug` | 1/15 |
| 公開 | カレンダー | `calendar.html` | `/calendar` | 2/19 まで |
| 参加者 | ログイン・初回設定 | `login.html` | `/login` | 1/15 |
| 参加者 | 申込（枠 → 質問 → 確認 → 完了） | `apply.html` | `/events/:id/apply` | 1/15（無料）、2/5（有料） |
| 参加者 | 決済の確認中・完了・失敗 | `checkout.html` | `/payments/:id` | 2/5 |
| 参加者 | マイページ・QR チケット | `mypage.html` `ticket.html` | `/me` `/me/tickets/:id` | 1/15 |
| 参加者 | プロフィール編集 | `profile.html` | `/me/profile` | 1/15 |
| 主催 | ダッシュボード | `dashboard.html` | `/manage/:org` | 1/15 |
| 主催 | 団体作成・団体の設定 | `group-new.html` `group-settings.html` | `/manage/new` `/manage/:org/settings` | 1/15（入金先の登録は 2/5） |
| 主催 | イベント作成・編集 | `event-create.html` | `/manage/:org/events/new` `/manage/events/:id/edit` | 1/15 |
| 主催 | 参加者リスト・CSV | `attendees.html` | `/manage/events/:id/attendees` | 1/15（CSV は 2/19 まで） |
| 主催 | 受付・QR で受付 | `checkin.html` | `/manage/events/:id/checkin` | 1/15 |
| 主催 | イベント移管 | `transfer.html` | `/manage/events/:id/transfer` | 後続 |
| 主催 | 告知配信 | `announce.html` | `/manage/events/:id/announce` | 後続 |
| 参加者 | フォロー中・保存したイベント | `following.html` `saved.html` | `/me/following` `/me/saved` | 後続 |
| 公開 | Media・記事 | `media.html` `article.html` | `/media` `/media/:slug` | 後続 |
| 運営 | 通報の確認 | `admin-reports.html` | `/admin/reports` | 後続（通報の受付だけ先に作るかは要相談） |

「後続」の画面も CSS と部品は先に移すので、あとから作る手間は画面の処理の分だけになる。

## プロトタイプと DB v0.5 の食い違い

プロトタイプは v0.4（10/8）のデータで作られている。移すときに v0.5 に合わせる。

| プロトタイプ | v0.5 | 移すときの対応 |
| --- | --- | --- |
| 申込で複数の枠を選べる（チェックボックス） | 1イベント1枠 | 枠の選択をラジオボタンにする。デザイン側に見た目の確認を頼む |
| `tickets` と `registrations` が別の表 | `Registration` に統合（1申込＝1QR） | チケット画面は `Registration` を読む |
| 決済が複数の枠（`slotIds`）を持つ | `Payment.slotId` が1つ | 申込と同じく1枠 |
| 質問の対象枠が配列 | 中間表 `RegistrationQuestionSlot` | イベント作成フォームの保存処理で変換 |
| 通報の対象が `targetId` | `eventId` か `organizerId` | 通報の画面を作るときに合わせる |
| 決済の確保期限 30 分をデモの時計で試す | `holdExpiresAt`（30分は仮置き） | 実時間で動かし、テストでは時刻を差し替える |

12/8 にイベント詳細から外した「申込時に聞かれること」は、申込画面での表示（回答を見る人・保持期間・利用目的）を必ず残す。

## 工程

| 期間 | 作業 | 終わりの確認 |
| --- | --- | --- |
| 12/10〜12/18 | **接続検証**。リポジトリ作成、HonoX を Workers で動かす、ローカル PostgreSQL に v0.5 を適用、Prisma を Workers から使う構成の確認、Google ログイン、Home を本物の CSS で1画面だけ SSR、island を1つ（検索ボックス）、ロックを伴うトランザクション | 検証環境の URL でログインし、DB から読んだイベントが Home に出る。DB・認証ライブラリを確定 |
| 12/21〜12/25 | **土台**。CSS とヘッダー・フッター・カード類の移植、セッション・権限・入力検証のミドルウェア、公開する列の許可リスト、CI、シード（プロトタイプの seed を移す） | 未ログイン・本人・owner・運営で見えるものが違うことをテストで確認 |
| 1/4〜1/15 | **無料申込**。公開画面（Home・一覧・詳細・主催者）、団体作成と設定、イベント作成・公開、無料申込、マイページ・QR、参加者リスト、受付 | 団体作成 → イベント公開 → 別の人が無料枠に申込 → QR で受付、を検証環境で通す |
| 1/18〜1/29 | **有料申込**。Checkout、Webhook の受信記録と Queue、期限切れの照合、返金の反映、決済画面 | Sandbox で成功・中断・Webhook の重複と順序違い・期限切れが定員と一致 |
| 2/1〜2/5 | **入金先**。Connect の登録と状態、手数料、団体設定の入金先 | 団体の入金先登録から購入・返金まで Sandbox で確認 |
| 2/8〜2/19 | **仕上げ**。カレンダー、CSV、通知、SP 表示の確認、権限・同時申込のテスト、復元手順 | [実装計画の公開前ケース](implementation-plan.md#テストと公開手順)を通す |
| 2/22〜2/25 | **公開判定** | スケジュールどおり |

各期間の終わりに、プロトタイプと並べて SP（390px）と PC（1440px）の見た目を比べる。

## 着手前に決めること

| # | 決めること | 案 | 期限 |
| --- | --- | --- | --- |
| 1 | 画面の移植の分担 | 土台と申込・決済は開発側。CSS と部品の移植をデザイン側（プロトタイプの作成者）と分けるか相談 | 12/11 |
| 2 | 初回公開に含める画面 | 上の表の「後続」以外 | 12/11（スケジュールの仕様確定と同時） |
| 3 | アプリのリポジトリにアクセスできる人 | 開発・デザインの担当者 | 12/11 |
| 4 | Cloudflare のアカウント・ドメイン・管理権限 | NMJ 名義のアカウントを作り、開発者を招待 | 12/14 |
| 5 | PostgreSQL の提供元 | 接続検証で候補を2つ試して決める。リージョン・バックアップからの復元・料金で比べる | 12/18 |
| 6 | 認証ライブラリ | v0.5 の `Session` 表をそのまま使える構成（Google ログインだけを扱う OAuth ライブラリ＋自前のセッション）を第一候補に、ほかの候補と比べる | 12/18 |

## 決まったこと

- アプリのリポジトリは `liofval/nmj-tickets`（12/10）。
- 移植を始めた時点でプロトタイプ（`docs/ticket/`）の更新を止める（12/10）。それ以降のデザイン変更はアプリのリポジトリへの PR で受ける。プロトタイプとアプリの両方に変更が入って食い違うのを防ぐため。
