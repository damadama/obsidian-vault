---
created: 2026-12-15
source: claude
tags: [ai-memory, log]
---
# ThinkPadとWindowsをClaudeにつなぐ手順の用意
- タスク「ThinkPadとWindows PCをClaudeから操作できるようにする」（本人があとで自分で設定する予定）
- 確認: Remote Control でつながっている機械は0台
- 手順を 10_projects/dev-environment/ThinkPadとWindowsをClaudeにつなぐ手順.md に作成
- ThinkPad: 公式インストーラー → claude でログイン → tmux内で ~/kodama-thinkpad から `claude remote-control --name "ThinkPad"`
- Windows: Claude Duet アプリを入れ、設定の Computer use をオン（項目がなければWindowsはまだ非対応）
- 実際の設定は本人の作業待ち
