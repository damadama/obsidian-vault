---
name: dev-projects
description: 開発系プロジェクト（TochiMap・不動産投資シミュレーター・アルゴ取引・2台PCをClaudeで操作する開発環境）
type: area
updated: 2026-12-14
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
- 本人はClaudeにThinkPadでsudoも実行させたい。専用ユーザーとsudoの範囲は検討中 (2026-12)（以前は4点すべて未決定）
