# Windows の VS Code から WSL2 の Claude Code を使う

Windows にインストールした VS Code から、WSL2 Ubuntu に構築した Claude Code（Amazon Bedrock・us-west-2・Opus 設定済み）を使えるか調べ、使える方法の手順をまとめました。

- 最終確認日: 2026-12-13
- 対象の構成:

  ```
  Windows
  ├─ VS Code（Windows にインストール済み）
  └─ WSL2 Ubuntu
      └─ Claude Code（claude コマンド。Bedrock の設定済み）
  ```

- **VS Code を WSL2 にインストールする必要はありません。** VS Code は Windows に入っているものをそのまま使います。
- 前提: [claude-code-bedrock-setup-wsl2.md](claude-code-bedrock-setup-wsl2.md) の手順で、WSL2 の Claude Code が Bedrock で動くこと
- 手順は公式ドキュメントで確認できた内容だけで書いています。出典は末尾にまとめています。

---

## 目次

1. [結論](#1-結論)
2. [「WSL」拡張とは](#2-wsl拡張とは)
3. [方法 1（推奨）: WSL 拡張で接続し、ターミナルで WSL2 の claude を使う](#3-方法-1推奨wsl-拡張で接続しターミナルで-wsl2-の-claude-を使う)
4. [方法 2: WSL 拡張を使わず、ターミナルだけ WSL にする](#4-方法-2wsl-拡張を使わずターミナルだけ-wsl-にする)
5. [公式に方法が見つからなかったこと](#5-公式に方法が見つからなかったこと)
6. [うまくいかないとき](#6-うまくいかないとき)
7. [確認できなかった点](#7-確認できなかった点)
8. [出典](#8-出典)

---

## 1. 結論

**使えます。** Windows の VS Code に Microsoft 製の「**WSL**」拡張を入れて WSL2 に接続し、VS Code のターミナルで WSL2 の `claude` を起動します。

| やりたいこと | 可否 | 内容 |
|---|---|---|
| Windows の VS Code から WSL2 の `claude` を使い、差分表示などで VS Code と連携させる | **○** | **方法 1**。WSL 拡張で WSL2 に接続し、統合ターミナルで `claude` を起動します。 |
| WSL 拡張を使わず、VS Code のターミナルだけ WSL にして `claude` を使う | **△** | **方法 2**。`claude` の実行はできます。ただし VS Code との連携（差分表示など）が動くかは、公式ドキュメントに記載がありません。 |
| Windows で動く Claude Code 拡張のチャットパネルから、WSL2 の Claude Code を動かす | **×** | 公式ドキュメントに方法の記載がありません（[5 章](#5-公式に方法が見つからなかったこと)）。 |

---

## 2. 「WSL」拡張とは

- Windows の VS Code に入れる、Microsoft 製の VS Code 拡張です（ID: `ms-vscode-remote.remote-wsl`）。
- **VS Code 本体と画面は Windows のまま**です。WSL2 に接続すると、VS Code が WSL2 の中に小さなサーバーを自動で入れ、ターミナルや拡張機能をそのサーバー経由で WSL2 側で動かします。
- このため、VS Code の統合ターミナルが **WSL2 の Ubuntu のシェル**になり、WSL2 に入れた `claude` をそのまま使えます。
- Anthropic の Claude Code Desktop も、WSL2 のセッションで「Open in editor」を選ぶと、**Remote - WSL（この拡張）で WSL2 に接続した VS Code** を開きます。Windows の VS Code から WSL2 の Claude Code の作業を開くときの標準的な方法と言えます。

---

## 3. 方法 1（推奨）: WSL 拡張で接続し、ターミナルで WSL2 の claude を使う

### 3-1. 必要なもの

| もの | 条件 |
|---|---|
| VS Code（Windows） | インストール済みのもの。Claude Code 拡張も入れる場合は **1.94.0 以降**（**ヘルプ → バージョン情報** で確認できます） |
| WSL2 の Claude Code | Bedrock の設定済み（WSL2 の Ubuntu で `claude` を起動し、`/status` で Amazon Bedrock と表示されること） |

### 3-2. Windows の VS Code に「WSL」拡張を入れる

1. Windows の VS Code を起動します。
2. 左の **拡張機能** ビューを開きます（`Ctrl+Shift+X`）。
3. 「**WSL**」で検索し、提供元が **Microsoft**、ID が `ms-vscode-remote.remote-wsl` の拡張を **インストール** します。

### 3-3. VS Code から WSL2 に接続する

1. `F1`（コマンドパレット）を押します。
2. **WSL: Connect to WSL** を選びます。既定以外のディストリビューションに接続する場合は **WSL: Connect to WSL using Distro** を選び、`Ubuntu` を選びます。
3. 初回は、VS Code が WSL2 にサーバーを入れるため少し時間がかかります（初回のみ）。
4. ウィンドウの**左下に WSL のインジケーター**が表示されたら接続完了です。

> 別の開き方: WSL2 の Ubuntu ターミナルでフォルダーに移動して `code .` を実行しても、**Windows の VS Code** が WSL2 に接続した状態で開きます。

### 3-4. WSL2 のプロジェクトフォルダーを開く

1. 接続したウィンドウで **ファイル → フォルダーを開く** を選びます。
2. WSL2 の Linux 側のフォルダー（例: `/home/<ユーザー名>/your-project`）を選びます。

> 公式ドキュメントでは、プロジェクトを `/mnt/c/...`（Windows のドライブ）ではなく `/home/...`（Linux 側）に置くよう勧めています。WSL で Windows 側のファイルを扱うと読み込みが遅く、Claude Code の検索結果が少なくなることがあるためです。

### 3-5. Claude Code 拡張を入れる（VS Code と連携させる場合）

公式ドキュメントでは、統合ターミナルの `claude` が VS Code と自動でつながる条件を「Claude Code 拡張がインストールされていること」としています。差分表示などの連携を使う場合は入れておきます。

1. WSL2 に接続したウィンドウで、拡張機能ビュー（`Ctrl+Shift+X`）を開きます。
2. 「**Claude Code**」で検索し、提供元が Anthropic の拡張（ID: `anthropic.claude-code`）を **インストール** します。
3. 拡張機能ビューでは、「ローカル - インストール済み」と WSL 側のグループに分かれて表示されます。Windows 側（ローカル）にすでに入っていて、グレー表示（無効）になっている場合は、表示されている **インストール** ボタンで WSL 側にも入れます。

> 連携を使わず、ターミナルで `claude` を動かすだけならこの手順は不要です。

### 3-6. 統合ターミナルで WSL2 の claude を起動する

1. `` Ctrl+` `` で統合ターミナルを開きます。WSL2 に接続したウィンドウなので、**WSL2 の Ubuntu のシェル**が開きます。
2. WSL2 に入れた `claude` が使われることを確認します。

   ```bash
   which claude
   ```

   WSL2 にインストールした場所（ネイティブインストールなら `~/.local/bin/claude`）が表示されれば OK です。Claude Code 拡張は `claude` コマンドを PATH に追加しないので、ここで見つかるのは WSL2 に入れた Claude Code です。

3. 起動します。

   ```bash
   claude
   ```

   Claude Code 拡張を入れていれば、**自動で VS Code と接続**されます。

4. `/status` を実行し、プロバイダーが **Amazon Bedrock**、リージョンが **us-west-2**、モデルが Opus になっていることを確認します。WSL2 の `~/.claude/settings.json` の設定がそのまま使われます。

### 3-7. VS Code との連携でできること

Claude Code 拡張と接続していると、次のことができます。

- Claude が変更するときの差分が、VS Code のエディターで開く
- エディターで選択中のテキストと、開いているファイルのパスが、プロンプトと一緒に送られる
- VS Code の「問題」パネルのエラー・警告を Claude が読める

> 自動で接続されないときは、`claude` の中で `/ide` と入力して VS Code を選びます。

### 3-8. 補足: チャットパネルについて

WSL2 に接続したウィンドウでは Claude Code 拡張のチャットパネル（エディター右上のオレンジの星形アイコン）も使えます。ただし次の点に注意してください。

- チャットパネルで動くのは**拡張に同梱された Claude Code** で、WSL2 に入れた `claude` コマンドとは別のものです。
- 設定（`~/.claude/settings.json`）は CLI と共有されるので、Bedrock の設定は読み込まれます。Bedrock で使う場合は、VS Code の設定で `claudeCode.disableLoginPrompt` にチェックを入れて、claude.ai のログイン画面を無効にします。

**WSL2 に構築した Claude Code そのものを使いたい場合は、3-6 の統合ターミナルを使ってください。**

---

## 4. 方法 2: WSL 拡張を使わず、ターミナルだけ WSL にする

WSL 拡張を入れず、Windows のフォルダーを開いた普段の VS Code ウィンドウのまま、ターミナルだけを WSL2 にする方法です。

### 手順

1. Windows の VS Code で `Ctrl+Shift+P` を押し、**Terminal: Select Default Profile** を選びます。
2. 一覧から WSL のプロファイル（例: **Ubuntu (WSL)**）を選びます。VS Code は WSL のプロファイルを自動で検出して一覧に出します。
3. `` Ctrl+` `` でターミナルを開くと、WSL2 の Ubuntu のシェルが開きます。
4. `claude` を実行します。

### 注意

- **VS Code との連携（差分表示、選択範囲の送信、`/ide`）が動くかは、公式ドキュメントに記載がありません。** この連携は VS Code 拡張が起動するローカルのサーバーを使います。Windows の VS Code と WSL2 の `claude` の間で使う場合については、VS Code 向けのドキュメントに説明がありません。なお JetBrains IDE 向けのドキュメントには、「WSL2 の Claude Code と Windows の IDE の接続が、WSL2 のネットワーク（NAT）や Windows ファイアウォールで妨げられることがある」と書かれています。
- Windows のフォルダーは WSL2 から `/mnt/c/...` として見えます。公式ドキュメントによると、`/mnt/c/...` のプロジェクトでは Claude Code の検索が遅くなったり、結果が少なくなったりすることがあります。

**ターミナルで `claude` を動かすだけなら使えますが、連携も使いたい場合は方法 1 にしてください。**

---

## 5. 公式に方法が見つからなかったこと

**WSL 拡張で接続していない Windows の VS Code で、Claude Code 拡張のチャットパネルから WSL2 の Claude Code を動かす方法**は、公式ドキュメントに記載がありませんでした。

- Claude Code 拡張のチャットパネルは、拡張に同梱された Claude Code で動きます。
- Windows では、Claude Code の設定フォルダー `~/.claude` は `%USERPROFILE%\.claude` を指します。WSL2 の `~/.claude/settings.json`（Bedrock の設定）とは別の場所です。
- 拡張には `claudeCode.claudeProcessWrapper`（Claude のプロセスを起動する実行ファイルを指定する設定）がありますが、ドキュメント上の用途は「拡張に自分のプラットフォーム用のバイナリが含まれていない場合に、別にインストールした `claude` を指定する」ことです。WSL2 の `claude` を起動する使い方は書かれていません。

---

## 6. うまくいかないとき

| 症状 | 対処 |
|---|---|
| 統合ターミナルで `claude` が見つからない | ウィンドウ左下に WSL のインジケーターがあり、WSL2 に接続しているか確認します。Claude Code 拡張は `claude` コマンドを PATH に追加しないため、WSL2 に Claude Code をインストールしてある必要があります。 |
| `/ide` で `No available IDEs detected` | Claude Code 拡張がインストールされているか、`claude` を実行したフォルダーが VS Code で開かれているかを確認します。 |
| `/status` が Bedrock になっていない | WSL2 の `~/.claude/settings.json` の `env` に Bedrock の設定があるか確認します（前のドキュメントの Step 6）。 |
| Bedrock の認証エラー | 統合ターミナルで `aws sts get-caller-identity --profile claude-bedrock` を実行し、AWS の認証情報が有効か確認します。 |
| 検索が遅い・ファイルが見つからない | プロジェクトを `/mnt/c/...` から `/home/...` に移します。 |

---

## 7. 確認できなかった点

- **VS Code の公式ページを直接読めていない:** VS Code の公式ページ（code.visualstudio.com）は調査環境のネットワーク制限で直接読めませんでした。WSL 拡張の接続方法、拡張機能の表示、ターミナルのプロファイルについては、検索結果に出た公式ページの内容で確認しています。
- **方法 1 の組み合わせそのものは明記されていない:** Claude Code のドキュメントは、次の 3 点をそれぞれ説明しています。
  - 統合ターミナルで `claude` を起動すると自動で接続されること
  - WSL に接続した VS Code ウィンドウでの使い方
  - Claude Code Desktop が Remote - WSL で VS Code を開くこと

  ただし「WSL に接続したウィンドウの統合ターミナルで `claude` を起動すると連携する」という組み合わせそのものを書いた箇所はありませんでした。
- **実機での動作:** この手順は実際の Windows + WSL2 環境では試していません。

---

## 8. 出典

Claude Code（Anthropic）

- VS Code 拡張: https://code.claude.com/docs/en/vs-code
- VS Code 拡張の設定（「Run the Claude Code CLI with VS Code」を含む）: https://code.claude.com/docs/en/vs-code-settings
- VS Code 拡張のトラブルシューティング: https://code.claude.com/docs/en/vs-code-troubleshooting
- インストール（Windows / WSL）: https://code.claude.com/docs/en/setup
- インストールのトラブルシューティング: https://code.claude.com/docs/en/troubleshoot-install
- トラブルシューティング（WSL の検索性能）: https://code.claude.com/docs/en/troubleshooting
- Claude Code Desktop in WSL（Remote - WSL で VS Code を開く）: https://code.claude.com/docs/en/desktop-wsl
- JetBrains（WSL2 のネットワークに関する記述）: https://code.claude.com/docs/en/jetbrains
- 設定（Windows の `~/.claude` の場所）: https://code.claude.com/docs/en/settings

VS Code（Microsoft）

- Developing in WSL: https://code.visualstudio.com/docs/remote/wsl
- Remote development in WSL（チュートリアル）: https://code.visualstudio.com/docs/remote/wsl-tutorial
- Terminal Profiles: https://code.visualstudio.com/docs/terminal/profiles
- Supporting Remote Development: https://code.visualstudio.com/api/advanced-topics/remote-extensions
