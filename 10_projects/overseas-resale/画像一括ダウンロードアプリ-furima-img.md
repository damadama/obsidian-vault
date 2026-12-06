---
created: 2026-12-07
source: claude
tags: [overseas-resale, app, furima-img, 引き継ぎ]
---

# 画像一括ダウンロードアプリ（furima-img）引き継ぎメモ

ほかのAIがこのアプリを編集するときに、最初に読むメモ。2026-12-07時点のコード（main `783e0d6`）から作成。

## 要点

- 国内の仕入れ先の商品ページから、商品画像をまとめて保存するツール。eBay出品用に正方形（1:1、最大1600px、JPEG）へ変換できる
- 対応サイト：メルカリ（Shops含む）、ヤフオク、Yahoo!フリマ、ラクマ、楽天市場、オフモール
- 形は3つ：**スマホ用Webアプリ（PWA）**、**PC用Chrome拡張**、**中継サーバー（Supabase Edge Function）**
- コード：GitHub `damadama/furima-img`。**このリポジトリは公開（public）になっている**

## 構成

| 部分 | ファイル | 補足 |
|---|---|---|
| スマホ用Webアプリ | `index.html`（画面・正方形変換・保存が1ファイル）、`manifest.webmanifest`、`sw.js`、`icon-*.png` | Androidではホーム画面に追加すると、各アプリの「共有」から直接URLを送れる |
| 中継サーバー | `supabase/functions/furima-images/index.ts` | Supabase（kaigai-yushutsu）の Edge Function `furima-images`。**リポジトリのファイルは控え。動いているのはSupabase側** |
| Chrome拡張（v1.5.0） | `chrome-extension/`（`core.js` の `scrapePage` にサイト別の取得処理） | `chrome://extensions` →「パッケージ化されていない拡張機能を読み込む」で入れる。ストア公開はしていない |

- Webアプリの公開先：GitHub Pages（推測。リポジトリ直下に `index.html` があるため）。要確認

## 中継サーバーの使い方

`https://msjaxnegmzkzkfwdmesx.supabase.co/functions/v1/furima-images`

- `?url=<商品ページURL>` → 商品名と画像URLの一覧（JSON）
- `?img=<画像URL>` → 画像本体（対応サイトの画像ホストだけ中継）
- 読み取り専用。対応サイト以外へのアクセスは拒否する。共有メニューの短縮URL（merc.li など）は転送先が対応サイトなら許可

## Webアプリの主な機能

- 保存先：Googleドライブ（初期値、「フリマ画像」フォルダ）または端末
- **仕入れリスト連携**：Supabaseにログインすると、商品URLから仕入れリストの No と SKU を探し、保存フォルダ名 `No123_SKU` を自動で入れる（`products` テーブルを読むだけ）
- [[在庫管理アプリ-kodama-zaiko]] から `?folder=No123_SKU` 付きで開かれた場合は、そのフォルダを最初の1件にだけ使う
- ファイル名の変数：`{date}` 保存日、`{title}` 商品名、`{id}` 商品ID、`{site}` サイト名、`{folder}` No_SKU、`{no}` 画像番号

## Chrome拡張の主な機能

- ポップアップで画像を選んで保存、または右クリック「このページの画像を一括ダウンロード」
- 初期の保存先：`ダウンロード/フリマ画像/{site}/{date}_{title}_{no}.jpg`
- 正方形変換：「正方形に変換（初期値）」「元画像＋正方形」「変換しない」。余白の色は「背景色に合わせる」か「白」

## 編集するときの注意

1. サイトのページ構造が変わると取れなくなる。直す場所は、Webアプリ側なら `supabase/functions/furima-images/index.ts` のサイト別の関数、Chrome拡張なら `chrome-extension/core.js` の `scrapePage`
2. 中継サーバーを変えたら **Supabaseへの再デプロイが必要**（リポジトリを直すだけでは反映されない）
3. Chrome拡張を変えたら `manifest.json` の `version` を上げ、本人に「再読み込み（↻）」を頼む
4. 余白は色付きにしない（eBayは写真に後から付けた枠を禁止しているため）
5. リポジトリが公開なので、秘密の値は絶対にコミットしない。今入っているSupabaseの公開用キー（publishable）とGoogleのOAuthクライアントIDは、公開前提の値
6. Claudeのクラウド環境からはメルカリなどに接続できないため、実サイトでの確認は本人のPC・スマホで行う

## 運用ルール（本人の指定）

- 商品画像はGoogleドライブの「フリマ画像」フォルダ内で、商品ごとに `No（仕入れリストのNo）_SKU` フォルダ（例：`No231_WT-2612-00166`）の直下に置く
- 使う端末はPCとスマホ（Android）の両方

関連：[[在庫管理アプリ-kodama-zaiko]]、[[物販システム構成]]
