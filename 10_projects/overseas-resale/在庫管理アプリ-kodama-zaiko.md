---
created: 2026-12-07
source: claude
tags: [overseas-resale, app, kodama-zaiko, 引き継ぎ]
---

# 在庫管理アプリ（kodama-zaiko）引き継ぎメモ

ほかのAIがこのアプリを編集するときに、最初に読むメモ。2026-12-07時点のコード（main `bd18120`）とSupabaseの状態から作成。

## 要点

- 兒玉商事（Prime Trade Outlet）の社内用の在庫確認・出品Webアプリ。スマホ（Android、ホーム画面に追加して使う）とPCの両方で使う
- 公開URL：https://kodama-zaiko.kodamashoji-jp.workers.dev
- コード：GitHub `damadama/kodama-zaiko`（非公開）。**main に push すると Cloudflare が自動でビルド・公開する**
- データ：Supabase（組織 kodamashoji's Org、プロジェクト kaigai-yushutsu、ID `msjaxnegmzkzkfwdmesx`、東京リージョン）
- 正本の仕入れリストはまだGoogleスプレッドシート側にもあり、Apps Script でSupabaseと同期している（下の「データの流れ」）

## 技術構成

| 部分 | 内容 |
|---|---|
| 画面 | React 19 + TypeScript + Vite（`src/`）。PWA（`public/manifest.webmanifest`, `public/sw.js`） |
| 公開 | Cloudflare Workers の静的配信（`wrangler.jsonc`、出力 `dist/`、SPA） |
| ログイン | Supabase のメール（リンク or 確認コード）。DBの `app_users` に登録したメールだけデータが見える（今は kodamashoji.jp@gmail.com のみ） |
| サーバー処理 | Supabase Edge Function `ebay`（控えは `supabase/functions/ebay/index.ts`） |
| 写真 | Googleドライブの「フリマ画像」フォルダ。Apps Script のウェブアプリ（控えは `apps-script/drive_photos.gs`）経由で一覧・縮小版を取る |

## 画面と機能（ファイル対応）

| 機能 | ファイル |
|---|---|
| ログイン | `src/App.tsx` |
| 在庫確認（SKU・型番・商品名で検索、仕入れ先の最新判定、詳細・編集） | `src/Inventory.tsx`, `src/FieldForm.tsx`, `src/productFields.ts` |
| QR読み取り | `src/Scanner.tsx` |
| 商品の新規追加 | `src/AddPanel.tsx` |
| まとめてステータス変更 | `src/BulkBar.tsx` |
| 初期値・設定 | `src/SettingsPanel.tsx`, `src/DriveSettings.tsx` |
| eBay連携（出品一覧の取得、在庫数変更、出品終了、商品とのひも付け） | `src/Ebay.tsx` |
| 出品作成（ライバル出品を探す→AIで文章作成→検証→出品） | `src/ListingPanel.tsx`, `src/lib/description.ts`（説明文HTML） |
| ドライブ写真の選択 | `src/DrivePicker.tsx`, `src/lib/drive.ts` |
| Androidで外部リンクを外のアプリで開く | `src/main.tsx` |

## Edge Function `ebay` の操作（`action`）

`connect_url` / `exchange`（eBay OAuth連携）、`policies`（送料などのポリシー取得）、`rival`（ライバル出品）、`draft`・`translate`（AIで出品文作成）、`upload_photo`、`verify`・`publish`（出品の検証・実行）、`sync`（自分の出品一覧の取得）、`set_qty`（在庫数変更）、`end`（出品終了）、`disconnect`。

- 呼び出し元は `app_users` に登録されたログイン利用者だけ
- 使うシークレット（値はSupabaseの Edge Functions → Secrets にだけある）：`EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET`, `EBAY_RUNAME`, `ANTHROPIC_API_KEY`, `AI_MODEL`（未設定なら claude-sonnet-5-5）
- eBayの連携トークンは `ebay_auth` テーブルに保存（画面からは見えない）

## データベース（public スキーマの主なテーブル）

