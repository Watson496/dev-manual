# 環境の設定

- このマシンの開発環境の設定の状態と、それを保つための手順

## 土台

- GitHubのcommit署名用ssh鍵
    - 秘密鍵は1Passwordで管理する
    - 公開鍵は`~/.ssh/id_ed25519_github.pub`に置く
- 1Password CLI（`op`）：クレデンシャルの管理
- gitleaks：commit時にクレデンシャルの混入を検査する
    - グローバルのpre-commitフック`~/.config/git/hooks/pre-commit`で`gitleaks protect --staged`を実行する
    - `core.hooksPath`を`~/.config/git/hooks`にしている
    - フックは、リポジトリ側の`.git/hooks/pre-commit`があればそれも呼ぶ
- awscli
- session-manager：SSMでEC2に接続する
- Docker Desktop：Dockerの実行環境

### クレデンシャルの管理

- クレデンシャルは平文で置かず、1Password CLI（`op`）で管理する
    - シェルの設定やスクリプトには、値ではなく1Passwordの参照（`op://...`）を書く
- 開発用のvault（`Dev`）に入れる
    - 参照は`op://Dev/<item>/<field>`と書く
- ブラウザから手動で使うroot accountやBreak-glassなどのLogin itemは、`Personal` vaultに入れる
- 特定のコマンドでだけ使うものは、`op run`でそのコマンドにだけ渡す
    - 例：APIキーを使うスクリプトやCLI
- シェルでの作業全般で暗黙に参照されるものは、`~/.zshrc`で`op read`してexportする
    - 例：パッケージレジストリのトークン
- シェルから起動するすべてのプロセスに渡るので、最小限にする
- `op run`で使うenvファイルは、使うリポジトリの中に置き、gitで管理する
    - 例：`<repo>/.env.op`
    - 書くのは参照だけなので、コミットしても値は漏れない
    - リポジトリ横断で使うものも、各リポジトリのenvファイルに同じitemへの参照を書く
    - リポジトリに紐付かないスクリプトで使うものだけ、リポジトリの外（`~/.config/op/env/<用途>.env`など）に置く

```
ANTHROPIC_API_KEY=op://Dev/Anthropic/credential
```

```sh
op run --env-file=.env.op -- <command>
```

#### 秘密情報を含む場所

- 秘密情報の正規の保存先は、1PasswordとmacOSのKeychainに限定する
    - 1Passwordのデータ：`~/Library/Application Support/1Password/`
    - Keychainのデータ：`~/Library/Keychains/`
- 用途上ローカルファイルを必要とするものは、対応するCLIから間接的に利用し、内容を直接取得、表示しない
    - SSH秘密鍵：`~/.ssh/`
    - AWSの一時的な認証情報：`~/.aws/sso/cache/`、`~/.aws/cli/cache/`
    - Docker Desktopの認証情報：`~/.docker/`とKeychain
    - coding agentのsession、shell snapshot、履歴
- ブラウザ、VPN、各アプリも認証情報を保持する
    - Chrome、Chromium、Firefox、Safariのprofile
    - Tunnelblick、Minecraft、ProtectedCloudStorageのデータ
    - coding agentが直接読む必要はないため、Codexからの読み取りを禁止する
- 理想環境には、長期credentialを平文で保持するファイルを置かない
    - `~/.aws/credentials`は使わず、IAM Identity Centerを使う
    - CodexはKeychainで認証し、`~/.codex/auth.json`を使わない
    - `gh auth login`は使わず、`~/.config/gh/hosts.yml`にtokenを保存しない
- `~/.zshrc`、`.env.op`、スクリプトには、秘密値ではなく1Passwordの参照だけを書く

## ツールのバージョン管理

- mise：言語ランタイムと、プロジェクトごとにバージョンを切り替える開発CLI
- Homebrew：miseで扱わないもので、Homebrewで管理できるものすべて
- 言語ランタイムはHomebrewで入れない

### Homebrew

