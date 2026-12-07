---
name: overseas-resale
description: 海外物販（兒玉商事・eBay・仕入れリサーチ・Supabase移行・ThinkPad代行）
type: area
updated: 2026-12-08
aliases: [海外物販, 物販, eBay, 兒玉商事, 個人事業主]
links: ["[[海外物販-概要]]", "[[仕入れリサーチのルール]]", "[[物販システム構成]]", "[[ThinkPad停止時の切り替え手順]]"]
source: claude
tags: [ai-memory]
---
## 事業の基本
- 個人事業主。開業届提出済（職業: 物販業）。屋号 兒玉商事（コダマショウジ / Kodama Shoji）
- 消費税課税事業者選択届出書をe-Taxで提出済（還付目的）
- 販路: eBay（ビジネスアカウント、ショップ名 Prime Trade Outlet）。受取: Payoneer
- 次の手続き: 古物商許可の申請
- 事業用口座は西日本シティ銀行・福岡銀行で開設したい（会計ソフト連携希望）
- 検討中: Facebookビジネスページを作りeBayと連携
- 物販用Gmail: kodamashoji.jp@gmail.com（以前は damadama.claud.con@gmail.com と誤記録）
- 2026-12時点でeBayのリスティングが停止中。解除後に本番確認、それまでSandboxで試す

## 仕入れリサーチのルール
- 対象: 販売価格100〜300ドル（範囲は変更可能にしたい）。粗利率10%程度でもリスト掲載可
- 1日6回、回ごとにジャンルを分ける。回転率の高いもの（腕時計など）を優先、文房具は残す
- 対象に含める: 高級時計の空箱（ロレックス・オメガ・カルティエ等）、グッチのクォーツ時計、取り外せないリチウム電池内蔵機器（PS Vita等）
- 除外: カメラ関連（点検が難しい）、フィギュア、発送まで6日超の仕入れ先（ハンドリングタイムが10日のため）
- 価格設定: 同一商品のライバル（US向け）の「価格＋送料」最安値より、自分の総額を低くする
- 利益計算は本人の利益計算シートの計算式を基準にする
- 流れ: eBay照会を先に広くかけ → 上限仕入れ価格から国内を探す。API結果から部品・付属品を除外
- ソールドリサーチ（Product Researchを本人が手動で貼り付け）＋アクティブリサーチ（日本セラーの出品をウォッチ数順）
- eBayアカウントヘルスのため、スクレイピングに当たる方法は避ける
- 保留: 仕入れ先の拡大、最安値ルールの緩和

## ジャンル配分（回転率分析 2026-11-30 で決定）
- 朝 6:43・8:43: 時計（最優先）、ブランド時計・ジュエリーの空箱、文房具
- 昼 11:43・14:43: レトロゲーム機本体（PS2、サターン、ファミコン・SFC、PCエンジン、GBA SP、PS Vita）
- 夜 18:43・21:43: 楽器・音響（Roland、BOSS、Pioneer DJ、S-VHSデッキ）、日本盤LP（帯付き）、釣具（電動・上位リールのみ）
- 外したジャンル: 伝統工芸・陶器、携帯オーディオ、ホビー、ルアー・リールパーツ（soldリサーチに記録した型番はジャンル外でも照会）
- 分析の要点: ゲーム機は同型番が繰り返し売れる（PS Vita 13.6%、ただし米国セラーが強い）。陶器・ブランド小物はほぼ1個ずつ

## リスト運用
- 管理シート: 「海外輸出リサーチ＆ステータス管理」（Googleドライブ、自分とClaudeのリサーチを一元化）
- SKU: 5桁連番、リスト追加時点で付与
- ステータス「出品中」の行は国内商品URLを変えない。より安い仕入れ先は新規行で追加
- 商品画像: Googleドライブ「フリマ画像」/「No{番号}_{SKU}」フォルダ（例: No231_WT-2612-00166）
- 出品中商品の仕入れ先Soldチェック: ThinkPadの ~/soldcheck で実行（Claude側の定期タスクは2026-12-05に停止）。止まり検知は8時間

## システム構成
- 設計の詳細 → [[areas/overseas-resale-system]]
- eBay Developers: Productionキーセット「ebay-Research」有効化済。APIキーはリサーチ専用Googleアカウント側に置く
- Browse APIのwatchCountをApp Checkで申請する方針（Marketplace Insights APIは承認が厳しいため見送り）
- ThinkPad T470s（Ubuntu）: メルカリ参照ツール（見つからなければラクマ・Yahoo!フリマ）を1日6回cron、ログインなしで実行。結果は上限仕入れ価格の出た型番を検索KWに自動登録
- Supabase: kodamashoji's Org / プロジェクト kaigai-yushutsu（東京）へデータ移行済。Claudeのコネクタ接続済
- 在庫確認Webアプリ: GitHub damadama/kodama-zaiko → Cloudflareに自動公開。最初の画面は在庫確認
- 画像一括DLツール: damadama/furima-img（スマホ用Webアプリ・Chrome拡張・中継サーバー。保存先はGoogleドライブ）
- ThinkPadのバックアップ: damadama/kodama-thinkpad（毎日自動）。手順書 HANDOVER.md

## ThinkPad故障時の切り替え（本人が記録を依頼）
- 代行機: mizukipc。ツールは %USERPROFILE%\kodama\、タスクスケジューラ \kodama\ に停止状態で登録（2026-12-05 試し実行OK）
- 切り替え: PowerShellで `Get-ScheduledTask -TaskPath '\kodama\' | Enable-ScheduledTask`
- ThinkPad復旧後は `Disable-ScheduledTask` で停止（同時に動かさない）
- 止まり確認: Supabase の job_runs（soldcheck・mercari_watch）。8時間成功がないと monitor.gs がメール
- Claudeのクラウドからはメルカリ等に接続できないため、ツールは本人のPCで動かす必要がある
- 詳細 → [[ThinkPad停止時の切り替え手順]]

## 今後の構想・決定事項
- 在庫確認アプリで在庫数を変えたらeBay出品に反映（在庫0・出品終了も）。eBay OAuthで連携 (2026-12)
- 出品機能: 仕入れ先と同じ商品をeBayから探し、似た出品をAIがボタン一つで作成。仕入れてから出品する方針（無在庫出品案から変更）(2026-12)
- リサーチ品はeBay APIで「出品前の状態」で保存し、本人確認後に出品
- 送料ポリシー: 価格帯50ドル刻み約50個（名前例「$0100-$0149」、送料＝価格帯上限×18%、米国のみ追加料金、$2,500以上はDDU可）。米国関税はDDPで送料に含めて徴収
- 説明文HTMLのひな形、送料・返品・支払いのルールは本人が用意済
- 将来はeBay用のAI組織（本人→ミドルマネージャー→仕入れ先監視・最安値チェック・顧客対応・リサーチ・出品）
- 1000件規模への対応はSupabase移行時に改善
