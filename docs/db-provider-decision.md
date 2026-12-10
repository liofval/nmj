# DB 提供元と認証ライブラリの比較（DEV-9）

NEXT MOVE TICKETS アプリの PostgreSQL 提供元と、Google ログインに使うライブラリを決めるための比較。構成は [実装計画](implementation-plan.md) のとおり Cloudflare Workers ＋ Hyperdrive ＋ PostgreSQL ＋ Prisma 7（`@prisma/adapter-pg`）。公開目標は 2027 年 1 月末。

この文書は提案。料金・プラン・リージョンは 2026 年 12 月 11 日に公式資料で確認した値で、為替は含めない（USD のまま）。DB の作成・課金リソースの作成は、この文書の作成には含めない。

## 結論（提案）

| 項目 | 提案 | 決める人の確認が必要な点 |
| --- | --- | --- |
| PostgreSQL | **Supabase Pro、東京リージョン（`ap-northeast-1`）を Postgres としてだけ使う**。Data API（PostgREST）は無効にする | PITR（月 $100）を公開時から付けるか。付けない場合は日次バックアップ＋自前の論理バックアップで、最大約 1 日分の巻き戻りを許容するか |
| 代替 | PITR を安く必須にしたい、または段階 0 で Supabase ＋ Hyperdrive の接続が安定しない場合は **AWS RDS for PostgreSQL（東京）** | AWS アカウントの用意と、VPC・セキュリティグループ・更新作業を誰が持つか |
| 認証 | **Google OAuth ＋ 自前の Session 表という設計は維持**。ただし `arctic` は 2026 年 7 月に非推奨（npm でも deprecated）になったので、**OAuth 部分は `oauth4webapi` に置き換える** | 置き換えの時期。段階 0 は `arctic` 3.7.0 固定のまま進め、段階 1 で置き換えるか、今すぐ置き換えるか |

理由の要点：

- 申込は `SELECT … FOR UPDATE` で Event・Slot を順にロックする。Worker と DB の往復が遠いとロックを持つ時間が延び、チケット公開直後の集中で詰まりやすい。利用者もデータも日本なので、東京にある DB を前提にした。Neon は東京リージョンがない。
- 小人数の運用で、OS・VPC・更新作業を持たずに済むものを優先した。Supabase は Hyperdrive の公式手順があり、ロールを分けられ、日次バックアップが Pro に含まれる。
- Prisma Postgres も東京にあるが、接続用の認証情報がすべて同じ全権限で、アプリ用とマイグレーション用のロールを分けられない（後述）。

## 前提にした条件

| 条件 | 内容 | 出典 |
| --- | --- | --- |
| 規模 | 当初は利用者数千人。チケット公開時に短時間の集中 | — |
| DB 機能 | 行ロック（`SELECT … FOR UPDATE`）、部分一意インデックス（CONFIRMED の `(eventId, userId)`、PENDING の決済など） | [DB 設計 v0.5](db-design.md) |
| 個人情報 | 本名・フリガナ・所属（学校）・自由回答。決済は Stripe（カード情報は持たない） | [DB 設計 v0.5](db-design.md) |
| 接続 | Workers から Hyperdrive 経由。Hyperdrive のクエリキャッシュは無効 | [実装計画](implementation-plan.md) |
| 復元 | 公開前に DB 復元の手順を通す | [実装計画](implementation-plan.md) |

行ロックと部分一意インデックスは PostgreSQL 本体の機能なので、下の候補はどれも使える。違いが出るのは、Hyperdrive の接続方式との相性と、復元・ロール分けの手段。

Hyperdrive はトランザクション単位のプーリングで、明示的なトランザクション内の行ロック・トランザクション単位の advisory lock は使える。セッション単位の advisory lock と、トランザクションをまたぐ `SET` は使えない（[How Hyperdrive works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/)）。v0.5 の設計はトランザクション内のロックだけなので影響しない。

## PostgreSQL 提供元の比較

### 一覧

