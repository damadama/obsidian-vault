---
name: artifacts
description: Claudeが作った成果物の一覧（ホワイトボード・ドキュメント・シート・アプリ・コードのリポジトリ）。中身はリンク先を開く
type: topic
updated: 2026-12-16
aliases: [成果物, アーティファクト, ホワイトボード, リポジトリ一覧]
source: claude
tags: [ai-memory]
---
## ルール
- Claudeが成果物を作ったら、ここに1行追加する（名前｜種類｜URLまたは場所｜用途｜作成・更新日）
- 中身はコピーしない。決まった内容の要点だけ関係する areas/ に書き、全文はリンク先を開く
- claude.ai のURLは本人のアカウントでしか開けない（他のAIは中身を読めない）。他のAIに必要な要点は areas/ に書いておく

## claude.ai の成果物
| 名前 | 種類 | URL | 用途 | 日付 |
|---|---|---|---|---|
| 収益物件リスト（毎朝自動更新） | Googleシート | https://docs.google.com/spreadsheets/d/1bdy5CVQCuUosm-29W5wv56QvYdK3uPQB7TTost5ZTKs/edit | 条件に合う一棟物件の毎朝リスト（条件・ポータル物件・メール物件・実行ログ）。要点→[[areas/property-due-diligence]] | 2026-12-14 |
| 出品アシスト Python定期実行化の設計 | ドキュメント | https://claude.ai/artifact/6yDZdq7oCbSMKvG684tjo5 | 出品アシストをThinkPadのPython定期実行に組み直す設計と段階。要点→[[areas/overseas-resale]] | 2026-12-13 |
| 物販システムの全体図 | ホワイトボード | https://claude.ai/artifact/2TjRvbNgrRoozUMjKRjkYs | アプリ・Supabase・GitHub・外部サービスのつながり。要点→[[areas/overseas-resale-system]] | 2026-12-06 |
| eBay AI組織 構築プラン | ホワイトボード | https://claude.ai/artifact/SNe6BoAT3YpkvWzndzoa4i | AI担当の役割分担と作る順番。要点→[[areas/overseas-resale-system]] | 2026-12-05 |
| 海外輸出システム 安定化・DB移行 構築案 | ドキュメント | https://claude.ai/artifact/A4eghZ7guBQDwUdawsgKGa | Supabase移行の設計（テーブル・SKU・フェーズ・監視）。要点→[[areas/overseas-resale-system]] | 2026-12-01〜04 |
| T470s Ubuntu化＆メルカリ参照ツール 常時稼働セットアップ手順 | ドキュメント | https://claude.ai/artifact/EaVEnFr5WhagEJsbhUzxST | ThinkPadのOS入れ替え・常時稼働設定・cron | 2026-11-26 |
| eBay ジャンル別 回転率分析レポート | ドキュメント | https://claude.ai/artifact/3rJob1UuPhoVuZ48GyvEmZ | 39キーワードのSell-through比較とジャンル配分の決定。要点→[[areas/overseas-resale]] | 2026-11-30 |
| eBay輸出リサーチの流れ（全体図） | デザイン | https://claude.ai/artifact/DgxFXotvL7643MPELnN5i5 | リサーチの流れの図 | 2026-11-29 |
| eBay リサーチ＆出品ツール | Webページ | https://claude.ai/artifact/LTgm5282pg3GHyixVqD2nb | リサーチ・出品補助のツール | 2026-11-17 |
| eBay輸出 仕入れ候補リスト | シート | https://claude.ai/artifact/87fiukuGkS37wZcqA2tt1h | 初期の仕入れ候補リスト（現在はGoogleスプシ→Supabaseに移行） | 2026-11-16 |
| 海外発送料金表（重量別・JPY） | シート | https://claude.ai/artifact/15Jap2mvxoFPffxHEoBpGr | 重量別の海外発送料金 | 2026-11-14 |
| Untitled | ドキュメント | https://claude.ai/artifact/7UAaAd3uXjH5kVLWgyALd6 | 中身は空（不要なら削除してよい） | 2026-12-05 |

## コード（GitHub damadama）
| リポジトリ | 公開 | 用途 |
|---|---|---|
| kodama-zaiko | 非公開 | 在庫管理Webアプリ（Vite＋React PWA＋Supabase、以前は Next.js と記載）。pushでCloudflare Workersに自動公開 https://kodama-zaiko.kodamashoji-jp.workers.dev |
| kodama-zaiko ブランチ claude/ebay-buyer-messages | 非公開 | 購入者メッセージの下書き画面（/messages）と ebay-messages 関数・表の控え。2026-12-16 に main へ反映・公開済み（以前は本人確認待ち）。要点→[[areas/overseas-resale-system]] |
| furima-img | 公開（全体図より） | 画像DLスマホアプリ・Chrome拡張・中継サーバーの控え |
| kodama-thinkpad | 非公開 | ThinkPadのツール（soldcheck・mercari_watch・listing_assist）の毎日バックアップと手順書 HANDOVER.md。ops/status.sh・deploy.sh（PR #3、2026-12-14） |
| obsidian-vault | 非公開 | この保管庫（AI共通のナレッジ） |

## Supabase上のコード
- Edge Function `ebay`: eBay連携・在庫数変更・AIで出品文作成
- Edge Function `furima-images`: 仕入れサイトの商品ページから画像を取る中継
- GitHubにあるのは控え。直したらSupabaseへの再デプロイが必要

- 銀行開拓リスト（Claude Sheets）: https://claude.ai/artifact/9HaN9psUoVwdaCKCHsRpLx — 融資相談先15機関の優先度・状況・相談日・条件・結果 (2026-12-17)
- 不動産購入計画書（たたき台・Claude Docs）: https://claude.ai/artifact/TmScGAT3Gv5SKHWWi7wmyk — 信金・信組に初回相談で渡すA4の自己紹介と購入計画 (2026-12-18)
- バランス大家流 戸建て投資のまとめ（Claude Docs）: https://claude.ai/artifact/BZdRF1szMunjVgK7ZVK5Hy — 考え方・物件選びの基準と北九州への当てはめ・融資・入居付け (2026-12-18)
- 戸建て物件チェックシート（Claude Sheets）: https://claude.ai/artifact/KvQAD4AHB3bhW2fSGNnfpT — 物件ごとに利回り（リフォーム込み）・担保余力・融資条件5項目から判定（候補/要確認/条件外/見送り）＋行動目標タブ (2026-12-18)
- やることリスト（Claude Sheets）: https://claude.ai/artifact/A9R4M5GRxpAkAYG6f9ib7d — 法人設立・融資・物件探し・物販の当面の行動と期限 (2026-12-18)
