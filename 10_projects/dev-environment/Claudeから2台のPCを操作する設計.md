---
created: 2026-12-14
source: claude
tags: [dev-environment, 設計]
status: 段階1・2・3・5完了（残り: 段階4・6）
---
# Claudeから Windows PC と Ubuntu PC を操作する設計

関連: [[ThinkPad停止時の切り替え手順]] / [[物販システム構成]] / [[出品アシスト手順]]

## 1. 目的
- Claudeが2台のPCで「コードを書く → 反映する → 動作確認する → 記録する」まで進め、本人の手作業を「判断と承認」だけに減らす
- 本番で動いているジョブ（soldcheck・mercari_watch・listing_assist）を止めずに改修できるようにする

## 2. 現状（2026-12-14 時点の事実）
- このチャット（Claudeデスクトップアプリ経由）からつながっているのは **Windows PC（mizukipc）だけ**。接続フォルダはまだ0件
- ThinkPad T470s（Ubuntu、ホスト名 mizuki-ThinkPad-T470s、ユーザー mizuki）は、このチャットからは直接見えない
- ThinkPadの固定IP: 192.168.11.23（ルーター BUFFALO WSR-3000AX4P のDHCP固定割り当て）。RDP（gnome-remote-desktop）は設定済み
- ThinkPadではcronで soldcheck・mercari_watch・listing_assist が常時稼働。コードは damadama/kodama-thinkpad に毎日バックアップ
- mizukipc は ThinkPad の代行機（%USERPROFILE%\kodama\、タスクスケジューラ \kodama\ に停止状態で登録）
- Claudeのクラウド作業環境からはメルカリ・ラクマ・Yahoo!フリマ・Supabaseに接続できない → 実データでの確認は2台のPCでしかできない
- 本人の当初案: ThinkPadは Claude Code の remote-control、Windowsは Computer use で操作

## 3. 全体構成

```
            ┌──────────── GitHub（damadama）────────────┐
            │ コードの正本: kodama-thinkpad / kodama-zaiko │
            │ 記録の正本:   obsidian-vault               │
            └───────▲─────────────▲──────────────▲──────┘
                    │push/PR      │pull          │pull
   ┌────────────────┴──┐   ┌──────┴────────┐   ┌─┴───────────────────┐
   │ Claudeクラウド環境 │   │ Windows        │   │ Ubuntu ThinkPad      │
   │ ・コードを書く     │   │ mizukipc       │   │ T470s                │
   │ ・テスト・PR作成   │   │ ・GUI/ブラウザ │──▶│ ・常時稼働ジョブ     │
   │ ・設計Doc・記録    │   │ ・Officeなど   │SSH│ ・Linuxでの実行確認  │
   │ ※外部サイト不可   │   │ ・ThinkPad代行 │   │                      │
   └────────────────────┘   └───────────────┘   └──────────────────────┘
```

### 役割分担
| 場所 | 役割 | Claudeの操作手段 |
|---|---|---|
| クラウド作業環境 | コード作成・単体テスト・PR作成・設計Doc・保管庫への記録 | 直接（このチャット） |
| Windows mizukipc | 本人の主作業機。ログインが必要なサイト、Office、Obsidian、ThinkPadへの中継、代行機 | ①接続フォルダ内のシェル（device_bash）②内蔵ブラウザ ③Computer use（デスクトップアプリ） |
| Ubuntu ThinkPad | 常時稼働ジョブの本番機。Linuxでの実行確認 | ④mizukipc経由のSSH ⑤ThinkPad上のClaude Code（remote-control） |

## 4. ThinkPadへの入り方（2通りを併用する案）

### 経路A: mizukipc経由のSSH（短い作業向け・推奨のメイン）
- このチャットから mizukipc のシェルで `ssh thinkpad "コマンド"` を実行する
- 1つのチャットで「クラウド → Windows → ThinkPad」を通しで操作できる
- 用途: git pull・反映スクリプト実行・ログ確認・crontab確認・`--check` 試運転
- 必要な準備
  - ThinkPad: `openssh-server` を有効化、**鍵認証のみ**（パスワードログイン無効）
  - mizukipc: Claude用のSSH鍵を作り、`~/.ssh/config` に `Host thinkpad`（HostName 192.168.11.23 または Tailscale の 100.x アドレス）
  - 外出先から使うなら両方に Tailscale（ルーターのポート開放はしない）