| 観点 | Supabase（Postgres のみ） | Neon | AWS RDS for PostgreSQL | Prisma Postgres |
| --- | --- | --- | --- | --- |
| 東京リージョン | あり（`ap-northeast-1`） | **なし**。アジアはシンガポール・シドニー。作成後のリージョン変更不可 | あり（`ap-northeast-1`） | あり（Tokyo） |
| Hyperdrive 公式手順 | あり。直接接続の文字列を使う | あり。プールなしの文字列を使う | あり（RDS・Aurora） | あり。Hyperdrive 側の接続上限を Prisma 側の上限より低く設定する |
| 接続の注意 | 直接接続は既定で IPv6。IPv4 は有料アドオン（約 $4/月）。Hyperdrive の IPv6 対応は公式資料に記載なし | Neon のサーバーレスドライバーは使わず `pg` で直接 | 公開アクセスを有効にし、Cloudflare の IP 範囲から 5432 を許可する。非公開にするなら Cloudflare Tunnel | 認証情報はすべて全権限。ロール・表単位の制限不可 |
| ロールの分け方 | 自分でロールを作れる（Supabase の Prisma 手順も専用ロールを作る） | 自分でロールを作れる | 自分でロールを作れる | **分けられない** |
| バックアップ | Pro：日次（物理）7 日分 | スナップショット・定期バックアップ（有料プラン） | 自動バックアップ（保持 最大 35 日） | Starter・Pro：日次 7 日分（変更のあった日のみ） |
| PITR | 有料アドオン：7 日 約 $100/月、14 日 約 $200/月、28 日 約 $400/月 | 履歴の範囲で任意の時点へ戻す（Launch 最大 7 日、Scale 最大 30 日）。履歴保存 $0.20/GB・月 | 自動バックアップの保持期間内で任意の時点（約 5 分前まで） | Pro 7 日、Business 30 日 |
| 復元先 | 同じプロジェクトを上書き（復元中は停止）。別プロジェクトへの複製も可 | 同じブランチを上書き。上書き前の状態を自動でバックアップ用ブランチに残す | **新しいインスタンス**を作る（元は残る） | 新しい DB、または既存 DB を上書き |
| 当面の月額目安 | 約 $29（PITR 付きで約 $129） | 約 $15〜80（使用量次第） | 約 $43（db.t4g.small 単一 AZ） | $10（PITR なし）／$49（PITR 7 日） |
| 運用の手間 | 小。管理画面で完結。Data API の無効化が必要 | 小。使っていない間は停止（Launch は無効化可） | 中〜大。VPC・セキュリティグループ・パラメーター・バージョン更新・監視を自分で持つ | 小 |
| 判定 | **第一候補** | 東京がないため見送り | 代替 | ロールを分けられないため見送り |

### Supabase