- `~/.Brewfile`を正本にする
- 追加するときは、先に`~/.Brewfile`を編集してから反映する
- `brew bundle dump`で作り直さない（並びとコメントが消える）
- 一般的な用途ごとにまとめ、`# ==== Git ====`のような見出しで区切る
- 特定のプロジェクトのために入れたものは、プロジェクトごとのまとまりにして、caskの前に置く
- ほかのformulaの依存として入るだけのものは書かない
- コードから分からない理由だけ、行末にコメントで書く

```sh
brew bundle --global          # ~/.Brewfileの内容をインストール
brew bundle cleanup --global  # ~/.Brewfileにないものを表示（--forceで削除）
```

### mise

- 設定は`~/.config/mise/config.toml`
- `minimum_release_age = "3d"`で、原則としてリリースから3日たっていないバージョンは入れない
    - セキュリティ要件などで特別な事情がある場合は除く
- `paranoid = true`で、miseのセキュリティ上のチェックを厳しくしている
- PythonとRubyはビルド済みのものだけを使う（`python.compile = false`、`ruby.compile = false`）
    - ソースからビルドすると、ビルド時のHomebrewのライブラリにリンクする
    - Homebrewはその関係を知らないので、`brew autoremove`などでライブラリが消えるとランタイムが壊れる
    - ビルド済みのものはライブラリを同梱していて、Homebrewに依存しない
    - ビルド済みが無い版はインストールに失敗するので、そのときに個別に判断する
- gemのネイティブ拡張が外部のライブラリを必要とする場合は、そのライブラリをBrewfileに書く
- node：リポジトリの方針に従う
    - `.node-version`、`.tool-versions`、`mise.toml`など
    - グローバルのnodeは既定用
- python：原則としてuvを使う
    - グローバルのPythonは通常版（free-threadedの`t`付きではない）
- go、ruby：特記事項なし
- GitHub APIのトークンは、ghtknから必要なときだけ取得する
    - 未認証だと、GitHub APIのrate limitにかかりやすい
    - トークンを環境変数に置かずに済む

```toml
[settings.github]
credential_command = "ghtkn get"
```

## GitHubの認証

- ghtkn：Device Flowで短命（8時間）のGitHub access tokenを発行するCLI
    - 短命なので、漏洩時のリスクが小さい
    - 平文で保存されにくい
- `gh auth login`とPATは使わない
    - `gh auth login`のトークンは無期限で、書き込みを含む強い権限を持つ

### GitHub Appの使い分け

- 設定は`~/.config/ghtkn/ghtkn.yaml`
- ownerごとにAppを1つ作る
    - privateなAppは、所有するアカウントにしかinstallできないため
- `Watson496/write`：Watson496（ユーザー）のリポジトリ用
    - 設定ファイルの先頭に置き、ghtkn自体の既定にする
- `WaTTson496/write`：WaTTson496（org）のリポジトリ用
- 個人のリポジトリなので、権限ごとには分けていない

### agentの常駐とunlock

- agent backendを使い、launchdで常駐させている
    - 設定は`~/Library/LaunchAgents/com.suzuki-shunsuke.ghtkn-agent.plist`
- agentは起動直後はlockされている
- 再起動後は、次のコマンドで一度unlockする
    - passphraseを対話的に入力するので、人が実行する

```sh
ghtkn agent unlock --enable-refresh
```

- `~/.zshrc`には、Appをまとめて再認証するヘルパー関数（`ghtkn-auth-all`など）を置いている

### ghとの連携

- `~/.local/bin/gh`のラッパーで、`ghtkn exec`を経由させる
    - 本体は絶対パス（`/opt/homebrew/bin/gh`）で呼ぶ。PATHで探すとラッパー自身が呼ばれて無限ループになるため
    - repository内では`origin`、repository外では`owner/repository`形式の引数からAppを選ぶ
    - ownerを判定できない操作は、`GHTKN_APP`でAppを指定する
    - `GH_TOKEN`か`GITHUB_TOKEN`が設定されているときは、ghtknを経由せずにそのトークンを使う

## git

### 認証

- ローカルでのGitHubへのgit操作は、HTTPSとghtknで行う
    - トークンがシェルに出ないので、ghtknではこの方法がいちばん安全とされている
