# Claude Code を WSL2 に直接入れる構成と Dev Container 構成の比較

Windows + WSL2 + VS Code（Windows）+ Amazon Bedrock の環境で、Claude Code を **WSL2 に直接入れる構成**と、**Dev Container（開発用コンテナ）に入れる構成**のどちらにメリットがあるかを調べて比較しました。

- 最終確認日: 2026-12-13
- 比較の内容は公式ドキュメントで確認できたことだけに基づいています。出典は末尾にまとめています。

---

## 目次

1. [比較する 2 つの構成](#1-比較する-2-つの構成)
2. [結論](#2-結論)
3. [比較表](#3-比較表)
4. [項目ごとの比較](#4-項目ごとの比較)
5. [どちらを選ぶか](#5-どちらを選ぶか)
6. [構成 A のまま安全性を上げる: Bash サンドボックス](#6-構成-a-のまま安全性を上げるbash-サンドボックス)
7. [確認できなかった点](#7-確認できなかった点)
8. [出典](#8-出典)

---

## 1. 比較する 2 つの構成

```
構成 A: WSL2 に直接（今の構成）          構成 B: Dev Container
Windows                                  Windows
├─ VS Code                               ├─ VS Code + Dev Containers 拡張
└─ WSL2 Ubuntu                           ├─ Docker Desktop（WSL 2 ベースのエンジン）
    ├─ Claude Code                       └─ WSL2
    ├─ ~/.aws（AWS 認証情報）                └─ Docker コンテナ
    └─ ~/.claude/settings.json                  ├─ Claude Code
                                                ├─ ~/.claude（ボリュームで保持）
                                                └─ プロジェクト（マウント）
```

**ポイント:** Windows で Dev Container を使うには、Docker Desktop を **WSL 2 ベースのエンジン**で動かします（Microsoft の手順で前提とされています）。つまり構成 B は WSL2 をやめる構成ではなく、**WSL2 の上に Docker のコンテナを 1 層足す構成**です。

---

## 2. 結論

**個人で、自分の（信頼できる）リポジトリを、Claude の操作を確認しながら使う**なら、**構成 A（WSL2 に直接）に組み込みの Bash サンドボックスを足す**のがおすすめです。手間が少なく、今の Bedrock の設定がそのまま使えます。

**Dev Container にメリットがあるのは、次のような場合です。**

- 他人が作ったリポジトリなど、**信頼しきれないコード**を扱う
- 確認なしで Claude に**長時間まかせたい**（`--dangerously-skip-permissions`）
- プロジェクトごとに**環境を分けたい・作り直せるようにしたい**
- **チームで同じ環境**を使いたい
- Claude を、WSL2 の他のファイル（`~/.aws` など）や Windows のファイルから**切り離したい**

---

## 3. 比較表

| 観点 | 構成 A: WSL2 に直接 | 構成 B: Dev Container |
|---|---|---|
| 必要なもの | WSL2 のみ | WSL2 + Docker Desktop + VS Code の Dev Containers 拡張 + プロジェクトごとの `devcontainer.json` |
| 導入の手間 | 少ない（済んでいる） | 中程度（公式の比較表で「Medium」） |
| 分離の範囲 | 分離なし。Claude は WSL2 のユーザー権限で動く。Bash サンドボックスを使うと**シェルコマンドだけ**を制限できる | **開発環境全体**をコンテナに分離。コマンドはコンテナ内で実行される |
| Windows・WSL2 のファイルへのアクセス | WSL2 のホーム（`~/.aws` を含む）や、`/mnt/c` 経由の Windows のファイルにも届く | マウントしたプロジェクトとコンテナ内だけ |
| 確認なしの実行（`--dangerously-skip-permissions`） | 公式は推奨していない（コンテナ・VM・サンドボックスランタイム内で使うよう案内） | 非 root ユーザーで動かせば使える、と公式に記載あり |
| Bedrock の認証 | 今の `~/.aws` のプロファイルがそのまま使える | ホストの認証情報ファイルはマウントせず、環境変数などで渡すよう公式が推奨。設定し直しが必要 |
| VS Code との連携 | ターミナルの `claude` と VS Code の連携はそれぞれの説明から判断（組み合わせは明記なし） | 「チャットパネルも統合ターミナルの `claude` もコンテナ内で動き、同じ `~/.claude` を共有する」と**公式に明記** |
| Claude Code の更新 | `claude update` | Feature は最新版を入れて自動更新。バージョン固定は Dockerfile で行う |
| 設定・ログイン情報の保持 | WSL2 のホームにそのまま残る | 作り直す（rebuild）とホームが消える。ボリュームで `~/.claude` を保持する設定が必要 |
| 性能 | プロジェクトを `/home` に置けば良好 | プロジェクトを WSL2 側かコンテナのボリュームに置けば良好。Docker Desktop の CPU・メモリの上限に注意 |
| 費用 | 追加費用なし | Docker Desktop は個人利用・小規模事業（従業員 250 人未満**かつ**年間売上 1,000 万ドル未満）なら無料。それ以外は有料プラン |
| 再現性・チーム共有 | 各自で手作業 | `devcontainer.json` をリポジトリに入れれば同じ環境を再現できる |

---

## 4. 項目ごとの比較

### 4-1. 分離・安全性（Dev Container の一番のメリット）

**構成 A（WSL2 に直接）**

- Claude が実行するコマンドは、WSL2 のあなたのユーザー権限で動きます。WSL2 からは `/mnt/c` 経由で Windows のファイルも見えます。
- 組み込みの **Bash サンドボックス**（WSL2 で対応）を使うと、シェルコマンドの書き込み先を作業フォルダーに限り、ネットワーク接続を確認制にできます。
- ただし公式ドキュメントには「**Bash サンドボックスはセキュリティ境界ではない**」と明記されています。また、Claude 自身のファイル操作（Read / Edit / Write）、MCP サーバー、フックはサンドボックスの外で動きます。

**構成 B（Dev Container）**

- Claude Code のプロセス全体（ファイル操作、MCP サーバー、フックを含む）がコンテナの中で動きます。
- 公式の参考コンテナには、外向きの通信を許可した宛先だけに絞るファイアウォール（`init-firewall.sh`）が入っています（任意。使うにはコンテナに追加の権限 `NET_ADMIN`・`NET_RAW` が必要）。
- ただし公式ドキュメントは次の点も注意しています。
  - どんな仕組みも、すべての攻撃を防げるわけではない
  - `--dangerously-skip-permissions` で動かした場合、悪意のあるプロジェクトがコンテナ内の情報（`~/.claude` に保存された Claude Code の認証情報を含む）を外部に持ち出すことは防げない
  - プロジェクトのフォルダーはホストからマウントされているので、Claude はその中のファイルを変更できる
  - 信頼できるリポジトリだけで使い、Claude の動作を見守ること

**公式の比較表（抜粋）**

| 方式 | 分離の範囲 | Docker | 導入の手間 |
|---|---|---|---|
| Bash サンドボックス | Bash などのシェルコマンドとその子プロセス | 不要 | WSL2 では少ない |
| Dev Container | 開発環境全体 | 必要 | 中程度 |

### 4-2. Bedrock の認証（構成 A が楽）

- **構成 A:** 今の `~/.aws` のプロファイル（`claude-bedrock`）と `~/.claude/settings.json` がそのまま使えます。
- **構成 B:** 公式ドキュメントは「ホストの `~/.ssh` やクラウドの認証情報ファイルをコンテナにマウントしない」「Bedrock などの認証情報は `containerEnv` の環境変数などで渡す」「リポジトリ単位のトークンや短期間で切れるトークンを使う」と勧めています。
  - そのため、`~/.aws` をマウントするのではなく、別の方法で認証情報を渡す必要があります。Bedrock の場合は、**短期の Bedrock API キー**（最長 12 時間有効、環境変数 `AWS_BEARER_TOKEN_BEDROCK`）が「短期間で切れるトークン」に当たります。
  - `devcontainer.json` はリポジトリに入れるファイルなので、キーそのものを書かないよう注意が必要です。
  - コンテナの中の `~/.claude/settings.json` は WSL2 のものとは別なので、Bedrock の設定（`CLAUDE_CODE_USE_BEDROCK`、`AWS_REGION` など）もコンテナ用に用意し直します。

### 4-3. VS Code との連携（構成 B は公式に明記されている）

- **構成 B:** Anthropic のドキュメントに「VS Code では、拡張のチャットパネルも統合ターミナルの `claude` も**コンテナの中で動き、同じ `~/.claude` の設定を共有する**」と明記されています。Claude Code の Dev Container Feature を使うと、Claude Code の VS Code 拡張もコンテナに自動で追加されます。
- **構成 A:** 「WSL に接続したウィンドウの統合ターミナルで `claude` を動かすと VS Code と連携する」という組み合わせそのものを書いた箇所はありませんでした（[claude-code-vscode-wsl2.md](claude-code-vscode-wsl2.md) の 7 章）。また、チャットパネルで動くのは拡張に同梱された Claude Code です。

### 4-4. 導入と維持の手間（構成 A が楽）

- **構成 B で追加で必要なもの:**
  - Docker Desktop（「Use WSL 2 based engine」を有効にする）
  - VS Code の Dev Containers 拡張
  - プロジェクトごとの `.devcontainer/devcontainer.json`
- **作り直し（rebuild）でホームが消える:** そのままだとログインや設定がやり直しになります。公式ドキュメントでは、ボリュームを `~/.claude` にマウントし、`CLAUDE_CONFIG_DIR` を設定して保持する方法が紹介されています。
- **更新:** Claude Code の Dev Container Feature は常に最新版を入れ、コンテナ内で自動更新されます。バージョンを固定したい場合は、Dockerfile で `npm install -g @anthropic-ai/claude-code@X.Y.Z` のように入れます。
- **参考コンテナの位置づけ:** Anthropic の参考コンテナは「動く例」であり、保守されたベースイメージではないとされています。

### 4-5. 性能（どちらもファイルの置き場所が大事）

- **構成 A:** プロジェクトを `/mnt/c` ではなく `/home` に置くと、Claude Code の検索が速く正確になります（Claude Code のトラブルシューティングより）。
- **構成 B:** Windows のドライブ（`C:\`）にあるファイルを Docker から使うと、OS をまたぐファイル共有になり大幅に遅くなります。Microsoft は WSL2 のファイルシステムに置くことを勧めています。名前付きボリューム（「Clone Repository in Container Volume」）を使う方法もあります。
- Docker Desktop は既定ではマシンの性能の一部しかコンテナに割り当てないため、必要に応じて設定で CPU・メモリを増やします。

### 4-6. 費用

- **Claude Code と Bedrock の料金:** どちらの構成でも同じです。
- **Docker Desktop:** 個人利用、教育、非商用のオープンソース、小規模事業（従業員 250 人未満**かつ**年間売上 1,000 万ドル未満）は無料です。どちらかの条件を超える組織での仕事に使う場合は、有料プラン（Pro / Team / Business）が必要です。

### 4-7. 再現性・チーム共有（構成 B のメリット）

- `devcontainer.json` をリポジトリに入れておけば、誰でも同じ環境を作れます。組織のポリシー（設定、環境変数）をまとめて配るのにも向いています。
- ただし公式ドキュメントは「Dev Container は**決まりごと（慣習）であって強制力のある境界ではない**」とも書いています。Claude Code はコンテナがなくても動くからです。また、リポジトリに書き込める人なら誰でも Dockerfile を書き換えられます。

---

## 5. どちらを選ぶか

| あなたの使い方 | おすすめ |
|---|---|
| 個人で、自分のリポジトリを、Claude の操作を確認しながら使う | **構成 A + Bash サンドボックス**（6 章） |
| 他人のリポジトリや、信頼しきれないコードを扱う | **構成 B** |
| 確認なしで長時間まかせたい（`--dangerously-skip-permissions`） | **構成 B**（非 root ユーザーで動かす） |
| プロジェクトごとに言語やツールのバージョンを分けたい | **構成 B** |
| チームで同じ環境を使いたい | **構成 B** |
| Docker を入れたくない／会社の規模が Docker Desktop の無料条件を超える | **構成 A** |

> 構成 A と B は両立できます。普段は構成 A で使い、信頼できないリポジトリを扱うときだけ Dev Container を使う、という使い分けもできます。

---

## 6. 構成 A のまま安全性を上げる: Bash サンドボックス

WSL2 では、Claude Code の組み込みの Bash サンドボックスが使えます（WSL1 とネイティブ Windows は非対応）。

1. 必要なパッケージを入れます（WSL2 の Ubuntu で実行）。

   ```bash
   sudo apt-get install bubblewrap socat
   ```

2. Claude Code を起動し直して、`/sandbox` を実行し、モードを選びます。
   - **Sandbox commands, with regular permissions**: サンドボックス内で、通常どおり確認しながら実行
   - **Sandbox commands, with auto-allow**: サンドボックス内のコマンドは確認なしで実行
3. すべてのプロジェクトで有効にする場合は、`~/.claude/settings.json` に次の `sandbox` の項目を追加します（Bedrock の `env` など、既存の設定は消さずに残してください）。

   ```json
   {
     "sandbox": {
       "enabled": true,
       "failIfUnavailable": true
     }
   }
   ```

   `failIfUnavailable` を `true` にすると、サンドボックスが使えないとき（bubblewrap が入っていないときなど）に、サンドボックスなしでコマンドが実行されるのを防げます（既定ではサンドボックスなしで実行されます）。

4. 動作確認として、Claude に次の 2 つのコマンドを実行してもらいます。1 つ目は `Read-only file system`、2 つ目は `Could not resolve host` で失敗すれば、サンドボックスが効いています。

   ```bash
   touch ~/sandbox-probe
   ```

   ```bash
   curl --noproxy '*' https://example.com
   ```

> 注意: Ubuntu では AppArmor が bubblewrap の起動を止めることがあります。その場合は公式のトラブルシューティング（Troubleshoot Bash sandboxing）を参照してください。

---

## 7. 確認できなかった点

- **Windows・WSL2 での Dev Container:** Anthropic の Dev Container のドキュメントには、Windows・WSL2 での使い方の記載がありませんでした。Windows での前提（Docker Desktop の WSL 2 ベースのエンジン）は Microsoft のドキュメントによります。
- **参考コンテナの中身:** 参考コンテナのファイル（`devcontainer.json`、`Dockerfile`、`init-firewall.sh`）は読んでいません。ファイアウォールが許可する宛先に、Bedrock（`us-west-2` の AWS のエンドポイント）が含まれるかは未確認です。ファイアウォールを使う場合は、Bedrock への通信を許可する必要があるかもしれません。
- **SSO（IAM Identity Center）の認証情報:** コンテナ内で SSO の認証情報をどう使うかは、公式ドキュメントに記載がありませんでした。
- **VS Code の公式ページ:** VS Code・Docker・Microsoft のページは調査環境のネットワーク制限で直接読めず、検索結果に出た公式ページの内容で確認しました。
- **実機での確認:** どちらの構成も実機では試していません。

---

## 8. 出典

Claude Code（Anthropic）

- Development containers: https://code.claude.com/docs/en/devcontainer
- Sandboxing: https://code.claude.com/docs/en/sandboxing
- Set up Bash sandboxing: https://code.claude.com/docs/en/sandbox-setup
- Choose a sandbox environment: https://code.claude.com/docs/en/sandbox-environments
- Security: https://code.claude.com/docs/en/security
- Setup（Windows / WSL）: https://code.claude.com/docs/en/setup
- Troubleshooting（WSL の検索性能）: https://code.claude.com/docs/en/troubleshooting
- VS Code 拡張の設定: https://code.claude.com/docs/en/vs-code-settings
- Amazon Bedrock: https://code.claude.com/docs/en/amazon-bedrock

VS Code・Microsoft・Docker

- Set up Dev Containers on Windows（Microsoft Learn）: https://learn.microsoft.com/en-us/windows/dev-environment/docker/dev-containers
- Developing inside a Container: https://code.visualstudio.com/docs/devcontainers/containers
- Improve disk performance: https://code.visualstudio.com/remote/advancedcontainers/improve-performance
- Using Dev Containers in WSL 2: https://code.visualstudio.com/blogs/2020/07/01/containers-wsl
- Docker Desktop license agreement: https://docs.docker.com/subscription-billing/desktop-license/
- Docker Plans FAQs: https://www.docker.com/pricing/faq/
