---
name: overseas-resale-system
description: 海外物販のシステム設計（全体構成・Supabaseのテーブル・SKU規則・移行フェーズ・監視・AI組織の作る順番）
type: area
updated: 2026-12-08
aliases: [物販システム, DB移行, Supabase移行, AI組織, kaigai-yushutsu]
links: ["[[物販システム構成]]", "[[areas/overseas-resale]]", "[[topics/artifacts]]"]
source: claude
tags: [ai-memory]
---
## 全体構成（ホワイトボード「物販システムの全体図」2026-12-06）
- 中心: Supabase（DB 27表）。使う画面→在庫管理アプリ（kodama-zaiko、スマホ/PC）、画像DLアプリ（furima-img）、Chrome拡張（PC、サーバー不使用）
- Edge Function `ebay`（eBay操作・在庫数変更・AI出品文）、`furima-images`（画像取得の中継）
- Googleスプシ（仕入れリスト）とDBはApps Scriptで同期。ThinkPadはSold確認・メルカリ参照の結果をDBへ（予備機 mizukipc）

## DB移行の設計（ドキュメント「安定化・DB移行 構築案」）
- 方針: 正本はSupabase1か所。スプシは移行期間だけ同期し、最終的に専用Webアプリへ集約
- 主なテーブル: products（中心、id例 P-000093）、sources、ebay_quotes、active_items、domestic_listings、source_checks、rejections、keywords、job_runs、settings/shipping_rates。すべて product_id で紐付け（行番号に依存しない）
- ステータス: 候補→仕入れ検討→仕入れ済み→出品中→売約→発送済み、見送り
- 利益計算はDBのビューで持つ（利益計算シートの式を移植）。ログ系は消さずに溜め、スプシには直近30日
- フェーズ: 0 スプシ足場固め（完了）→ 1 Supabase準備・データ移行（完了 12/4、商品190件ほか約1.5万件、粗利全件一致）→ 2 書き込み先をDBへ（ThinkPad分は反映済、Apps Scriptは1時間ごと同期）→ 3 スプシ表示専用 → 4 専用Webアプリ（在庫確認→商品一覧→詳細編集→リサーチ候補→稼働状況・設定）
- 未完了だった項目: 既存スクリプトの書き込みを withLock_ で包む（既存コードの共有待ち）(2026-12-04時点)
- 監視: 全ジョブが job_runs に記録、monitor.gs が止まりをメール。バックアップは毎日CSVでGoogleドライブへ（無料プランは自動バックアップなし）
- キー管理: 書き込み用キーはApps Scriptのスクリプトプロパティ・ThinkPadの環境変数のみ。アプリは読み取り用キー
- プラン: 当面Free。売上が立って自動バックアップが欲しくなったらPro（$25/月）

## SKU規則
- 形式「ジャンルコード-追加年月-5桁連番」（例 WT-2612-00001）。月ごとに00001から。リスト追加時にDBが自動採番、手入力しない、変更・再利用しない
- コード: WT腕時計 / WB時計の空箱 / FS釣具 / RM鉄道模型 / ST文房具・万年筆 / GMゲーム機・ソフト / AUオーディオ・音楽 / TL工具 / OTその他
- eBayの Custom label (SKU) にも同じ値。現物にSKU＋QRラベルを貼る案

## eBay AI組織（ホワイトボード「構築プラン」2026-12-05）
- 構成: 本人 → ミドルマネージャー（司令塔＋日次レポート）→ 担当（仕入れ先監視・最安値チェック・顧客メッセージ・リサーチ2種・出品）＋今後: 受注発送・経理・在庫管理
- 原則: AI同士は会話させずSupabaseを共通の掲示板にする。ルールで決まる仕事はプログラム、判断が要る仕事だけAI
- 承認制から始める: 出品・価格変更・顧客返信
- 作る順番: ①最安値チェック → ②出品（Inventory API×SKU）→ ③マネージャー（承認画面） → ④顧客メッセージ