| テーブル / ビュー | 用途 |
|---|---|
| `products` | 仕入れリストの本体（SKU、No、ステータス、国内商品URL、価格など） |
| `products_calc` / `inventory_search`（ビュー） | 利益計算つきの一覧。アプリの検索はこれを読む |
| `source_checks` / `source_checks_latest` | 仕入れ先のSold確認の結果（ThinkPadの soldcheck が書く） |
| `product_adds` | アプリからの新規追加。Apps Script が5分ごとにスプシ「リスト」へ行を追加し、IDとSKUを書き戻す |
| `product_edits` / `setting_edits` | アプリからの編集履歴 |
| `settings`, `customs_shipping_bands`, `shipping_rates`, `sku_counters` | 計算用の初期値・送料表・SKUの連番 |
| `ebay_listings`, `product_ebay`, `ebay_actions`, `ebay_auth`, `ebay_oauth_states`, `ebay_policies`, `listing_drafts` | eBay連携と出品の下書き |
| `app_users`, `app_config` | 利用者と、アプリの設定（ドライブのフォルダ・Apps ScriptのURLなど） |
| `job_runs` / `job_status` | 定期処理の実行記録（止まり検知に使う） |
| その他 | `ebay_quotes`, `active_queries`, `active_items`, `domestic_listings`, `domestic_keywords`, `rejections`, `sold_research`, `pr_keywords`（仕入れリサーチ用） |

- 画面からの書き込みは、テーブルへ直接ではなく **RPC 関数**（`app_update_product`, `app_add_product`, `app_cancel_add`, `app_update_setting`, `app_set_config`, `app_link_ebay`, `app_save_draft`, `app_ebay_status`, `is_app_user`）を通す
- すべてのテーブルで RLS（行単位のアクセス制御）がオン
- **テーブル定義（マイグレーション）はリポジトリに入っていない**。DBを変えるときは Supabase の画面か、Supabase に接続できるAIツールで現状を確認してから行う

## データの流れ

- 仕入れリスト（スプレッドシート）⇔ Supabase：Apps Script で同期（`job_status` の `sheet_sync` が最終成功時刻）
- 仕入れ先のSold確認・メルカリ参照：ThinkPad（Ubuntu）のプログラムが Supabase に書く。詳しくは [[物販システム構成]]、[[ThinkPad停止時の切り替え手順]]
- 写真：[[画像一括ダウンロードアプリ-furima-img]] で「フリマ画像/No123_SKU」フォルダに保存 → このアプリの出品画面でドライブから選ぶ

## 編集するときの注意

1. 手元で確認：`npm install` → `npm run dev`。ビルド確認は `npm run build`（型チェック込み）、`npm run lint`
2. main に push すると即公開される。大きな変更はブランチで作って確認してから main に入れる
3. Edge Function を変えたら、リポジトリの控えを直すだけでなく **Supabase への再デプロイが必要**
4. DBの構造を変えたら、このメモの「データベース」も更新する
5. eBayの出品を変える操作（在庫数・出品終了・出品）は本番のアカウントに直接効く。試すときは本人に確認する（2026-12時点でeBayアカウントの出品が制限中）
6. 秘密の値（eBayのキー、Supabaseのサービスキー、AnthropicのAPIキー）はコードにもこのメモにも書かない

## 運用ルール（本人の指定）

- SKUはリストに追加した瞬間に付ける。連番は5桁（例：WT-2612-00166）
- ステータス「出品中」の行は、国内商品URLを変えない。より安い仕入れ先は新しい行で追加する
- 在庫数の変更・出品終了は、押し間違い防止のため確認を1回はさむ
- 出品は仕入れてから行う。説明文はボタンを押したらその場でAIが作る
- 送料ポリシーは商品価格の50ドル刻み（「$0100-$0149」など）から価格に合うものを選ぶ

関連：[[物販システム構成]]、[[海外物販-概要]]、[[画像一括ダウンロードアプリ-furima-img]]

## 注文の定時取り込み（2026-12-16 追加）

- Edge Function `ebay-sales-cron`（`index.ts` と、ebay関数と同じ `sales.ts`）。ebay関数の `sales_sync` と同じ処理で、注文（Fulfillment API）とお金の動き（Finances API）を `ebay_orders` / `ebay_order_lines` / `ebay_transactions` に取り込む。eBayへの書き込みはしない
- Supabase の pg_cron ジョブ `ebay_sales_every_3h`（`7 */3 * * *`、UTC）が pg_net で呼ぶ。合言葉は Vault の `ebay_cron_token`、照合は DB関数 `cron_token_ok`（service_role のみ実行可）
- この関数のコードはまだリポジトリに入っていない（Supabase上にだけある）。sales.ts を直したときは両方の関数を入れ直すこと
