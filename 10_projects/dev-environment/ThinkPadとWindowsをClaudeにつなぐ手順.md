---
created: 2026-12-15
source: claude
tags: [dev-environment, 手順]
---
# ThinkPadとWindows PCをClaudeにつなぐ手順（本人作業用）

関連: [[Claudeから2台のPCを操作する設計]]（段階6）

- 実際の操作は本人が手元の機械で行う。Claudeは手順の用意まで
- 2026-12-15 時点で、Remote Control でつながっている機械はまだ0台（Claude Duet から確認）
- SSH経路（経路A）はすでに開通済み。ここで用意するのは長い作業向けの経路B（remote-control）と、WindowsのComputer use

## A. ThinkPad（Ubuntu）: Claude Code ＋ remote-control

### 1. Claude Code を入れる（公式のネイティブインストール）
```bash
curl -fsSL https://claude.ai/install.sh | bash
```
- 終わったら新しいターミナルを開いて確認
```bash
claude --version
```
- `command not found` のときは `~/.local/bin` が PATH に入っていない（公式のトラブルシューティング参照）

### 2. ログインする
```bash
claude
```
- 初回はブラウザでログイン。Claude Duet と同じ claude.ai アカウントを選ぶ（APIキーではなく claude.ai のプランでのログインが必要）
- ログインできたら `/exit` で一度終了

### 3. tmux の中で remote-control を起動して動かしたままにする
```bash
sudo apt install tmux
tmux new -s claude
cd ~/kodama-thinkpad
claude remote-control --name "ThinkPad"
```
- 初回は `Trust <フォルダ>? [y/N]` と `Enable Remote Control? (y/n)` を聞かれるので、内容を読んで `y`
- 起動したら `Ctrl+b` を押してから `d` で tmux から抜ける（Claude は裏で動き続ける）
- 戻るときは `tmux attach -t claude`
- 作業フォルダは例として `~/kodama-thinkpad`。別のフォルダにしたいときは `cd` 先を変える

### 4. 確認と注意
- claude.ai/code か Claude アプリの Code 一覧に、緑の点付きのパソコンのアイコンで出れば接続できている
- ThinkPad がスリープすると止まる。電源を入れたままにする
- ネットが約10分以上切れると `claude remote-control` は終了する。同じフォルダで `claude remote-control` を再実行すると、約4時間以内なら前のセッションが戻る
- 止めるときは tmux に戻って `Ctrl+C`

出典: https://code.claude.com/docs/ja/setup / https://code.claude.com/docs/ja/remote-control

## B. Windows PC（mizukipc）: Claude Duet の Computer use
1. Windows のブラウザで https://claude.ai/messages/get-the-app を開き、Windows 用が出ればダウンロードしてインストール
2. Claude Duet と同じアカウントでサインイン
3. アプリの Settings（設定）を開き、Computer use の項目をオンにする
4. Windows 用のアプリが出ない、または設定に Computer use の項目がない場合は、Windows ではまだ使えないと判断する
5. （2026-12-15 確認）Windows版にも「設定 > 機能 > コンピューター操作を有効化」があり、オンにした

- Windows版で Computer use が使えるかは、Claudeの側では確認できていない（2026-12-15）
