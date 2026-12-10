# Changelog

このプロジェクトの主な変更を記録します（[Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) 準拠）。

## [2026-12-11]

### Added
- DB 提供元と認証ライブラリの比較 `docs/db-provider-decision.md`（DEV-9）。東京リージョン・Hyperdrive の公式手順・行ロック・復元・月額・個人情報の保存先で Supabase・Neon・RDS・Prisma Postgres を比べ、Supabase（東京）を提案。Google ログインは自前の Session 表を維持し、非推奨になった `arctic` を `oauth4webapi` に置き換える案（nmj-tickets #21 で置き換え済み）。

## [2026-12-10]

### Added
- チケットサイトのプロトタイプをアプリにする進め方 `docs/app-build-plan.md`。アプリは別リポジトリに置き、画面ごとの URL と作る段階、DB v0.5 との食い違い、12/18 までの接続検証からの工程、着手前に決めることをまとめた。

## [2026-12-08]

### Changed
- チケットサイトのプロトタイプ（`docs/ticket/`）をカラフル版の配色（オレンジ・ライム・青・ピンク）に変更。主要ボタンをオレンジに、My Tickets の書体を Barlow Condensed に。
- スマホ表示をメニューボタン（三本線）・低めの名札・「今週末」と「読みもの」の横スクロールに変更。名札のデモ `docs/badge.html` は幅767px以下で埋め込まれたとき小さく表示する。
- 検索の「日付」に「カレンダーで選ぶ…」を追加（トップ・イベント一覧のカード／リスト）。選んだ日は「2026/11/8（日）」の形で表示し、その日のイベントに絞り込む。

### Removed
- イベント詳細ページの「申込時に聞かれること」の欄。回答を見る人・保持期間・利用目的は申込画面で引き続き表示する。

## [2026-12-03]

### Changed
- メディアの制作スケジュールを12/3時点の進捗と実装計画に合わせて引き直し、`docs/schedule-ticket.html` に分離。資料タブとトップページから新しい工程表へ案内する。

## [2026-11-19 2]

### Removed
- トップページの別案 `docs/ticket/top-tarzan.html` を公開から外した。チケットサイトのトップは `docs/ticket/index.html`（名札のファーストビューのデザイン）が正。

## [2026-11-19]

### Added
- チケットサイト（NEXT MOVE TICKETS）の HTML 一式を `docs/ticket/` に追加。Figma「NMJ Ticket｜PC」の全画面と、デモデータで動くプロトタイプの全ページ（イベント一覧・詳細・申込・マイチケット・主催者向け・チェックインなど）。
- トップページの別案 `docs/ticket/top-tarzan.html`。2つ目のセクションから下をオレンジ1色の Web マガジン風レイアウトにし、ファーストビューは名札のデモに見出し「すべての人に、次の一歩を。」（仮の文言）を重ねた。
- 名札のデモ `docs/badge.html` に、背景の見出しの文言と色を URL で指定できるオプション（`?copy=`・`?copycolor=`）を追加。指定しなければ表示は今までと変わらない。

### Changed
- HP 制作スケジュール `docs/schedule.html` を新しい日程（11/19 HOME 承認・12/17 公開）に更新。
