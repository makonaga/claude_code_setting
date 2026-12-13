# WSL2 上の Claude Code（Bedrock 設定済み）を VS Code から使う

Windows の VS Code から、WSL2 Ubuntu に設定した Claude Code（Amazon Bedrock・us-west-2・Opus）を使う手順です。

- 最終確認日: 2026-12-13
- 前提: [claude-code-bedrock-setup-wsl2.md](claude-code-bedrock-setup-wsl2.md) の手順で、WSL2 の `~/.claude/settings.json` に Bedrock の設定が済んでいること
- 各手順は公式ドキュメントで確認できた内容だけで書いています。出典は各節と末尾の「出典」にまとめています。

---

## 目次

1. [結論: 使えるか](#1-結論-使えるか)
2. [2 つの使い方](#2-2-つの使い方)
3. [準備](#3-準備)
4. [方法 A: VS Code 拡張のチャットパネルで使う](#4-方法-a-vs-code-拡張のチャットパネルで使う)
5. [方法 B: VS Code のターミナルで CLI を使う](#5-方法-b-vs-code-のターミナルで-cli-を使う)
6. [Bedrock で使えない機能・制限](#6-bedrock-で使えない機能制限)
7. [うまくいかないとき](#7-うまくいかないとき)
8. [公式ドキュメントで確認できなかった点](#8-公式ドキュメントで確認できなかった点)
9. [出典](#9-出典)

---

## 1. 結論: 使えるか

**使えます。** 根拠は次のとおりです。

| 確認したこと | 公式ドキュメントの記述 |
|---|---|
| VS Code 拡張は Bedrock に対応している | VS Code 拡張のページに「Use third-party providers」の節があり、Amazon Bedrock に接続する手順が載っています。 |
| 拡張は WSL2 の `~/.claude/settings.json` の設定を使える | 同じ節に「プロバイダーの環境変数を `~/.claude/settings.json` の `env` ブロックに書けば、**拡張と CLI の両方**が読み込む」とあります。また、拡張の設定ページにも「権限ルール・フック・環境変数は拡張と CLI で共有される設定」とあります。 |
| WSL に接続した VS Code ウィンドウでの利用が前提になっている | 拡張のドキュメントに「Windows の VS Code ウィンドウが WSL に接続されている場合も `Alt+Y` が使える」「WSL のウィンドウでは VS Code のリモート設定に書く」「WSL に接続している場合は、証明書ファイルと設定を**その環境（WSL 側）に置く**」といった記述があります。 |
| VS Code のターミナルで動かした CLI と VS Code を連携できる | 「拡張を入れた状態で VS Code の統合ターミナルから `claude` を実行すると、自動で接続される」とあります。 |

---

## 2. 2 つの使い方

| | 方法 A: 拡張のチャットパネル | 方法 B: 統合ターミナルで CLI |
|---|---|---|
| 画面 | エディターの横のチャット画面 | VS Code 下部のターミナル |
| 動く Claude Code | **拡張に同梱された Claude Code**（WSL に入れた `claude` コマンドとは別のもの） | **WSL に入れた `claude` コマンド** |
| 設定ファイル | WSL の `~/.claude/settings.json`（CLI と共有） | WSL の `~/.claude/settings.json` |
| 変更の確認 | エディターで差分を開いて承認 | エディターで差分を開いて承認（拡張と接続時） |
| 特徴 | マウス操作中心。@メンション、セッション履歴などが使いやすい | CLI のすべてのコマンドと `!`（シェル実行）が使える |

どちらも同じ `~/.claude/settings.json` を読むので、Bedrock（us-west-2・Opus）の設定はそのまま使えます。方法 B を使う場合も、拡張（方法 A の手順 4-1〜4-2）は入れておきます。

---

## 3. 準備

### 3-1. 必要なもの

| もの | 条件 |
|---|---|
| VS Code（Windows 側） | **1.94.0 以降** |
| VS Code の WSL 拡張 | VS Code を WSL に接続するための Microsoft 製拡張（ID: `ms-vscode-remote.remote-wsl`） |
| Bedrock の設定 | WSL2 の `~/.claude/settings.json` に設定済み（前のドキュメントの Step 6） |

VS Code のバージョンは、VS Code のメニュー **ヘルプ → バージョン情報** で確認できます。

### 3-2. AWS の認証情報が WSL で有効か確認する

WSL2 の Ubuntu ターミナルで実行します。

```bash
aws sts get-caller-identity --profile claude-bedrock
```

アカウント情報が表示されれば OK です。

### 3-3. プロジェクトは Linux 側のフォルダーに置く

作業するプロジェクトは `/mnt/c/...`（Windows のドライブ）ではなく、`/home/...`（Linux 側）に置いてください。公式ドキュメントによると、WSL で Windows 側のファイルを扱うと読み込みが遅く、Claude Code の検索で見つかる件数が減ることがあります。

---

## 4. 方法 A: VS Code 拡張のチャットパネルで使う

### 4-1. VS Code を WSL に接続して開く

1. WSL2 の Ubuntu ターミナルで、プロジェクトのフォルダーに移動します。

   ```bash
   cd ~/your-project
   ```

2. VS Code で開きます。

   ```bash
   code .
   ```

3. Windows の VS Code が、**WSL に接続した状態**でフォルダーを開きます。初回だけ、VS Code が WSL 側に必要なもの（小さなサーバー）をインストールするため少し時間がかかります。

> VS Code は WSL の中にサーバーを入れ、拡張機能をそのサーバー上（WSL 側）で動かします。

### 4-2. Claude Code 拡張を WSL 側にインストールする

1. WSL に接続したウィンドウで、左の **拡張機能** ビューを開きます（`Ctrl+Shift+X`）。
2. 「**Claude Code**」を検索し、提供元が Anthropic の拡張（ID: `anthropic.claude-code`）を選んで **インストール** を押します。
3. 拡張機能ビューでは、拡張が「ローカル - インストール済み」と「WSL」側のグループに分かれて表示されます。Claude Code が **WSL 側のグループに表示されている**ことを確認します。
   - すでに Windows 側（ローカル）に Claude Code 拡張を入れていると、WSL ウィンドウではグレー表示（無効）になっていることがあります。その場合は表示されている **インストール**（WSL へのインストール）ボタンを押して、WSL 側にも入れます。

### 4-3. ログイン画面を出さない設定にする

Bedrock のようなサードパーティーのプロバイダーを使うときは、claude.ai のログイン画面を無効にします。

1. VS Code の設定を開きます（`Ctrl+,`）。
2. 検索欄に `claudeCode.disableLoginPrompt` と入力します。
3. **Disable Login Prompt** のチェックボックスにチェックを入れます。

> WSL に接続したウィンドウでは、設定画面に「ユーザー」と「リモート [WSL: Ubuntu]」のタブがあります。公式ドキュメントでは、別の設定（`initialPermissionMode`）について「WSL のウィンドウではリモート設定に書く」と案内しています。チェックを入れてもログイン画面が出る場合は、「リモート [WSL: Ubuntu]」タブ側でもチェックを入れてください。

### 4-4. Bedrock の設定を確認する

拡張は WSL の `~/.claude/settings.json` の `env` ブロックを読み込みます。前のドキュメントで設定済みなら、追加の作業は不要です。念のため内容を確認します（WSL のターミナルで実行）。

```bash
cat ~/.claude/settings.json
```

`CLAUDE_CODE_USE_BEDROCK`、`AWS_PROFILE`、`AWS_REGION`（`us-west-2`）、`ANTHROPIC_DEFAULT_OPUS_MODEL` が入っていれば OK です。

> **注意:** Bedrock の環境変数を `~/.bashrc` の `export` だけで設定している場合、拡張から見えないことがあります（公式のトラブルシューティングに「ターミナルでは動くのに拡張で動かない場合、IDE がシェルの環境変数を引き継いでいない可能性がある」とあります）。拡張と CLI の両方で使えるよう、`~/.claude/settings.json` の `env` に書いてください。

### 4-5. チャットパネルを開く

拡張をインストールした後や設定を変えた後は、ウィンドウを開き直すと確実です（コマンドパレットの **Developer: Reload Window**、またはウィンドウを閉じて `code .` で開き直す）。

開き方は次のどれでも構いません。

- 何かファイルを開き、エディター右上の **Claude のアイコン（オレンジの星形）** をクリック
- 画面下部のステータスバーの **Claude Code** をクリック
- コマンドパレット（`Ctrl+Shift+P`）で **Claude Code: Open in New Tab**
- キーボード: `Alt+Y`（入力欄にフォーカス）、`Shift+Alt+Y`（新しいタブで開く）。WSL に接続したウィンドウでも同じキーが使えます。

### 4-6. 動作を確認する

1. 入力欄の下に表示されているモデル名が Opus になっていることを確認します。違う場合は、モデル名をクリックするか `/model` と入力して Opus を選びます。
2. 「こんにちは」などと送り、返事が返ってくれば Bedrock 経由で動いています。

### 4-7. 基本的な使い方

| 操作 | 方法 |
|---|---|
| 送信 / 改行 | `Enter` で送信、`Shift+Enter` で改行 |
| ファイルを指定する | 入力欄で `@` とファイル名の一部を入力して候補から選ぶ（例: `@auth` → `auth.js`）。`Alt+K` でも挿入できます。エクスプローラーでファイルを右クリック → **Claude Code: Add to Chat** でも追加できます |
| 選択範囲を渡す | 何もしなくても、開いているファイルと選択中のテキストが Claude に伝わります |
| ファイルを添付 | 入力欄の `+` |
| コマンド一覧 | 入力欄で `/` |
| 権限モードの切り替え | 入力欄の下のモード名（例: **Auto**）をクリック。**Auto**（別のモデルが操作を確認）、**Manual**（編集やコマンドの前に毎回確認）、**Plan**（計画を示して承認を待つ）、**Accept edits**（ワークスペース内の編集は確認なし） |
| 変更の確認 | Manual モードでは、編集の前にエディターに差分が開きます。差分は開いたまま保存せずに、チャットパネルの **Yes** / **No** で答えます |
| 過去の会話 | チャットパネル上部の **Session history** ボタン |
| 会話を巻き戻す | 送ったメッセージにマウスを乗せ、曲がった矢印のボタン → **Rewind code to here** |
| 閉じたセッションを開き直す | `Ctrl+Shift+T` |

---

## 5. 方法 B: VS Code のターミナルで CLI を使う

WSL に入れた `claude` コマンドを VS Code の統合ターミナルで使い、差分表示などを VS Code と連携させる方法です。

1. 4-1 の手順で、VS Code を WSL に接続して開きます。
2. 4-2 の手順で、Claude Code 拡張を WSL 側に入れておきます（CLI と VS Code の連携に拡張が必要です）。
3. `` Ctrl+` `` で統合ターミナルを開きます（WSL に接続したウィンドウなので、WSL の Ubuntu のシェルが開きます）。
4. `claude` を実行します。**自動で VS Code と接続されます。**

   ```bash
   claude
   ```

5. `/status` で、プロバイダーが Amazon Bedrock、リージョンが `us-west-2` になっていることを確認します。

接続すると、次のことができるようになります。

- Claude の変更の差分が VS Code のエディターで開く
- エディターで選択中のテキストと、開いているファイルのパスがプロンプトと一緒に送られる
- VS Code の「問題」パネルのエラー・警告を Claude が読める

> VS Code の外のターミナル（Windows Terminal など）で `claude` を動かす場合は、VS Code で開いているフォルダーで `claude` を実行し、`/ide` と入力して VS Code を選びます。

---

## 6. Bedrock で使えない機能・制限

| 制限 | 内容 |
|---|---|
| claude.ai アカウントが必要な機能 | プランの使用量バー、音声入力、クラウドセッションの再開は、サードパーティーのプロバイダーでは使えません。 |
| ターミナルとタブの参照（拡張） | チャットパネルから Claude がターミナルのコマンドや開いているタブを参照する機能は、Amazon Bedrock では使えません。 |
| WebSearch | Bedrock では WebSearch ツールが使えません（拡張・CLI 共通）。 |
| CLI 専用の機能（拡張） | 一部のコマンドと `!` のシェル実行は CLI だけで使えます。必要なときは方法 B を使います。 |
| 拡張に同梱された Claude Code | 方法 A では、拡張に同梱された Claude Code が動きます（WSL に入れた `claude` とはバージョンが別）。新しいモデルを使うには、拡張も最新に更新してください。 |

---

## 7. うまくいかないとき

| 症状 | 対処 |
|---|---|
| チャットパネルで claude.ai のログイン画面が出る | 4-3 の `claudeCode.disableLoginPrompt` を確認します（「リモート [WSL: Ubuntu]」タブ側も）。 |
| ターミナルでは動くのに拡張で認証エラー（`Could not load credentials from any providers` など） | Bedrock の環境変数を `~/.bashrc` ではなく `~/.claude/settings.json` の `env` に書きます。WSL のターミナルで `aws sts get-caller-identity --profile claude-bedrock` が通るかも確認します。 |
| `/ide` で `No available IDEs detected` | 拡張がインストールされているか、`claude` を実行したフォルダーが VS Code で開かれているかを確認します。 |
| Claude の検索でファイルが見つからない・遅い | プロジェクトを `/mnt/c/...` から `/home/...` に移します（3-3）。 |

前のドキュメントの[トラブルシューティング](claude-code-bedrock-setup-wsl2.md#トラブルシューティング)（WSL2 の時計のずれなど）も参考にしてください。

---

## 8. 公式ドキュメントで確認できなかった点

- **拡張が WSL 側で動くことの明記:** Anthropic のドキュメントは WSL に接続したウィンドウでの使い方（キー操作、リモート設定、証明書を WSL 側に置くこと）に触れていますが、「拡張は WSL 側にインストールされて動く」とはっきり書いた箇所はありませんでした。
- **VS Code の WSL ドキュメントと Marketplace のページ:** 調査環境のネットワーク制限で直接読めず、VS Code の WSL 接続の仕組み（`code .`、拡張の表示）は検索結果で確認しました。
- **`claudeCode.disableLoginPrompt` を書く場所:** ユーザー設定とリモート設定のどちらに書くべきかは、ドキュメントに明記がありませんでした。
- **実機での動作:** この手順は実際の Windows + WSL2 環境では試していません。

---

## 9. 出典

- Claude Code VS Code 拡張: https://code.claude.com/docs/en/vs-code
- VS Code 拡張の使い方: https://code.claude.com/docs/en/vs-code-guide
- VS Code 拡張の設定とショートカット: https://code.claude.com/docs/en/vs-code-settings
- VS Code 拡張のトラブルシューティング: https://code.claude.com/docs/en/vs-code-troubleshooting
- インストールのトラブルシューティング: https://code.claude.com/docs/en/troubleshoot-install
- Claude Code のトラブルシューティング（WSL の検索性能）: https://code.claude.com/docs/en/troubleshooting
- Claude Code on Amazon Bedrock: https://code.claude.com/docs/en/amazon-bedrock
- VS Code: Developing in WSL: https://code.visualstudio.com/docs/remote/wsl
- VS Code: Remote development in WSL（チュートリアル）: https://code.visualstudio.com/docs/remote/wsl-tutorial