- 要検証: デスクトップアプリのシェルから `ssh.exe` が鍵を使って接続できるか（`~/.ssh` はClaudeのファイル操作からは読めない保護領域だが、ssh自体は使える見込み（推測））

### 経路B: ThinkPad上の Claude Code（remote-control）（長い作業向け）
- ThinkPadで本人が `claude remote-control` を起動し、claude.ai やスマホからそのセッションを操作する
- ThinkPadの中で直接ファイル編集・実行ができるので、時間のかかる調査・改修に向く
- 注意: これはこのチャットとは別のセッションになる。決まったことは保管庫に書いて引き継ぐ
- 注意: このチャット（クラウド側）からThinkPadのフォルダを借りる方式は、プラグイン限定の接続になり汎用シェルにはならない

## 5. フォルダとリポジトリの決まりごと（案）
- 作業ルートを両機でそろえる: Windows `%USERPROFILE%\kodama\`、Ubuntu `~/kodama/`
- このチャットに接続するのは `kodama` フォルダだけ。JPKI・Documents全体・ホーム全体は接続しない
- 各ツールはリポジトリのclone（`~/kodama/kodama-thinkpad` など）から動かし、`~/soldcheck` などへの手コピーをやめる（段階的に移行）
- 秘密情報（APIキー・トークン）は各機の `.env` / `config.json` にだけ置き、gitに入れない

## 6. 標準の作業の流れ
1. Claude（クラウド）がブランチで改修 → テスト → PR作成
2. 本人がPRを確認して承認（または「マージしてよい」と指示）
3. Claude が経路Aで ThinkPad に反映: `ssh thinkpad "~/kodama/bin/deploy.sh <ツール名>"`
   - deploy.sh の中身: git pull → 依存更新 → `--check` 試運転 → 結果表示
4. Claude がログ・job_runs を確認し、問題なければ完了
5. 決まったこと・結果を obsidian-vault（40_ai-memory と logs/）に記録

### 用意するスクリプト（kodama-thinkpad の bin/ に置く案）
| スクリプト | 内容 |
|---|---|
| `deploy.sh <ツール>` | pull・依存更新・試運転。cronの書き換えはしない |
| `status.sh` | cron一覧、各ジョブの最終実行と結果、ディスク残量、稼働時間を1画面で表示 |
| `logs.sh <ツール> [行数]` | 直近ログの表示（キーらしい文字列は伏せる） |

## 7. 安全のルール
- Claudeが**確認なしで行ってよい**: 読み取り（ログ・状態確認）、PR作成、deploy.sh の `--check`
- **本人の承認が必要**: PRのマージ、本番反映、crontab・タスクスケジューラの変更、ファイル削除、sudoが要る操作、eBay・メルカリなど外部サービスへの書き込み
- ThinkPadとmizukipcで同じジョブを同時に動かさない（代行は切り替え手順どおり）
- ClaudeのSSH鍵は1本に限定し、不要になったら ThinkPad の `authorized_keys` から1行消せば止められるようにする
- ポート開放はしない。外からは Tailscale のみ

## 8. 導入の段階
| 段階 | 内容 | 担当 | 目安 |
|---|---|---|---|
| 1 | このチャットに mizukipc の `kodama` フォルダを接続し、シェルで `git` `ssh` が動くか確認 | 本人が接続→Claudeが確認 | 5分 |
| 2 | ThinkPadのSSH鍵認証を設定し、mizukipc から `ssh thinkpad hostname` が通るまで | Claudeが手順を出し、本人がThinkPadで実行 | 20分 |
| 3 | deploy.sh / status.sh を作ってPR → ThinkPadに反映 | Claude | 30分 |
| 4 | ツールの実行元をリポジトリのcloneに移行（1ツールずつ） | Claude、本人承認 | ツールごと |
| 5 | Tailscale導入（外出先から使う場合） | 本人 | 15分 |
| 6 | ThinkPadに Claude Code を入れ、remote-control で長い作業を試す | 本人 | 20分 |

## 9. 決めること（未決定）
1. ThinkPadへの主な入り方: 経路A（SSH）をメインにし、経路Bは長い作業だけにするか
2. ClaudeのSSHログイン先: 今の `mizuki` ユーザー（sudoはパスワード必須のまま）か、専用ユーザーを作るか
3. Windowsで接続する作業フォルダ: 既存の `%USERPROFILE%\kodama\` でよいか
4. 外出先からも操作したいか（Tailscaleを入れるか）

### 決定事項（2026-12-14）
- 1: 経路A（mizukipc経由のSSH）をメイン、経路B（remote-control）は長い作業だけ → 決定
- 3: Windowsの接続フォルダは `%USERPROFILE%\kodama\` → 決定
- 4: 外出先からも操作する → Tailscaleを両機に導入（段階5を実施対象に）
- 2: 本人はClaudeにsudoも実行させたい → 専用ユーザー＋sudoの範囲を検討中（下記）

### sudoの扱い（検討中の案）
- 専用ユーザーを作るだけでは安全にならない。パスワードなしの全sudoはどのユーザーでもroot権限と同じ
- SSHでは私がパスワードを入力できない（受け取るべきでもない）ため、Claudeに実行させるsudoは NOPASSWD 設定が必要
- 推奨案: 専用ユーザー `claude` を作り
  - `sudo -u mizuki` はパスワードなしで許可（ジョブ・crontab・ツールのファイルは mizuki のもの）
  - rootでの実行は /etc/sudoers.d/claude に書いたコマンドだけパスワードなしで許可（例: apt、systemctl、journalctl）
  - それ以外のroot操作はClaudeがコマンドを示し、本人が実行するか許可リストに追加する
  - SSHはTailscale経由だけ受け付け、authorized_keys の `from=` で mizukipc に限定
- 別案: 専用ユーザーにパスワードなしの全sudo。便利だが、鍵が漏れるとThinkPad全体を乗っ取られる

### 更新（2026-12-14 05:49）
- 2: SSHのログインユーザーは `mizuki`、sudoはパスワード必須のまま → 決定（専用ユーザー＋許可リスト案は不採用）。sudoが要る操作はClaudeがコマンドを示し、本人が実行する
- Windowsの接続フォルダ `C:\Users\windu\kodama` をこのチャットに接続済み

### 検証結果（2026-12-14）: 経路Aはこのままでは使えない
- このチャットの「Windowsのシェル」は、Windows上の隔離されたLinux VM（実際のWindowsのシェルではない）
- VMのネットワークはアカウントの許可リスト経由のみ。ThinkPad（192.168.11.23:22）への接続は「host is not on the allow list」で拒否、直接接続は Network is unreachable
- 開通させる方法の候補
  1. Claudeのネットワーク設定を「すべてのドメインを許可」にする（ツールの説明上、その場合はSSH・LAN接続が可能になる）。鍵はVMから見える kodama フォルダ内に置く必要がある
  2. Computer use でWindowsのターミナルを画面操作して ssh する（遅いが設定変更不要）
  3. mizukipc か ThinkPad で Claude Code を動かし remote-control で操作（このチャットとは別セッション）

### 開通方法の決定と導入手順（2026-12-14 05:51）
- 本人が方法1（Claudeのネットワーク設定を「すべてのドメインを許可」）を選択
- Claude用SSH鍵を作成: `C:\Users\windu\kodama\claude-ssh\id_thinkpad`（ed25519、コメント claude@mizukipc）。秘密鍵はこのフォルダの外に出さない・gitに入れない
- 本人作業
  1. Claudeの設定 → Capabilities → Code execution and file creation → Allow network egress をオン、Domain allowlist を All domains（出典: https://support.claude.com/en/articles/12111783）
  2. ThinkPadで openssh-server 有効化、公開鍵を mizuki の authorized_keys に登録、`/etc/ssh/sshd_config.d/10-claude.conf` でパスワードSSHとrootログインを無効化、Tailscale導入
  3. mizukipc に Tailscale を入れて同じアカウントでログイン
- その後Claudeが、このチャットから LAN（192.168.11.23）と Tailscale のIPの両方でSSH接続を確認する
- 後で行う: Tailscale のIPが分かったら authorized_keys に `from=` 制限を追加

### 進め方の変更（2026-12-14 05:56）
- 「All domains」のリスク（プロンプトインジェクション、kodamaフォルダの鍵・設定ファイルやThinkPad・家のLANへの到達）を確認したうえで、本人が次の順番に決定
  1. 先にThinkPadとmizukipcにTailscaleを導入
  2. ネットワーク設定は「Package managers only」＋許可ドメインにThinkPadのTailscaleホスト名だけを追加して試す
  3. 通らなければ「All domains」に切り替える

### SSH開通（2026-12-14 06:08）
- 設定 → 機能 → ファイルの作成と編集 → 許可ウェブサイト（標準のダウンロードサイトのみ）に `mizuki-thinkpad-t470s.taildb2a06.ts.net` だけを追加 → このチャットからSSHが通った。**All domains は不要**
- Tailscale: ThinkPad 100.127.229.87、mizukipc 100.78.34.59（同じアカウント）
- 接続スクリプト: `kodama/claude-ssh/tp`（Claudeは `bash ~/mnt/kodama/claude-ssh/tp 'コマンド'` で実行）。known_hosts も同じフォルダ
- authorized_keys のClaude鍵に `from="100.78.34.59"` を追加（mizukipcのTailscale経由だけ受け付け）。バックアップ ~/.ssh/authorized_keys.bak-claude
- 要修正: `/etc/ssh/sshd_config.d/10-claude.conf` に `\n` が文字のまま入り1行になっており、パスワードでのSSHログインがまだ有効（確認時に publickey,password と表示）。本人がsudoで書き直す
- 2026-12-14 06:09: 10-claude.conf を本人が書き直し、パスワードSSHが拒否される（publickey のみ）ことを確認 → 段階1・2・5完了

### 段階3: status.sh / deploy.sh（2026-12-14）
- PR: https://github.com/damadama/kodama-thinkpad/pull/3 （本人の承認待ち。置き場所は設計案の bin/ ではなく既存の ops/）
- `ops/status.sh`: 読み取りだけ。cron・各ツールの最終ログ（キーは伏せる）・実行中か・本番とリポの違い・バックアップ結果・ディスク・自動スリープ
- `ops/deploy.sh <ツール>`: 確認だけ／`--yes` で反映（cronと同じロック・本番を ~/.kodama-deploy-backups に10回分保存・文法チェックとテスト・listing_assist は --check・失敗で自動復元）／`--rollback`
  - 本番に GitHub へ入っていない手直しがあると上書きせず止まる（過去にコミットされた中身なら古いだけとみなして上書き可）
  - crontab・config.json・ログは触らない。削除・sudo はしない
- ThinkPadの実データで status.sh と3ツールの確認モードを試した（本番は変更なし）
- 気づいた点: soldcheck・mercari_watch の本番に config.example.json（soldcheck は requirements.txt も）が無い。listing_assist は config.example.json と README.md がリポの方が新しい。本番crontabの mercari_watch に flock が無い。自動スリープは 'nothing' に設定済み
- マージ後のClaudeの使い方: `bash ~/mnt/kodama/claude-ssh/tp 'bash ~/kodama-thinkpad/ops/status.sh'` など
- 2026-12-15 04:15: 本人の指示で PR #3 をマージ（d84f87e）。ThinkPad の ~/kodama-thinkpad に pull し、`ops/status.sh` が動くことを確認 → 段階3完了
- 2026-12-15 04:55: 本人了承で `deploy.sh soldcheck --yes`・`deploy.sh mercari_watch --yes` を初めて本番実行（説明用ファイルの追加のみ、soldcheckはテスト6件OK）。status.sh の「違いあり」表示が消えた