- リージョン：東京（`ap-northeast-1`）を個別リージョンとして選べる。選んだリージョンに主なデータが保存される。general region（「Southeast Asia」など）は別の国に置かれる可能性があるので、個別リージョンを選ぶ（[Regions](https://supabase.com/docs/guides/platform/regions)）。
- Hyperdrive：Cloudflare の公式手順あり。プール済みの文字列ではなく直接接続の文字列を使う（[Hyperdrive × Supabase](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/supabase/)）。
- IPv4：直接接続は既定で IPv6 で、IPv4 にするには Pro 以上で IPv4 アドオン（$0.0055/時、約 $4/月）が必要（[IPv4 address](https://supabase.com/docs/guides/platform/ipv4-address)、[IPv4 料金](https://supabase.com/docs/guides/platform/manage-your-usage/ipv4)）。Hyperdrive が IPv6 だけの接続先に届くかは Cloudflare の資料に記載がない。IPv4 アドオンを付けた状態で接続エラーになったというコミュニティの報告も 1 件あり、解決は確認できなかった。**段階 0 で実際につないで確かめる。**
- Data API：Supabase は `public` スキーマの表を自動生成の REST API（anon キー）で公開する設定がある。Prisma だけで使うなら Data API を無効にする。無効にすると、権限や RLS に関係なく応答しなくなる（[Securing your API](https://supabase.com/docs/guides/api/securing-your-api)、[Prisma 手順](https://supabase.com/docs/guides/database/prisma)）。
- 接続数：Micro（1 GB）で DB 接続 60、Small（2 GB）で 90（[Compute and disk](https://supabase.com/docs/guides/platform/compute-and-disk)）。Hyperdrive 側の接続上限はこれより低く設定する。
- バックアップ：Pro は日次バックアップ 7 日分（物理バックアップ）。PITR は Pro 以上のアドオンで、計算サイズの条件はない。復元中はプロジェクトに接続できない。プロジェクトを削除するとバックアップも消え、戻せない。独自ロールのパスワードは日次バックアップに含まれず、復元後に再設定が必要（[Backups](https://supabase.com/docs/guides/platform/backups)）。
- 料金：Pro $25/月。$10/月分の計算クレジットが付き、Micro 1 つ分（$10/月）がまかなえる。Small は $15/月。ディスクは 8 GB まで含む。日次バックアップ 7 日は Pro に含む。SOC 2 は Team 以上（[Pricing](https://supabase.com/pricing)）。

### Neon

- リージョン：AWS の米国 3・欧州 2・シンガポール・シドニー・サンパウロ。東京はない。作成後にリージョンは変えられない（[Regions](https://neon.com/docs/introduction/regions)）。
- 東京がないことの影響：Hyperdrive のプールは DB の近くに置かれ、Worker との往復は利用者の近くから DB の近くまでになる。遠い地域からは 1 往復 20〜30 ms、近ければ 1〜3 ms（[How Hyperdrive works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/)）。申込のトランザクションはロック取得・確認・書き込みで数往復するので、ロックを持つ時間がその分延びる。Placement で Worker を DB の近くで動かせば緩和できるが、SSR 全体がシンガポール発になる。データ保存先も日本国外になる（後述）。
- Hyperdrive：公式手順あり。プールなしの文字列を使い、Neon のサーバーレスドライバーではなく `pg` を使う（[Hyperdrive × Neon](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/neon/)）。
- 復元：履歴の範囲で、タイムスタンプか LSN を指定してブランチを戻す。戻す前の状態は `{ブランチ名}_old_{時刻}` のブランチに残る。戻す前に過去時点へ読み取り専用で問い合わせて確認できる（[Instant restore](https://neon.com/docs/introduction/branch-restore)）。履歴は有料プランの既定 1 日、Launch 最大 7 日（[Plans](https://neon.com/docs/introduction/plans)）。
- 料金：Launch は最低料金なしの従量制。計算 $0.106/CU・時（1 CU ≒ 4 GB）、ストレージ $0.35/GB・月、履歴 $0.20/GB・月。Neon 自身の目安は、断続的な小規模利用で約 $15/月（[Pricing](https://neon.com/pricing)）。0.25 CU を常時起動にすると計算だけで約 $19/月、1 CU 常時で約 $77/月。IP 許可リスト・SOC 2・SLA は Scale のみ。
- 東京を条件にしなければ、料金と復元の使いやすさでは最も有利。

### AWS RDS for PostgreSQL（東京）

- リージョン：東京（`ap-northeast-1`）。
- Hyperdrive：公式手順あり。公開アクセスを有効にし、セキュリティグループで 5432 を開ける。手順の例は `0.0.0.0/0` だが、Cloudflare の IP 範囲だけに絞れる。非公開にするなら Cloudflare Tunnel（[Hyperdrive × RDS・Aurora](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/aws-rds-aurora/)、[Firewall and networking](https://developers.cloudflare.com/hyperdrive/configuration/firewall-and-networking-configuration/)）。
- 復元：自動バックアップの保持期間（最大 35 日）内の任意の時点に、**新しいインスタンスとして**復元する。トランザクションログは 5 分ごとに S3 へ送られる（[Point-in-time restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)）。元のインスタンスが残るので、確認してから切り替えられる。
- 料金（AWS 価格表 2026-12-10 公開版、東京、オンデマンド）：db.t4g.micro 単一 AZ $0.025/時、db.t4g.small 単一 AZ $0.05/時・マルチ AZ $0.101/時、gp3 ストレージ $0.138/GB・月、DB サイズを超えるバックアップ保存 $0.095/GB・月。t4g は CPU クレジット超過分に $0.075/vCPU・時がかかる場合がある（[RDS for PostgreSQL 料金](https://aws.amazon.com/rds/postgresql/pricing/)）。パブリック IPv4 は $0.005/時（[VPC 料金](https://aws.amazon.com/vpc/pricing/)）。
  - db.t4g.small 単一 AZ ＋ gp3 20 GB ＋ IPv4：36.50 ＋ 2.76 ＋ 3.65 ≒ **$43/月**。PITR（7 日など）は追加料金なし。
  - マルチ AZ にするとインスタンス代が約 2 倍（db.t4g.small で約 $74/月）。
- 運用：VPC、セキュリティグループ、パラメーターグループ、マイナーバージョン更新の時間帯、監視、AWS アカウントの権限管理を自分たちで持つ。小人数だとここが一番重い。

### Prisma Postgres

- リージョン：Tokyo を含む 6 リージョン。作成後に変更不可（[FAQ](https://www.prisma.io/docs/postgres/faq)）。
- Hyperdrive：公式手順あり。Hyperdrive の接続上限（`--origin-connection-limit`）を Prisma 側の上限より低くする（[Hyperdrive × Prisma Postgres](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/prisma-postgres/)）。
- ロール：接続用の認証情報はすべて同じ全権限で、読み取り専用や表・ロール単位に制限できない（[Direct connections](https://www.prisma.io/docs/postgres/database/direct-connections)）。アプリ用とマイグレーション用を分ける方針（[実装計画](implementation-plan.md)）を満たせないので見送る。
- 料金：Starter $10/月（100 万操作、10 GB、日次 7 日、PITR なし）、Pro $49/月（1,000 万操作、PITR 7 日）。SQL 1 文が 1 操作（[Pricing](https://www.prisma.io/pricing)、[Backups](https://www.prisma.io/docs/postgres/database/backups)）。

### 月額の見積もり（2026-12-11 確認、USD、税別）

DB 容量は初年度 5 GB 以下と仮定。Cloudflare Workers Paid（最低 $5/月、[Workers 料金](https://developers.cloudflare.com/workers/platform/pricing/)）はどの案でも共通なので別に置く。Hyperdrive は Free だと 1 日 10 万クエリ・接続約 20 が上限なので、公開時は Paid にする（[Hyperdrive 料金](https://developers.cloudflare.com/hyperdrive/platform/pricing/)、[Limits](https://developers.cloudflare.com/hyperdrive/platform/limits/)）。

| 案 | 内訳 | 月額 |
| --- | --- | --- |
| Supabase Pro・Micro・IPv4 | Pro 25 ＋ Micro 10 − クレジット 10 ＋ IPv4 約 4 | 約 $29 |
| 同・Small に上げた場合 | 上 ＋ 5 | 約 $34 |
| 同・PITR 7 日を付けた場合 | 上 ＋ 約 100 | 約 $129〜134 |
| Neon Launch（シンガポール） | 計算（停止あり〜1 CU 常時）＋ ストレージ・履歴 約 3 | 約 $15〜80 |
| RDS db.t4g.small 単一 AZ | 36.50 ＋ 2.76 ＋ 3.65 | 約 $43（PITR 込み） |
| RDS db.t4g.small マルチ AZ | 73.73 ＋ ストレージ ＋ IPv4 | 約 $80〜85（PITR 込み） |
| Prisma Postgres Pro | 49（1,000 万操作まで） | $49（PITR 込み） |

PITR まで含めた最安は RDS 単一 AZ、手間の少なさでは Supabase。PITR をいつ付けるかで差が変わる。

## 個人情報の保存場所について

個人情報保護委員会の Q&A では、クラウド事業者が個人データを取り扱わないこと（契約やアクセス制御で確保されていること）が前提なら、クラウドへの保存は第三者提供に当たらない。ただし外国の事業者のクラウドを使う場合は、サーバーが日本にあっても安全管理措置の一つとして外的環境の把握が必要で、**事業者の所在国とサーバーの所在国**を本人が知り得る状態に置く（[個人情報保護法 Q&A](https://www.ppc.go.jp/personalinfo/faq/APPI_QA/) Q7-53、Q10-25、Q12-3、Q12-4）。

| 案 | 事業者の所在国 | 保存先 | プライバシーポリシーへの記載 |
| --- | --- | --- | --- |
| Supabase 東京 | 米国 | 日本（AWS 東京） | 米国・日本 |
| Neon | 米国 | シンガポール | 米国・シンガポール。シンガポールの制度の把握も必要 |
| RDS 東京 | 米国 | 日本 | 米国・日本 |

Cloudflare（米国）もリクエストと DB 接続の経路になるので、同じ欄に書く。各社のデータ処理契約（DPA）の中身は今回確認していない。契約時に確認する。

## 認証ライブラリ

### 現状

別のエージェントが `arctic` で Google OAuth を、自前の `Session` 表（トークンのハッシュを保存）でセッションを実装中。v0.5 の `Session`・`User.googleSub` の設計（[DB 設計 v0.5](db-design.md)）に合っている。

### 確認したこと

| 候補 | Workers での動作 | 保守状況（2026-12-11） | この案件での評価 |
| --- | --- | --- | --- |
| `arctic` | Web 標準 API だけで動く | **2026-07-29 に非推奨**。npm の最新 3.7.0 に deprecated 表示。作者は今後保守しないと明言し、置き換え用のサンプルコードをリポジトリに置いた（[告知](https://pilcrowonpaper.com/blog/18)、[サイト](https://arctic.pilcrowonpaper.com/)） | 今は動くが、セキュリティ修正は期待できない |
| `oauth4webapi` | Cloudflare Workers を対応環境に明記。依存パッケージなし（[GitHub](https://github.com/panva/oauth4webapi)） | v3 系が保守対象。npm 3.8.9（2026-11-20 更新）。OpenID Connect の RP 認定あり | **置き換え先として推奨**。PKCE・トークン交換・ID トークン検証を自前で書かずに済む |
| Better Auth | Hono と Web 標準で連携。Workers では `pg` のような常駐プールをモジュールの外側に持てないので HTTP 経由のドライバーを使うよう案内している。Workers ではクライアント IP の設定（`cf-connecting-ip`）が必要（[Cloudflare 手順](https://better-auth.com/docs/guides/cloudflare)） | 活発。npm 1.7.30（2026-12-07 更新） | 機能は多いが、独自の表（user・session・account など）を持ち v0.5 と重なる。Hyperdrive ＋ `pg` で使う場合は要求ごとに生成する工夫が要る。今から乗り換える利点は小さい |
| Auth.js | Web 標準で動く | 2025-09-22 に Better Auth に合流。既存利用者向けにセキュリティ修正と緊急対応は続けるが、新規は Better Auth を強く推奨（[告知](https://www.better-auth.com/blog/authjs-joins-better-auth)） | 新規採用しない |
| Lucia | — | 2025 年 3 月に非推奨。セッション管理はライブラリを使わず、1 ファイルの実装例を参考に自前で書くよう案内（[Lucia](https://lucia-auth.com/)） | 自前の Session 表という今の方針はこの案内と同じ |

### 提案

- 「Google OAuth（認可コード＋PKCE、state 検証）＋自前の Session 表」という設計はそのまま採用する。Workers との相性、v0.5 との一致、依存の少なさで最も合う。
- OAuth のやり取りは `arctic` から `oauth4webapi` に置き換える。置き換えるのは Google との通信部分（認可 URL の作成、コード交換、ID トークンの検証）だけで、Session 表・Cookie・ログアウトは変わらない。
- 実装中の作業を止めないなら、段階 0 は `arctic` 3.7.0 を固定して進め、段階 1（DB と安全性の土台）で置き換える。公開時に非推奨パッケージを残さない。

## リスク

| リスク | 影響 | 対策 |
| --- | --- | --- |
| Supabase の直接接続（IPv6）に Hyperdrive が届かない、または不安定 | 段階 0 が止まる | IPv4 アドオンを付けて試す。だめなら Supabase のセッションプーラー（IPv4、5432）経由を試し、それでも不安定なら RDS に切り替える。切り替えはこの段階なら DB を作り直すだけ |
| PITR なしで運用する場合、最大約 1 日分のデータが戻らない | 障害・誤操作時に申込と決済の記録が失われる | 決済は Stripe 側に残り Webhook で再照合できるが、申込回答は戻らない。公開時から PITR を付けるか、少なくとも 1 日 1 回の論理バックアップを別の場所（R2 など）に暗号化して置く |
| Supabase の Data API を無効にし忘れる | anon キーで表が読まれる恐れ | DB 作成直後に無効化し、新しい表の自動公開もオフにする。公開前チェックに入れる |
| 復元で独自ロールのパスワードが戻らない（Supabase） | 復元後にアプリがつながらない | 復元手順に「アプリ用・マイグレーション用ロールのパスワード再設定と Hyperdrive の更新」を入れる |
| Prisma の Cloudflare 向け公式手順が Prisma 8 前提に移りつつある | Prisma 7 の手順が探しにくくなる | Prisma 7 の Workers 手順（`prisma-client` ジェネレーター、`runtime = "cloudflare"`、`@prisma/adapter-pg`）は残っている（[Prisma 7 × Workers](https://prisma.io/docs/guides/v7/deployment/cloudflare-workers)）。バージョンを固定し、8 への移行は公開後に判断する |
| `arctic` を残したまま公開する | 脆弱性が出ても修正されない | 段階 1 で置き換える |

## 次の作業

DB の作成と課金は、決める人の承認後に行う。

1. **DB を作る**：Supabase で Pro の組織を用意し、プロジェクトを東京（`ap-northeast-1`、個別リージョン）で作る。検証用と本番用を別プロジェクトにする。作成直後に Data API を無効にし、新しい表の自動公開もオフにする。
2. **ロールを分ける**：マイグレーション用ロール（表の作成・変更ができる、スキーマの所有者）と、アプリ用ロール（表の読み書きだけ、DDL 不可）を作る。マイグレーション用ロールが作った表に、アプリ用ロールの読み書き権限が自動で付くよう既定の権限を設定する。`postgres` ロールはどちらにも使わない。
3. **Hyperdrive を作る**：アプリ用ロールで、直接接続の文字列（IPv4 が必要なら IPv4 アドオンを付けた後）から Hyperdrive の設定を作る。作成時に `--caching-disabled` を付け、`--origin-connection-limit` を Supabase の接続上限（Micro で 60）より低くする。`--sslmode verify-full` が使えるかも確認する（[Query caching](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/)）。検証用・本番用で 2 つ作る。
4. **`wrangler.jsonc` に設定する**：`hyperdrive` バインディングに返された ID を書き、ローカル開発用の接続文字列（`localConnectionString`）はローカルの PostgreSQL を指す。本番の接続情報はリポジトリに置かない。
5. **マイグレーションを適用する**：`prisma migrate deploy` をマイグレーション用ロールの接続文字列で、配置の前に実行する（CI または手元から）。アプリの起動時には実行しない。Hyperdrive 経由では実行しない。
6. **段階 0 の検証**：Workers 上で、ログイン → DB 読み書き → `SELECT … FOR UPDATE` を含むトランザクション → 部分一意インデックス違反の扱いまで通す。最後の 1 席への同時申込も実 DB で試す。
7. **バックアップと復元**：日次バックアップが取れていることを確認し、PITR を付けるかを決める。検証用プロジェクトで、復元（または別プロジェクトへの複製）→ ロールのパスワード再設定 → Hyperdrive 更新 → アプリの動作確認、までを一度通して手順書にする。自前の論理バックアップを置く場合は、保存先・暗号化・保持期間・取り出せる人を決める。
8. **認証**：段階 1 で `arctic` を `oauth4webapi` に置き換える。
9. **プライバシーポリシー**：事業者の所在国（米国）と保存先（日本）、Cloudflare の経路を記載する。

## 決める人に確認したいこと

1. DB 提供元を Supabase（東京）にしてよいか。AWS を使える体制があり、PITR を安く付けたいなら RDS（東京）にするか。
2. PITR を公開時から付けるか（Supabase で月約 $100）。付けない場合、最大約 1 日分の巻き戻りを許容し、自前の論理バックアップで補うか。
3. Supabase の組織・Cloudflare アカウントの管理者と支払い方法。検証用と本番用の 2 プロジェクトを同じ Pro 組織に置くと、Pro 25 ＋ 2 つ目の Micro 10 ＋ IPv4 約 4×2 で月約 $43（PITR なし）。
4. `arctic` の置き換え時期（段階 1 で置き換える案でよいか）。

公式資料確認日：2026年12月11日。
