---
name: INDEX
description: AI記憶の索引。AIは作業の最初にこのファイルだけを読み、必要なファイルを選んで開く
type: index
updated: 2026-12-19
source: claude
tags: [ai-memory]
---
# AI記憶 索引

## 読み方（AI向け）
1. このINDEXを読む → 2. 関係するファイルを1〜3個だけ開く → 3. 足りなければ logs/ を grep で検索（全部は読まない）
- 人間向けの詳しいノートは `10_projects/` にある。リンク先は必要なときだけ開く

## 書き方（AI向け）
- 1ファイル1テーマ。本文は箇条書きの事実のみ（説明文・挨拶は書かない）
- 事実が変わったら行を書き換え、旧値は「（以前は〜）」で残す。行の削除は人間の指示があるときだけ
- 新しい事実の末尾に日付 `(2026-12)` を付ける
- 更新したら frontmatter の `updated` とこのINDEXの該当行を更新する
- 会話の要約は `logs/YYYY-MM-DD-テーマ.md` に追加（追記のみ・上書きしない）
- 成果物（ホワイトボード・ドキュメント・コード等）を作ったら topics/artifacts.md に1行追加し、決まった内容の要点を関係する areas/ に書く
- 推測は書かない。秘密情報（パスワード・APIキー・口座番号・マイナンバー等）は書かない

## ファイル一覧
| パス | 内容 | 更新 |
|---|---|---|
| profile.md | Mizukiの基本情報（居住地・仕事・活動の全体像） | 2026-12-08 |
| preferences.md | AIへの応答スタイルの希望 | 2026-12-08 |
| areas/overseas-resale.md | 海外物販（兒玉商事・eBay・仕入れリサーチ・Supabase移行・ThinkPad代行・出品アシスト手順・eBay制限の状況・購入者メッセージ定型文・粗利目標） | 2026-12-19 |
| areas/overseas-resale-system.md | 物販システム設計（全体構成・DBテーブル・SKU規則・移行フェーズ・AI組織・在庫管理アプリの機能・売上ダッシュボード・受注の自動取り込み・購入者メッセージの下書きと承認送信・AI組織の進捗ボード） | 2026-12-17 |
| areas/real-estate-portfolio.md | 不動産投資の方針・3段階ロードマップ・金融機関・洲崎町アパート・不動産のAI組織・家賃1億円の目標と資金計画・銀行開拓リスト | 2026-12-17 |
| areas/property-due-diligence.md | 個別物件の検討（北九州・福岡・下関、アレス上田中・グレース緑ヶ丘など）・毎朝の物件リスト自動化 | 2026-12-19 |
| areas/residential-location.md | 自宅選び（小倉北区・学区重視） | 2026-12-08 |
| areas/ai-knowledge-base.md | Obsidian保管庫とAI記憶の仕組みそのもの | 2026-12-08 |
| areas/dev-projects.md | 開発系プロジェクト（TochiMap・投資シミュレーター・アルゴ取引・2台PC操作の開発環境） | 2026-12-15 |
| people/family.md | 家族構成 | 2026-12-08 |
| topics/dev-accounts.md | GitHub・Google・Supabaseのアカウント使い分け | 2026-12-08 |
| topics/artifacts.md | Claudeが作った成果物とリポジトリの一覧（URL付き） | 2026-12-17 |
| topics/investing.md | 株式投資・副収入の関心 | 2026-12-08 |
| topics/misc.md | その他（資格勉強など） | 2026-12-08 |
| logs/ | 会話ごとの要約（grepで検索して使う） | 2026-12-19 |
