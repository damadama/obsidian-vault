---
name: ai-knowledge-base
description: Obsidian保管庫とAI記憶の仕組みそのもの（リポジトリ・同期・方針）
type: area
updated: 2026-12-08
aliases: [Obsidian, 保管庫, vault, AI記憶, ai-memory]
source: claude
tags: [ai-memory]
---
- 保管庫: GitHub非公開リポジトリ damadama/obsidian-vault。ClaudeやGeminiなど複数AIの共通ナレッジ基盤 (2026-12-05)
- 同期: mizukipc（PC: ドキュメント\obsidian-vault）のObsidian Gitプラグインで自動commit/pull/push。Androidも同プラグイン
- 共通ルールはリポジトリ直下の AGENTS.md（CLAUDE.md・GEMINI.md はそこを参照）
- AI記憶は `40_ai-memory/` に置く。形式: Markdown＋YAMLフロントマター、1ファイル1テーマ、INDEX.mdで索引 (2026-12-08)
- 方針: 人間向けノート（10_projects等）とAI向け記憶を分ける。理由はトークン節約（大量のログを毎回読ませない）
- 検討したが見送った案: Supabaseに記憶を置く（他AIもMCP/RESTで読めるが、まずObsidianで始めることにした）(2026-12-08)
- 書き込み経路は2つ: ①PCのデスクトップアプリ経由で保管庫フォルダに直接書く（Obsidian Gitが自動push）②PCが止まっているときはClaudeがGitHubのリポジトリを直接clone→pull→commit→push（コミット名は `[Claude] …`）(2026-12-08)
- 会話で決まったことは毎回 40_ai-memory に保存する運用にした (2026-12-08)
