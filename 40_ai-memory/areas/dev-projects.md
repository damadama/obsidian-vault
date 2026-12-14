---
name: dev-projects
description: 開発系プロジェクト（TochiMap・不動産投資シミュレーター・アルゴ取引・2台PCをClaudeで操作する開発環境）
type: area
updated: 2026-12-15
aliases: [TochiMap, TōchiMap, シミュレーター, アルゴ取引]
source: claude
tags: [ai-memory]
---
## TōchiMap
- 不動産向けフルスタックWebアプリ。Next.js＋Supabase/PostGIS＋Google Maps API

## 不動産投資シミュレーター
- PWAで作成済。判定基準4つ: 年間CF、返済比率、CF率、自己資金回収期間

## アルゴ取引
- 米国セクターETFと日本のTOPIX-17業種ETFのリードラグ戦略（部分空間正則化PCA）
- 自動化先: auカブコム証券API＋GitHub Actions（予定）
- 不均一分散・GARCH・IRRなどの知識あり

## 開発環境（ClaudeからWindows・Ubuntuを操作）
- 目的: ClaudeがmizukipcとThinkPadを操作して開発効率を上げたい (2026-12)
- 設計案を作成 → [[Claudeから2台のPCを操作する設計]]（10_projects/dev-environment/）(2026-12)
- 案の骨子: GitHubをコードの正本、クラウドでPR作成 → mizukipc経由のSSHでThinkPadに反映（経路A）、長い作業はThinkPadのClaude Code remote-control（経路B）(2026-12)
- 現状: このチャットから見えるのはmizukipcのみ、接続フォルダ0件。ThinkPad固定IP 192.168.11.23 (2026-12)
- 決定: 主経路はmizukipc経由のSSH、remote-controlは長い作業だけ。Windowsの接続フォルダは %USERPROFILE%\kodama\。外出先からも操作するのでTailscaleを導入 (2026-12)
- SSHのログインユーザーは mizuki、sudoはパスワード必須のまま（sudoは本人が実行）(2026-12)（一時は専用ユーザー＋sudo許可リスト案で進める予定だった）
- mizukipcの C:\Users\windu\kodama をこのチャットに接続済み (2026-12)
- 検証: このチャットのWindowsシェルは隔離VMで、許可リスト外のThinkPad（LAN・SSH）に接続不可。開通方法: まずTailscale導入後に「Package managers only」＋ThinkPadのTailscaleホスト名だけ許可で試し、通らなければ「All domains」(2026-12)（以前は最初から All domains の予定）
- Claude用SSH鍵: C:\Users\windu\kodama\claude-ssh\id_thinkpad（ThinkPadの mizuki に登録済み、from=mizukipcのTailscale IPに限定）(2026-12)
- SSH開通: 許可ウェブサイトに mizuki-thinkpad-t470s.taildb2a06.ts.net だけ追加で接続成功（All domains不要）。Claudeは kodama/claude-ssh/tp で接続 (2026-12)
- Tailscale: ThinkPad 100.127.229.87、mizukipc 100.78.34.59 (2026-12)
- ThinkPadのSSHは鍵認証のみ（パスワード・rootログイン無効を確認済み）(2026-12)
- status.sh（状態確認）と deploy.sh（確認／--yes反映／--rollback）を kodama-thinkpad の ops/ に作成。PR #3 は12/15にマージしThinkPadに取り込み済み。Claudeは tp 経由で `bash ~/kodama-thinkpad/ops/status.sh` を使う (2026-12)（以前は承認待ち）
- 段階6（ThinkPadのremote-control）とWindowsのComputer useの本人用手順を作成 → [[ThinkPadとWindowsをClaudeにつなぐ手順]]。(2026-12)
- ThinkPadのremote-control接続済み: tmuxセッション claude の中で ~/kodama-thinkpad から `claude remote-control --name "ThinkPad"`、spawnモード same-dir。コンピューター名 mizuki-ThinkPad-T470s (2026-12)（以前は未接続）
- mizukipcのClaudeデスクトップアプリで「設定 > 機能 > コンピューター操作を有効化」をオン（使い方はバックグラウンド）(2026-12)（以前は本人の設定待ち）
