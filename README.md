# NEXT MOVE JAPAN 学生イベント基盤

主催者フォロー × 学生特化のイベント告知・参加登録プラットフォーム。

## ドキュメント

GitHub Pages で公開しています:

**https://liofval.github.io/nmj/**

| ドキュメント | 内容 |
| --- | --- |
| [Hono・HonoX・Cloudflare 実装計画](docs/implementation-plan.md) | 構成案、実装順序、完成条件、着手前の確認事項 |
| [プロトタイプ → アプリの進め方](docs/app-build-plan.md) | 別リポジトリの構成、プロトタイプの移し方、画面と URL・段階の対応、DB v0.5 との食い違い、工程 |
| [要件定義・Stripe・環境・DB の打ち合わせメモ](docs/backend-planning.md) | 小野田担当分の現状、確認事項、決定事項と継続メモ |
| [DB 設計 v0.5](docs/db-design.md) | 1イベント1枠・Connect Standard に合わせたスキーマの変更点、公開範囲、申込と決済の流れ、未決事項 |
| [DB 提供元と認証ライブラリの比較（DEV-9）](docs/db-provider-decision.md) | Supabase・Neon・RDS・Prisma Postgres の東京リージョン、Hyperdrive 対応、復元、月額の比較と提案。Google ログインのライブラリ（arctic の非推奨と置き換え先） |
| [トンマナ提案 01](https://liofval.github.io/nmj/design-direction/01/) | 最新HOMEワイヤーを維持した写真・VOICE・色面によるデザイン案。方向性資料と前版も参照可能 |
| [プロトタイプ](https://liofval.github.io/nmj/prototype.html) | 画面遷移つきデザインプロトタイプ (PC) |
| [ワイヤーフレーム v0.4](https://liofval.github.io/nmj/wireframes.html) | クリック遷移ワイヤーフレーム (PC / SP) |
| [Figma プレビュー](https://liofval.github.io/nmj/figma-preview/) | Figma 出力 PNG プレビュー 全 8 画面 |
| [ER 図 v0.2](https://liofval.github.io/nmj/er-diagram.html) | データモデルの ER 図 |
| [Prisma スキーマ](https://liofval.github.io/nmj/schema.prisma) | DB スキーマ定義 |

## リポジトリ構成

```
docs/        公開ドキュメント (GitHub Pages ソース)
creative/    ロゴ・名刺・ステッカーなどのクリエイティブ素材
```
