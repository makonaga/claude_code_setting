# Claude Code を個人プランから Amazon Bedrock に切り替える手順（WSL2 Ubuntu）

Windows の WSL2 Ubuntu に入れた Claude Code の接続先を、個人契約プラン（Claude Pro / Max）から **Amazon Bedrock** に切り替える手順です。

- 最終確認日: 2026-12-12（Claude Code 公式ドキュメント `code.claude.com/docs/en/amazon-bedrock` をもとに作成）
- 対象: AWS アカウントは持っているが、Bedrock はまだ使っていない人
- このドキュメントの構成: **リージョン `us-west-2`（米国西部・オレゴン）**、メインモデルは **Opus**（Opus 5.5）

---

## 目次

1. [全体の流れ](#1-全体の流れ)
2. [切り替える前に知っておくこと](#2-切り替える前に知っておくこと)
3. [Step 0: 現在の Claude Code を確認・更新する](#step-0-現在の-claude-code-を確認更新する)
4. [Step 1: リージョンを決める](#step-1-リージョンを決める)
5. [Step 2: Bedrock で Anthropic モデルを使えるようにする](#step-2-bedrock-で-anthropic-モデルを使えるようにする)
6. [Step 3: IAM ポリシーと IAM ユーザーを作る](#step-3-iam-ポリシーと-iam-ユーザーを作る)
7. [Step 4: WSL2 に AWS CLI v2 を入れる](#step-4-wsl2-に-aws-cli-v2-を入れる)
8. [Step 5: 認証情報を設定し、Bedrock に接続できるか確かめる](#step-5-認証情報を設定しbedrock-に接続できるか確かめる)
9. [Step 6: Claude Code を Bedrock に切り替える](#step-6-claude-code-を-bedrock-に切り替える)
10. [Step 7: 動作を確認する](#step-7-動作を確認する)
11. [Step 8: 使うモデルを選ぶ・固定する](#step-8-使うモデルを選ぶ固定する)
12. [Step 9（推奨）: AWS の予算アラートを設定する](#step-9推奨aws-の予算アラートを設定する)
13. [個人プランに戻す方法](#個人プランに戻す方法)
14. [トラブルシューティング](#トラブルシューティング)
15. [付録 A: その他の認証方式](#付録-a-その他の認証方式)
16. [付録 B: Bedrock Mantle について](#付録-b-bedrock-mantle-について)
17. [参考リンク](#参考リンク)

---

## 1. 全体の流れ

```
[AWS コンソール]                      [WSL2 Ubuntu]
 Step 1 リージョンを決める
 Step 2 Anthropic モデルを有効化
 Step 3 IAM ユーザー + アクセスキー  →  Step 4 AWS CLI v2 を入れる
                                        Step 5 aws configure + 接続テスト
                                        Step 6 Claude Code の設定（ウィザード or 手動）
                                        Step 7 /status で確認
                                        Step 8 モデルを固定
 Step 9 予算アラート
```

所要時間の目安は 30〜60 分です。

---

## 2. 切り替える前に知っておくこと

| 項目 | 内容 |
|---|---|
| 料金 | Bedrock は **AWS からの従量課金**（使ったトークン量に応じて請求）です。Claude の個人プランの月額料金とは別で、プランの使用量上限もなくなります。 |
| デフォルトモデル | Bedrock では何も指定しなくてもメインモデルは **Opus 5.5** です。このドキュメントでは、Claude Code の更新でデフォルトが変わっても困らないよう、Opus 5.5 を明示的に固定します（Step 6・Step 8）。Opus は Sonnet より 1 トークンあたりの料金が高いので、Step 9 の予算アラートは必ず設定してください。 |
| 使えない機能 | Bedrock では **WebSearch ツールが使えません**。 |
| `/logout` | Bedrock 利用中は `/logout` コマンドを使えません（認証は AWS の認証情報で行うため）。 |
| 個人プランのログイン情報 | Bedrock に切り替えても、個人プランのログイン情報は残ります。設定を戻せば個人プランに戻せます（[戻し方](#個人プランに戻す方法)）。個人プランを解約するつもりなら、切り替える**前**に Claude Code で `/logout` しておくと後片付けが楽です（任意）。 |
| 設定ファイルの場所 | WSL2 の中の `~/.claude/settings.json`（Linux 側のホームディレクトリ）です。Windows 側の環境変数や設定は WSL2 には引き継がれません。 |

---

## Step 0: 現在の Claude Code を確認・更新する

WSL2 の Ubuntu ターミナルで実行します。

```bash
claude --version
```

Bedrock 設定ウィザード（`/setup-bedrock`）や新しいモデルを使うため、最新版に更新しておきます。

ネイティブインストール版の場合:

```bash
claude update
```

npm でインストールした場合:

```bash
npm install -g @anthropic-ai/claude-code@latest
```

> 参考: Opus 5.5 は v2.1.280 以降、Sonnet 5.5 は v2.1.284 以降、Haiku 5.5 は v2.1.293 以降、Fable 5.2 は v2.1.321 以降が必要です。

今の設定ファイルをバックアップしておきます。

```bash
cp ~/.claude/settings.json ~/.claude/settings.json.bak 2>/dev/null || echo "settings.json はまだありません"
```

シェルに Claude / AWS 関係の環境変数が残っていないか確認します（`~/.bashrc` などに `ANTHROPIC_API_KEY` が書いてあると混乱のもとです）。

```bash
env | grep -E '^(ANTHROPIC|CLAUDE|AWS)_' || echo "該当なし"
```

---

## Step 1: リージョンを決める

このドキュメントでは **`us-west-2`（米国西部・オレゴン）** の Bedrock を使います。

- コンソール上の表示名は `米国西部 (オレゴン) us-west-2` です。
- `us-west-2` は `us-*` リージョンなので、モデル ID は **`us.` で始まる推論プロファイル**（例: `us.anthropic.claude-opus-5-5`）を使います。
- `us.` の推論プロファイルは、リクエストを米国内の複数のリージョンに振り分けて処理します。呼び出し元（窓口）が `us-west-2` になる、という意味です。

> 別のリージョンにする場合は、以降の `us-west-2` を読み替えてください。リージョンによって使えるモデルが違うので、Step 5-3 のコマンドで必ず確認します。

---

## Step 2: Bedrock で Anthropic モデルを使えるようにする

Anthropic のモデルを初めて使うときは、AWS アカウントごとに一度だけ **ユースケースフォーム** の提出が必要です。

1. AWS マネジメントコンソールにサインインします。
2. 画面右上のリージョンを `米国西部 (オレゴン) us-west-2` に切り替えます。
3. サービス検索で **Amazon Bedrock** を開きます。
4. 左メニューの **モデルカタログ（Model catalog）** を開きます。
5. プロバイダー「Anthropic」のモデル（例: Claude Opus 5.5）を選びます。
6. ユースケースフォームの提出を求められたら、内容を入力して送信します。
   - 会社名・用途などを聞かれます。個人利用なら個人名・「個人のソフトウェア開発支援」などで構いません。
   - 公式ドキュメントによると、**送信するとすぐにアクセスが許可されます**。
7. （AWS Organizations を使っている場合のみ）管理アカウントから一度提出すれば、子アカウントにも自動で反映されます。

> 初めてモデルを呼び出すときに、AWS Marketplace 経由のサブスクリプションが自動で作られます。そのための権限は Step 3 のポリシーに含めています。

---

## Step 3: IAM ポリシーと IAM ユーザーを作る

ルートユーザーのアクセスキーは使わず、**Bedrock だけを呼び出せる IAM ユーザー**を作ります。

> 他の認証方式（IAM Identity Center/SSO、Bedrock API キーなど）を使いたい場合は [付録 A](#付録-a-その他の認証方式) を見てください。ここでは個人アカウントで一番わかりやすい「IAM ユーザー + アクセスキー」で進めます。

### 3-1. IAM ポリシーを作る

1. AWS コンソールで **IAM** を開きます。
2. 左メニュー **ポリシー** → **ポリシーの作成** を選びます。
3. **JSON** タブを選び、以下を貼り付けます（Claude Code 公式ドキュメントのポリシーそのままです）。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowModelAndInferenceProfileAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:ListInferenceProfiles",
        "bedrock:GetInferenceProfile"
      ],
      "Resource": [
        "arn:aws:bedrock:*:*:inference-profile/*",
        "arn:aws:bedrock:*:*:application-inference-profile/*",
        "arn:aws:bedrock:*:*:foundation-model/*"
      ]
    },
    {
      "Sid": "AllowMarketplaceSubscription",
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:ViewSubscriptions",
        "aws-marketplace:Subscribe"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:CalledViaLast": "bedrock.amazonaws.com"
        }
      }
    }
  ]
}
```

4. **次へ** を押し、ポリシー名を `ClaudeCodeBedrockAccess` などにして **ポリシーの作成** を押します。

### 3-2. IAM ユーザーを作る

1. IAM の左メニュー **ユーザー** → **ユーザーの作成** を選びます。
2. ユーザー名を `claude-code-bedrock` などにします。
3. 「AWS マネジメントコンソールへのユーザーアクセスを提供する」には **チェックを入れません**（CLI 専用ユーザーにします）。
4. 許可の設定で **ポリシーを直接アタッチする** を選び、3-1 で作った `ClaudeCodeBedrockAccess` にチェックを入れます。
5. 確認して **ユーザーの作成** を押します。

### 3-3. アクセスキーを発行する

1. 作ったユーザー `claude-code-bedrock` を開きます。
2. **セキュリティ認証情報** タブ → **アクセスキーを作成** を選びます。
3. ユースケースは **コマンドラインインターフェイス (CLI)** を選び、確認のチェックを入れて進みます。
4. 表示された **アクセスキー ID** と **シークレットアクセスキー** を控えます（`.csv ファイルをダウンロード` しておくと安全です）。

> **注意:** シークレットアクセスキーはこの画面でしか表示されません。また、キーを Git リポジトリやチャットに貼らないでください。

---

## Step 4: WSL2 に AWS CLI v2 を入れる

> 既に入っている場合は `aws --version` で `aws-cli/2.x` と表示されることを確認し、次の Step へ進んでください。`apt install awscli` で入る古いバージョン（v1）ではなく、公式インストーラーの v2 を使います。

WSL2 の Ubuntu ターミナルで実行します。

```bash
sudo apt update && sudo apt install -y unzip curl
```

```bash
cd /tmp && curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

```bash
unzip -q awscliv2.zip && sudo ./aws/install
```

```bash
aws --version
```

`aws-cli/2.x.x Python/... Linux/...` のように表示されれば成功です。

> ARM 版 Windows の場合は URL の `x86_64` を `aarch64` に変えてください。
> 既に v2 が入っていて更新したい場合は `sudo ./aws/install --update` を使います。

---

## Step 5: 認証情報を設定し、Bedrock に接続できるか確かめる

### 5-1. プロファイルを作る

Claude Code 用に `claude-bedrock` という名前のプロファイルを作ります。

```bash
aws configure --profile claude-bedrock
```

聞かれたら以下のように入力します。

```
AWS Access Key ID [None]: （Step 3-3 のアクセスキー ID）
AWS Secret Access Key [None]: （Step 3-3 のシークレットアクセスキー）
Default region name [None]: us-west-2
Default output format [None]: json
```

内容は `~/.aws/credentials` と `~/.aws/config` に保存されます。

### 5-2. 認証できるか確認する

```bash
aws sts get-caller-identity --profile claude-bedrock
```

`"Arn": "arn:aws:iam::123456789012:user/claude-code-bedrock"` のように表示されれば OK です。

### 5-3. 使える Claude のモデル（推論プロファイル）を確認する

```bash
aws bedrock list-inference-profiles --region us-west-2 --profile claude-bedrock --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'anthropic')].inferenceProfileId" --output table
```

`us.anthropic.claude-...` のような ID が並べば OK です。**ここに出てくる ID が、Claude Code で指定できるモデル ID です**（Step 8 で使います）。

Opus の ID だけに絞って確認する場合:

```bash
aws bedrock list-inference-profiles --region us-west-2 --profile claude-bedrock --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'claude-opus')].inferenceProfileId" --output table
```

一覧に **`us.anthropic.claude-opus-5-5`** があることを確認してください。ない場合は、一覧にある Opus の ID（例: `us.anthropic.claude-opus-4-8`）を以降の手順で使います。

### 5-4. 実際に Opus を呼び出してみる

使う予定の Opus 5.5 に短いメッセージを送り、エンドツーエンドで動くか確認します（料金は数円未満です）。

```bash
aws bedrock-runtime converse --region us-west-2 --profile claude-bedrock --model-id us.anthropic.claude-opus-5-5 --messages '[{"role":"user","content":[{"text":"こんにちは。一言で返事してください。"}]}]' --query 'output.message.content[0].text' --output text
```

返事のテキストが表示されれば、AWS 側の準備は完了です。

> `AccessDeniedException` などが出た場合は [トラブルシューティング](#トラブルシューティング) を見てください。

---

## Step 6: Claude Code を Bedrock に切り替える

方法は 2 つあります。**方法 1（ウィザード）がおすすめ**です。

### 方法 1: 設定ウィザード `/setup-bedrock` を使う（推奨）

1. Claude Code を起動します。

   ```bash
   claude
   ```

2. 個人プランでログイン済みなので、プロンプトに **`/setup-bedrock` を最後まで手入力** して Enter を押します。
   - Bedrock がまだ有効になっていないうちは、このコマンドはメニュー候補に出てきません。補完に頼らず全部打ち込んでください。
   - （参考）ログインしていない状態で `claude` を起動した場合は、ログイン画面で **3rd-party platform** → **Amazon Bedrock** を選ぶと同じウィザードが始まります。
3. ウィザードの質問に答えます。
   - **認証方法**: `~/.aws` の AWS プロファイル を選び、`claude-bedrock` を選択します。
     （他に「Bedrock API キー」「アクセスキーとシークレット」「環境変数にある認証情報」も選べます）
   - **リージョン**: `us-west-2`
   - ウィザードがアカウントで呼び出せる Claude モデルを確認し、**モデルを固定（pin）するか** 聞いてきます。Opus には **Opus 5.5（`us.anthropic.claude-opus-5-5`）** を選んで固定します（後から変更できます）。
4. 結果は `~/.claude/settings.json` の `env` ブロックに保存されます。
5. Claude Code をいったん終了（`/exit` または `Ctrl+C` 2 回）して、もう一度 `claude` で起動します。
6. `/model` を実行し、メインモデルが Opus になっているか確認します。違う場合は Opus を選んで `Enter` を押すと、今後のデフォルトとして保存されます。

> 認証情報・リージョン・固定モデルを後から変えたいときは、もう一度 `/setup-bedrock` を実行します。

### 方法 2: `settings.json` を手で編集する

ウィザードを使わない場合、またはウィザードの結果を確認・調整したい場合の方法です。

1. Claude Code を終了しておきます。
2. `~/.claude/settings.json` を開きます。

   ```bash
   nano ~/.claude/settings.json
   ```

3. 以下の内容にします。**既に他の設定がある場合は、それを消さずに `model` と `env` の項目を足してください。**

   ```json
   {
     "model": "opus",
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_PROFILE": "claude-bedrock",
       "AWS_REGION": "us-west-2",
       "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-5-5"
     }
   }
   ```

   | 項目 | 意味 |
   |---|---|
   | `model` | メインモデル。`opus` エイリアスを指定します |
   | `CLAUDE_CODE_USE_BEDROCK` | `1` で Bedrock を使う |
   | `AWS_PROFILE` | Step 5 で作った AWS CLI のプロファイル名 |
   | `AWS_REGION` | Bedrock のリージョン（プロファイルにリージョンがあれば省略可能ですが、明示しておくと確実です） |
   | `ANTHROPIC_DEFAULT_OPUS_MODEL` | `opus` エイリアスが指す Bedrock のモデル ID。Step 5-3 で確認した ID を書きます |

4. 既存の設定に `"model": "claude-opus-4-1-20250805"` のような**個人プラン向けのフルモデル名**が書いてある場合は、上の例のとおり `"model": "opus"` に書き換えてください（`model` が 2 つあると JSON として不正になります）。
5. JSON の書式が正しいか確認します（何も出力されずにエラーにならなければ OK）。

   ```bash
   python3 -m json.tool ~/.claude/settings.json > /dev/null && echo "JSON OK"
   ```

6. `claude` を起動します。

> `~/.bashrc` に `export CLAUDE_CODE_USE_BEDROCK=1` などを書く方法もありますが、`settings.json` の `env` にまとめておくと管理しやすく、元に戻すのも簡単です。

---

## Step 7: 動作を確認する

Claude Code を起動して、次のコマンドを実行します。

```
/status
```

以下を確認します。

- プロバイダーが **Amazon Bedrock** になっている
- リージョンが `us-west-2` になっている（どこから読み込んだかも表示されます）
- 使用中のモデルが Opus（`us.anthropic.claude-opus-5-5`）になっている

続けて簡単な質問（例: 「こんにちは」）を送り、返事が返ってくれば切り替え完了です。

> 起動時に Claude Code が固定モデルやデフォルトモデルを使えるか確認し、使えない場合は代わりのモデルに切り替えたり、固定モデルの更新を提案したりすることがあります。

---

## Step 8: 使うモデルを選ぶ・固定する

### 8-1. その場で切り替える

Claude Code の中で `/model` を実行すると、モデル一覧から選べます。

- `Enter`: そのモデルに切り替え、今後のデフォルトとして保存
- `s`: このセッションだけ切り替え

> Bedrock では料金は AWS 側で決まるため、一覧に価格は表示されません。

### 8-2. Bedrock でのデフォルト

| 用途 | 何も指定しない場合 | 例（`us-*` リージョン） |
|---|---|---|
| メインモデル / `opus` エイリアス | Opus 5.5 | `us.anthropic.claude-opus-5-5` |
| `sonnet` エイリアス、バックグラウンド処理 | Sonnet 4.5 | `us.anthropic.claude-sonnet-4-5-20250929-v1:0` |
| `haiku` エイリアス | Haiku 4.5 | `us.anthropic.claude-haiku-4-5-20251001-v1:0` |

### 8-3. モデルを固定する

Step 6 方法 2 の設定（`"model": "opus"` と `ANTHROPIC_DEFAULT_OPUS_MODEL`）で、メインモデルは Opus 5.5 に固定されています。

`sonnet` / `haiku` エイリアスや、バックグラウンド処理で使うモデルも固定しておきたい場合は、`env` に 2 行足します。`~/.claude/settings.json` の最終形の例です。

```json
{
  "model": "opus",
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_PROFILE": "claude-bedrock",
    "AWS_REGION": "us-west-2",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-5-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-4-6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "us.anthropic.claude-haiku-4-5-20251001-v1:0"
  }
}
```

- `ANTHROPIC_DEFAULT_HAIKU_MODEL` は、`haiku` エイリアスに加えて**バックグラウンド処理**にも使われます。指定しない場合、バックグラウンド処理は Sonnet 4.5 で動きます。
- Opus 4.8 を使いたい場合は、`ANTHROPIC_DEFAULT_OPUS_MODEL` を `us.anthropic.claude-opus-4-8` に変えます。
- 環境変数 `ANTHROPIC_MODEL` でもメインモデルを指定できます。ただしこちらは `/model` で `Enter` を押して保存したデフォルトより優先されるため、このドキュメントでは `model` 設定を使っています。

### 8-4. 主なモデル ID（Bedrock Invoke API）

| モデル | 指定する ID | 備考 |
|---|---|---|
| Opus 5.5 | `us.anthropic.claude-opus-5-5` | Bedrock でのデフォルト。このドキュメントで使うモデル |
| Opus 4.8 | `us.anthropic.claude-opus-4-8` | |
| Sonnet 4.6 | `us.anthropic.claude-sonnet-4-6` | |
| Sonnet 4.5 | `us.anthropic.claude-sonnet-4-5-20250929-v1:0` | `sonnet` / バックグラウンドのデフォルト |
| Haiku 4.5 | `us.anthropic.claude-haiku-4-5-20251001-v1:0` | |
| Haiku 5.5 | `claude-haiku-5-5` | v2.1.293 以降。Anthropic 形式の ID で指定します（例: `claude --model claude-haiku-5-5`） |
| Fable 5.2 | `global.anthropic.claude-fable-5-2` | v2.1.321 以降 |

- 先頭の `us.` はリージョンごとの推論プロファイルの接頭辞です。`eu-*` なら `eu.`、`ap-*` なら `apac.`、それ以外は `global.` になります。
- 東京リージョンで日本国内の推論プロファイル（`jp.`）を使いたい場合は、`ANTHROPIC_BEDROCK_REGION_PREFIX` に `jp` を指定できます。
- **実際に使える ID は、必ず Step 5-3 のコマンドで確認してください。** アカウントやリージョン、時期によって変わります。
- Sonnet 5.5 などは Bedrock の別エンドポイント「Mantle」で提供されている場合があります（[付録 B](#付録-b-bedrock-mantle-について)）。

### 8-5. 1M トークンのコンテキストについて

Bedrock では Fable 系、Sonnet 5 以降、Opus 4.7 以降が、標準で 100 万トークンのコンテキストで動きます。200K に抑えたい場合は `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"` を `env` に追加します。

---

## Step 9（推奨）: AWS の予算アラートを設定する

従量課金なので、使いすぎに気づけるようにしておきます。

1. AWS コンソールで **Billing and Cost Management** → **予算（Budgets）** を開きます。
2. **予算を作成** → テンプレートの **月次コスト予算** などを選びます。
3. 月の上限金額（例: 50 USD）と通知先メールアドレスを入力して作成します。

---

## 個人プランに戻す方法

1. Claude Code を終了します。
2. `~/.claude/settings.json` の `env` から以下を削除します。
   - `CLAUDE_CODE_USE_BEDROCK`
   - `AWS_PROFILE`、`AWS_REGION`
   - `ANTHROPIC_MODEL`、`ANTHROPIC_DEFAULT_*_MODEL` など Bedrock 用に追加したもの
   - （SSO を使った場合）`awsAuthRefresh`

   バックアップから戻しても構いません。

   ```bash
   cp ~/.claude/settings.json.bak ~/.claude/settings.json
   ```

3. `~/.bashrc` などに `export CLAUDE_CODE_USE_BEDROCK=1` を書いた場合は、それも削除して `source ~/.bashrc` するか、ターミナルを開き直します。
4. `claude` を起動し、必要なら `/login` で個人プランにログインします。
5. `/status` で個人プラン（Claude アカウント）になっていることを確認します。

---

## トラブルシューティング

| 症状 | 原因と対処 |
|---|---|
| `AccessDeniedException` | ① Step 2 のユースケースフォームが未提出 → 提出する。② IAM ポリシーがユーザーに付いていない → Step 3 を確認。③ Marketplace の権限が足りない → Step 3-1 のポリシーの 2 つ目のブロックを確認。 |
| `on-demand throughput isn't supported` | モデル ID に推論プロファイル ID（`us.anthropic.…` のように接頭辞付き）を指定してください。 |
| Opus 5.5 が `us-west-2` で使えない | Step 5-3 のコマンドで `us-west-2` から使える Opus の ID を確認し、`ANTHROPIC_DEFAULT_OPUS_MODEL` をその ID（例: `us.anthropic.claude-opus-4-8`）に変えます。どうしても Opus 5.5 を使いたい場合は、`AWS_REGION` を別の米国リージョン（例: `us-east-1`）にして同じコマンドで確認します。 |
| `/status` が個人プランのまま | `settings.json` の JSON 書式が壊れていないか（Step 6 方法 2 の 5）、Claude Code を再起動したかを確認します。 |
| `Signature expired` / `InvalidSignatureException` など署名エラー | **WSL2 の時計のずれ**が原因のことがよくあります（PC のスリープ復帰後など）。Windows の PowerShell で `wsl --shutdown` を実行してから Ubuntu を開き直すか、Ubuntu で `sudo hwclock -s` を実行します。`date` コマンドで時刻を確認できます。 |
| `aws sso login` でブラウザが開かない（SSO 利用時） | WSL2 には Windows のブラウザを開く仕組みが標準で入っていないことがあります。`sudo apt install -y wslu` を入れて `export BROWSER=wslview` を設定するか、`aws sso login --profile <名前> --use-device-code` で表示される URL とコードを Windows のブラウザで開きます。 |
| SSO のサインイン画面が何度も開く | `settings.json` から `awsAuthRefresh` を消し、`aws sso login` を手動で実行してください。 |
| `/context` のトークン数が 0 になる | Claude Code を v2.1.196 以降に更新します。 |
| WebSearch が使えない | Bedrock の仕様です（WebSearch ツールは Bedrock では使えません）。 |

設定の読み込み状況は、Claude Code 内の `/status` でいつでも確認できます。

---

## 付録 A: その他の認証方式

Claude Code は AWS SDK の標準の認証情報チェーンを使うので、以下の方法も使えます。

> どの方式でも、Opus を使うための `"model": "opus"` と `"ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-5-5"` は、Step 6 方法 2 と同じように追加してください（以下の例では省略しています）。

### A-1. Bedrock API キー

Bedrock コンソールの **API キー** 画面で発行したキーを使う方法です。IAM ユーザーやアクセスキーを作らずに済みます。

- 短期キー: 最長 12 時間有効（AWS は本番用途にはこちらを推奨）
- 長期キー: 設定した有効期限まで有効

```json
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-west-2",
    "AWS_BEARER_TOKEN_BEDROCK": "（発行した Bedrock API キー）"
  }
}
```

> キーを `settings.json` に書く場合は、ファイルを他人に見られないようにしてください（`chmod 600 ~/.claude/settings.json`）。

### A-2. IAM Identity Center（SSO）

長期のアクセスキーを PC に置かずに済む、より安全な方法です。

```bash
aws configure sso
```

```bash
aws sso login --profile my-sso
```

`settings.json` の例（認証が切れたとき `awsAuthRefresh` のコマンドが自動で実行されます）:

```json
{
  "awsAuthRefresh": "aws sso login --profile my-sso",
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_PROFILE": "my-sso",
    "AWS_REGION": "us-west-2"
  }
}
```

- `awsAuthRefresh` は、Claude Code が認証情報の期限切れを検知したときだけ実行されます。対話入力が必要なコマンドは使えません。
- SSO の `sso_region` と Bedrock のリージョンは別々で構いません。

### A-3. AWS マネジメントコンソールの認証情報（`aws login`）

AWS CLI 2.32.0 以降では `aws login` でコンソールのサインインを CLI に使えます。セッションは最長 12 時間です。

### A-4. 環境変数のアクセスキー

```bash
export AWS_ACCESS_KEY_ID=your-access-key-id
export AWS_SECRET_ACCESS_KEY=your-secret-access-key
export AWS_SESSION_TOKEN=your-session-token   # 一時的な認証情報のときだけ必要
```

---

## 付録 B: Bedrock Mantle について

**Mantle** は、Claude のモデルを Bedrock の Invoke API ではなく Anthropic API と同じ形式で提供する Bedrock のエンドポイントです。認証情報は通常の Bedrock と同じものを使います。

- モデル ID は `anthropic.` で始まり、バージョン接尾辞がありません（例: `anthropic.claude-sonnet-5`、`anthropic.claude-haiku-4-5`）。Anthropic のモデル一覧では Sonnet 5.5 が `anthropic.claude-sonnet-5-5` と記載されています。
- 使えるモデルは AWS から許可された内容によって異なります。
- IAM には `bedrock:` とは別に `bedrock-mantle:CreateInference` と `bedrock-mantle:CountTokens` の権限が必要です。

通常の Bedrock と併用する場合は、`env` に両方を設定します。Mantle 形式の ID は Mantle へ、それ以外は Invoke API へ自動で振り分けられます。

```json
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "CLAUDE_CODE_USE_MANTLE": "1",
    "AWS_PROFILE": "claude-bedrock",
    "AWS_REGION": "us-west-2"
  }
}
```

`/status` に `Amazon Bedrock + Amazon Bedrock (Mantle)` と表示されれば有効です。Mantle でモデル ID を指定して `400` エラーになる場合、そのモデルは Mantle では提供されていません（`us.anthropic.…` のような推論プロファイル ID は Mantle では使えません）。

まずは本編の通常の Bedrock（Invoke API）で動かし、必要になったら Mantle を試すのがおすすめです。

---

## 参考リンク

- 関連ドキュメント: [Windows の VS Code から WSL2 の Claude Code を使う](claude-code-vscode-wsl2.md)
- 関連ドキュメント: [WSL2 に直接入れる構成と Dev Container 構成の比較](wsl2-vs-devcontainer.md)
- Claude Code on Amazon Bedrock: https://code.claude.com/docs/en/amazon-bedrock
- Claude Code モデル設定: https://code.claude.com/docs/en/model-config
- Claude Code 環境変数一覧: https://code.claude.com/docs/en/env-vars
- Claude のモデル一覧: https://platform.claude.com/docs/en/about-claude/models/overview
- AWS CLI v2 のインストール: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