- remoteのURLは`https://github.com/...`にする
- `~/.gitconfig`のcredential helperに`ghtkn git-credential`を設定している
- 使うAppは、リポジトリのownerに合わせてghtknの`git_owner`で決める
    - Watson496：`Watson496/write`
    - WaTTson496：`WaTTson496/write`
    - 外部のOSS：公開リポジトリのfetchには認証が要らないので、設定しない

### commitの署名

- commitの署名は必須
- GitHub用のssh鍵で署名する
    - `gpg.format = ssh`
    - `user.signingkey = ~/.ssh/id_ed25519_github.pub`
    - `gpg.ssh.program = /Applications/1Password.app/Contents/MacOS/op-ssh-sign`
    - `commit.gpgsign = true`
- GitHubには同じ公開鍵をSigning keyとして登録している

### 除外設定

- グローバルの除外設定は`~/.config/git/ignore`に集約する

```
**/.claude/settings.local.json
.claude/worktrees/
.codex/worktrees/
_tmp
```

- `_tmp`は末尾に`/`を付けない
    - numbered slotの`_tmp`はシンボリックリンクで、`/`付きのパターンはディレクトリにしか一致しないため

## AWS

- 個人のAWS環境は、AWS OrganizationsとControl Towerで複数のaccountに分けて管理する
- Organization、OU、account、IAM Identity Centerのpermission set、Terraformの現在の構成と設定は[aws-infra](https://github.com/WaTTson496/aws-infra)を正本とする
- 継続的に使う用途はWorkload、短期間の検証はSandboxへ分ける
- 人のアクセスにはIAM Identity Centerの一時credentialを使い、長期access keyは使わない
- Terraformはローカルから実行する

### ログイン

- 個人のAWSには、IAM Identity Centerでログインする
    - 通常操作のprofileは`[sso-session wattson496-daily]`を参照する
    - Terraformや管理操作のprofileは`[sso-session wattson496-privileged]`を参照する
- 利用するprofileに応じて、対応するsessionへログインする

```sh
aws sso login --sso-session wattson496-daily
aws sso login --sso-session wattson496-privileged
```

### .aws/config

- `~/.aws/config`は通常のローカルファイルとして管理し、シンボリックリンクにしない
    - AWS CLIが実際に読む設定であり、マシン固有の状態を含むため
    - 長期credentialや秘密値は書かず、IAM Identity Centerのsession、account ID、permission set、regionだけを書く
- `~/.aws/config`には、`aws-infra`に記載された必要profileを設定する
- `~/.zshrc`の設定は次のとおり

```sh
export AWS_PROFILE=your-profile-name
export AWS_PAGER=""
```

## SSH

- `~/.ssh/config`は1ファイルのまま管理する
    - 分割すると、Hostのマッチ順がファイルをまたいで見通しにくくなる
    - 全体を読めば分かる状態を保つ

### .ssh/configの並び

- 上から次の順に並べている
- EC2のHost群
    - EC2にsshで入るときは、インスタンスごとにHostを作り、SSM経由で接続する
    - `HostName`にインスタンスIDを書く
    - `ProxyCommand`で、`AWS_PROFILE`を指定して`aws ssm start-session`を実行する
- `Host *`：全ホスト共通の設定
    - 秘密鍵は1Passwordで管理し、1Password SSH agentを`IdentityAgent`に指定する
    - `ForwardAgent`は有効にしない
        - 接続先から手元のssh-agentを使われないようにするため

```
Host <name>
  HostName i-xxxxxxxxxxxxxxxxx
  ProxyCommand sh -c "AWS_PROFILE=PowerUserAccessWithBilling-<アカウント> aws ssm start-session --target %h --document-name AWS-StartSSHSession"
```

## coding agent

### Codex

- 公式のインストーラーで入れた`~/.local/bin/codex`を使い、stableの最新版へ自動更新する
- 設定は`~/.codex/config.toml`に置く
- ChatGPTアカウントで認証し、認証情報はmacOSのKeychainだけに保存する（`cli_auth_credentials_store = "keyring"`）
- モデルとreasoning effortは設定せず、Codexの既定値を使う
- multi-agentはV2を有効にする
    - session内で同時に使えるthreadは30までにする（`agents.max_concurrent_threads_per_session = 30`）
    - V2には独立したdepthの上限がなく、`agents.max_depth`はV2では無視されるため設定しない
- `~/dev`と`~/Documents/MyDocuments`以下のprojectはtrustedとして扱う
    - projectのtrust設定は完全な絶対パスに対してだけ指定でき、`~/dev`を再帰的に指定することはできない
    - そのため、対象のprojectとworktreeを`projects."<absolute path>".trust_level = "trusted"`で個別に指定する
    - projectやworktreeを追加、移動したときは、`~/.codex/config.toml`の対象も更新する
- ファイルアクセスは次のようにする
    - `~/dev`と`~/Documents/MyDocuments`以下は読み書きを許可する
    - `$TMPDIR`と`/tmp`も読み書きを許可する
    - それ以外は既定で読み取りだけを許可する
    - Keychain、1Passwordのデータ、Claude Codeのruntime情報、ブラウザのprofile、VPNなど、Codexが直接読む必要のない機微な場所は読み取りも許可しない
    - `~/.ssh`、AWSのSSO/CLI cache、Docker設定はdenyせず、対応するCLIから間接的に利用する
    - CodexとClaude Codeの会話履歴、Codexのsessionとshell snapshot、iTermログは読み取りを許可する
    - 理想環境には`~/.codex/auth.json`と`~/.aws/credentials`を残さない。存在する間は読み取りを禁止する
    - `~/dev`と`~/Documents/MyDocuments`以外への書き込みが必要な場合は、追加の許可を求め、ユーザーが許可した場合だけ行う
- approval policyは`on-request`、reviewerはユーザーにする
- ネットワークアクセスは許可し、DockerのUnix socketも利用できるようにする
    - `[features]`で`network_proxy = true`を設定し、custom permission profileのnetwork設定を有効にする
    - `mode = "full"`を設定する
- CodexがAWSのcontrol-planeを調査するときは`~/.local/bin/aws-readonly`を使う
    - インフラ構成を確認する`list-*`、`describe-*`、安全な`get-*`などだけを許可する
    - 書き込み操作、秘密値、S3 object本文、DynamoDB item、ログ本文の読み取りは一括許可せず、必要なときに個別に承認する
    - command ruleでは`aws`全体ではなく、`aws-readonly`だけを許可する
- Betaのcustom permission profileを使い、旧式の`sandbox_mode`とは併用しない

#### Codexのstatusline

- `~/.codex/config.toml` の `[tui]` に次の設定を加える。`[tui]` がある場合は既存の節に `status_line` を追加する
- ターミナルで `codex` を起動すると、画面下部に作業ディレクトリ、Gitブランチ、モデル名とreasoning effort、コンテキスト使用率、スレッド名がこの順に表示される

```toml
[tui]
status_line = ["current-dir", "git-branch", "model-with-reasoning", "context-used", "thread-name"]
```

- 起動中に項目や順序を変更する場合は `/statusline` を開き、選択を確定すると設定が保存される
    - [Codex CLIの `/statusline`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#configure-footer-items-with-statusline)

#### iTerm2での完了・承認通知

- ターミナルで `codex` を起動し、作業の完了と操作の承認リクエストをiTerm2の通知に出す
- macOSの「システム設定 → 通知 → iTerm2」で「通知を許可」をオンにする
- iTerm2で使用するプロファイルの「Terminal → Notification Center alerts」を有効にする
- `~/.codex/config.toml` の `[tui]` に次の設定を加える
    - `[tui]` がある場合は既存の節に各キーを設定する
    - `agent-turn-complete` はターン完了の通知
    - `approval-requested` は操作の承認を求める通知
    - `osc9` を指定すると、Codexのターミナル画面が通知をiTerm2へ渡す
    - `always` を指定すると、Codexを表示しているときも通知を出す

```toml
[tui]
notifications = ["agent-turn-complete", "approval-requested"]
notification_method = "osc9"
notification_condition = "always"
```

- iTerm2の通知をクリックすると、通知を発行したタブに戻る
- Codexのターミナル画面は、goalが継続中と認識している間はターン完了通知を抑える
    - 承認リクエストはgoalの途中でも通知の対象
    - [Codex 0.173.0のターン完了時の通知処理](https://github.com/openai/codex/blob/rust-v0.173.0/codex-rs/tui/src/chatwidget/turn_runtime.rs#L225)
- 通知には `[tui]` の設定を使い、トップレベルの `notify` は設定しない
    - [Codexの通知設定](https://learn.chatgpt.com/docs/config-file/config-advanced#notify-vs-tuinotifications)

#### ~/.codex/AGENTS.md

- Codexの既定の挙動や設定で実現できない、常時適用する指示だけを書く
- 次の内容だけを書く

```md
同じディレクトリで作業中のものと競合する作業は、`<repo>/.codex/worktrees/<name>/`の一時worktreeで行う。競合するかは自分で判断してよいが、ユーザーの指示があればそちらを優先する。pushやPRの作成の前に、ブランチを作業内容を表す名前に付け直す。一時worktreeは、不要になったら放置せずに消す。

トークン、APIキー、パスワードなどの秘密値は、1Password参照や環境変数を介してコマンドに利用してよいが、値そのものを取得、表示しない。読み取った内容に秘密値が含まれていた場合は、値を表示せず、場所と種類をユーザーに報告する。

利用できる前提のツール、サービス、認証情報などでエラーが発生した場合は、別の手段で回避せずユーザーに報告する。
```

### Claude Code

- 公式のインストーラーで入れた`~/.local/bin/claude`を使う（自動で更新される）

#### Claude Codeのstatusline

- [him0/claude-code-statusline](https://github.com/him0/claude-code-statusline) を `npx` 経由で使う。Node.js 18以上と `npx` が必要
- `~/.claude/settings.json` のトップレベルに `statusLine` を追加する。プロンプトキャッシュの残り時間を更新するため、`refreshInterval` を60秒に設定する

```json
{
  "statusLine": {
    "type": "command",
    "command": "npx him0/claude-code-statusline --pr-title",
    "refreshInterval": 60
  }
}
```

- `claude` の画面下部にリポジトリ名または作業ディレクトリ、Gitブランチ、モデル名とeffort、コンテキスト使用量、トークン使用量、セッションの経過時間と費用などを表示する
- `--pr-title` を指定すると、現在のブランチにオープン中のPRがある場合にPRタイトルと番号を別の行に表示する。PR情報の取得には認証済みの `gh` が必要
    - [Claude Codeのstatusline設定](https://code.claude.com/docs/en/statusline)

#### Claude CodeのiTerm2通知

- macOSとiTerm2で通知を許可する箇所は、[Codexの通知設定](#iterm2での完了承認通知)と共通
- `~/.claude/hooks` を作り、次のスクリプトを `~/.claude/hooks/notify.sh` に保存する
- スクリプトは通知文をOSC 9に変換し、`terminalSequence` としてClaude Codeに返す
    - Claude Codeが対話セッションの端末に書き出した通知をiTerm2が表示する
    - iTerm2の通知をクリックすると、通知を発行したタブに戻る
    - [Claude Codeの端末通知フックの仕様](https://code.claude.com/docs/en/hooks#emit-terminal-notifications)

```bash
#!/bin/bash
input=$(cat)
jqr() { printf '%s' "$input" | jq -r "$1" 2>/dev/null; }

event=$(jqr '.hook_event_name // ""')
project=$(basename "$(jqr '.cwd // ""')")
title="Claude Code — ${project:-unknown}"
log="$HOME/.claude/hooks/notify.log"

# 配列と、配列を値に持つオブジェクトの両方から、実行中の項目を数える。
count_expr='
  def items: if type == "array" then .[]
             elif type == "object" then (.[] | if type == "array" then .[] else . end)
             else empty end;
  [ items | select((.status? // "") | test("^(completed|failed|killed|stopped|cancelled)$") | not) ] | length'

notify() {
  jq -nc --arg message "$title: $1" '
    ($message | gsub("[\\x00-\\x1f\\x7f-\\x9f]"; " ")) as $text
    | {terminalSequence: ("\u001b]9;" + $text + "\u001b\\")}'
}

case "$event" in
  Notification)
    notify "$(jqr '.message // "Input needed"')"
    ;;
  Stop)
    tasks=$(printf '%s' "$input" | jq "(.background_tasks // []) | $count_expr" 2>/dev/null || echo 0)
    crons=$(printf '%s' "$input" | jq "(.session_crons // []) | $count_expr" 2>/dev/null || echo 0)
    if [ "${tasks:-0}" -gt 0 ] || [ "${crons:-0}" -gt 0 ]; then
      decision="suppressed (tasks=$tasks crons=$crons)"
    else
      msg=$(jqr '.last_assistant_message // "" | gsub("\\s+"; " ") | .[0:80]')
      notify "${msg:-Task completed}"
      decision="notified"
    fi
    printf '%s Stop %s %s: %s\n' "$(date '+%F %T')" "$project" "$decision" \
      "$(jqr '{background_tasks, session_crons} | tostring' | cut -c1-500)" >> "$log"
    ;;
  StopFailure)
    err=$(jqr '[.error_type, .error_message] | map(select(. != null and . != "")) | join(": ")')
    notify "Stopped with error${err:+ — $err}"
    ;;
esac

exit 0
```

- `~/.claude/settings.json` に次のフックを設定する
    - 既存のファイルがある場合は、`hooks` の該当イベントに通知用の定義を加える
    - 同じ通知用の定義は各イベントに1つずつ置く
    - `Notification` は承認や入力を求める通知を対象にする
    - `Stop` はターンが完了したときに通知する
        - バックグラウンドタスクやセッション内の定期処理が残っている場合は通知を見送る
    - `StopFailure` はAPIエラーでターンが止まったときに通知する
    - `terminalSequence` を出力するフックは同期実行する

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt|elicitation_dialog|elicitation_url_dialog|agent_needs_input|quota_auto_resume_stale|quota_auto_resume_disabled",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/notify.sh\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/notify.sh\""
          }
        ]
      }
    ],
    "StopFailure": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/notify.sh\""
          }
        ]
      }
    ]
  }
}
```

## zshの履歴

- `HIST_IGNORE_SPACE`を有効にする
- 履歴に残したくないコマンドは、先頭に空白を入れて実行する
    - 例：機微情報を引数に書くコマンド

## iTerm2

### Alfredからの立ち上げ

- Alfredのworkflowを設定し、`it {query}`のキーワードと引数でiTerm2のウィンドウを開けるようにする
- 開くウィンドウは`Alfred`のプロファイルを使う
- `it`だけなら`~`、`it dev`なら`~/dev`、それ以外は`~/dev/Watson496/repositories/{query}`を開く
- `it nolog`は、ログを残さない`NoLog`のプロファイルで`~`を開く
- 行き先は、よく開くリポジトリや枠に合わせて`else if`を足す

```applescript
set q to "{query}"
set profileName to "Alfred"

if q is "" then
    set targetDir to "~"
else if q is "nolog" then
    set targetDir to "~"
    set profileName to "NoLog"
else if q is "dev" then
    set targetDir to "~/dev"
else
    set targetDir to "~/dev/Watson496/repositories/" & q
end if

tell application "iTerm2"
    create window with profile profileName
    tell current window
        tell current session
            write text "cd " & targetDir
        end tell
    end tell
end tell

tell application "System Events"
    tell process "iTerm2"
        set frontmost to true
    end tell
end tell
```

### ログ

- iTermのセッションのログを`~/dev/iterm2/logs/`に保存している
    - `NoLog`以外の全プロファイルで、Profiles > Session の自動ログ保存を有効にし、保存先をこのディレクトリにする
- ログに残したくない作業は、`NoLog`のプロファイルで開いたタブで行う
    - `NoLog`は、`Default`を複製し、自動ログ保存を無効にしたプロファイル
    - 例：機微情報が画面に出る作業
- 30日より古いログは、cronで毎日12時にゴミ箱に移す
    - 機微情報が残り続けないようにするため
    - ゴミ箱は定期的に空にする

```
0 12 * * * find ~/dev/iterm2/logs/ -type f -mtime +30 -exec /usr/bin/trash {} +
```
