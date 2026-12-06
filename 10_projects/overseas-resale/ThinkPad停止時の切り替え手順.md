---
created: 2026-12-05
source: claude
tags: [overseas-resale, system, runbook]
---

# ThinkPad停止時の切り替え手順

## 要点

- ThinkPad（Ubuntu）が止まったら、**Windows PC（mizukipc）で PowerShell を開き、次の1行を実行するだけ**で代わりに動き始める。

```powershell
Get-ScheduledTask -TaskPath '\kodama\' | Enable-ScheduledTask
```

- ThinkPad が直ったら、`Enable` を `Disable` に変えて実行し、mizukipc 側を止める。**ThinkPad と mizukipc を同時に動かさない**（結果が二重に書き込まれる）。
- mizukipc で動かす間は、Windows にログインしたまま・スリープしない状態にしておく。

## 対象のジョブ

| ジョブ | 時刻 | 内容 |
|---|---|---|
| メルカリ参照 `mercari_watch` | 5:40 / 7:40 / 10:40 / 13:40 / 17:40 / 20:40 | 「メルカリ検索KW」のキーワードでメルカリ（なければラクマ・Yahoo!フリマ）を検索し、「メルカリ参照」タブとSupabaseに記録 |
| 仕入れ先Soldチェック `soldcheck` | 1:05 / 7:05 / 12:05 / 16:05 / 20:05 | 出品中の仕入れ先URLを確認し、「仕入れ先チェック」タブとSupabaseに記録。Sold・削除はメール通知 |

## 止まったことの気づき方

- 8時間成功の記録がないと、`monitor.gs` が物販用Gmailに通知メールを送る。
- Claude に「ThinkPad止まってない？」と聞けば、Supabase の `job_runs` で最後に成功した時刻を確認してくれる。
- まず電源とネット（Wi-Fi）を確認し、ThinkPad を再起動。それでも戻らなければ mizukipc に切り替える。

## 準備状況（2026-12-05）

- mizukipc の代行準備は完了し、試し実行もOK。
  - ツール: `%USERPROFILE%\kodama\`（`mercari_watch`、`soldcheck`、Python環境 `mw`）
  - タスクスケジューラ: `\kodama\` フォルダに**停止状態**で登録済み
  - Supabase のキーは `windows` という名前で、ThinkPad 用（`thinkpad`）とは別に作成
- コードと手順書は GitHub の非公開リポジトリ `damadama/kodama-thinkpad`。ThinkPad から毎日 3:30 に自動バックアップ。
- 詳しい手順書は `HANDOVER.md`（リポジトリと mizukipc の `ドキュメント\kodama-thinkpad\` にある）。

## ThinkPad が完全に壊れた・盗まれたとき

- 新しい Ubuntu 機なら、リポジトリを取ってきて `ops/restore_ubuntu.sh` を実行すると元どおりになる（キーは途中で聞かれる）。
- 盗難・紛失のときは、先に Supabase の `thinkpad` キーを削除し、Apps Script の合言葉（TOKEN）を変える。

## 注意

- Claude のクラウド環境からはメルカリ等に接続できないため、ツールは自分のPCで動かす必要がある。
- キーや合言葉はこのノートにもリポジトリにも書かない。

関連：[[物販システム構成]]、[[海外物販-概要]]
