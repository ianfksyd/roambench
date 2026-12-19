# RoamBench

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

> 長時間走る AI agent の作業を、どこからでも開始・監視・復帰できる軽量ワークベンチ。

RoamBench は、複数の AI coding agent を長時間タスクで並行運用する開発者向けのセルフホスト型ワークベンチです。terminal セッションを生かし続け、どの端末からでも再接続でき、重いブラウザ IDE を持ち出さなくても最低限のファイル操作ができます。v0.6.0 からは、その terminal の上に agent タスクを実行・レビューする実験的なタスクボードも備わっています。

## 解決する課題

Codex、Claude Code、OpenCode、Kimi-CLI などの terminal-first ツールをリモートマシンで動かしていると、こういう問題が繰り返し起きます:

- ノート PC を閉じたり端末を変えるとセッションが切れる
- 複数 agent を同時に走らせると追跡しきれない
- 数時間〜数日に及ぶ長時間タスクは、状態を失わずに再接続できる必要がある
- スマホから出力確認、ファイル閲覧、軽い修正をしたい

RoamBench は `tmux` の上に薄い web レイヤーを乗せることで、すべてを生きたまま・アクセス可能な状態に保ちます。

## SSH やブラウザ IDE ではなく、なぜ RoamBench か

RoamBench は意図的に狭い製品です。リモート作業で価値が高い部分だけを残し、フルブラウザ IDE にはしません。

| やりたいこと | SSH | VS Code Remote / ブラウザ IDE | RoamBench |
| --- | --- | --- | --- |
| 長時間セッションにスマホから戻る | 手間が多い | できるが重い | ここが主目的 |
| `tmux` ベースの復帰を楽にする | 手作業 | 主眼ではない | 組み込み |
| `2 / 4` ペインで agent / CLI ワークフローを回す | 手動セットアップ | IDE 寄り | 組み込み |
| terminal の横でファイルを見て軽く直す | 別ツールが必要 | できるがオーバーヘッドあり | 組み込み |
| 単一ユーザーのセルフホストを軽く保つ | できる | たいてい重い | できる |

マルチユーザー基盤ではありません。大きな編集のためにローカルエディタを置き換えるつもりもありません。モバイルでも扱いやすいように、速さと小ささを優先しています。

## スクリーンショット

長時間タスクや agent を並べる `4` terminal workspace:

![RoamBench workspace screenshot](docs/screenshot-main.png)

同じ workspace へモバイルから再接続:

![RoamBench mobile screenshot](docs/screenshot-mobile.jpg)

## 現在の機能

### Terminal とセッション管理

- `password` または `pam` の単一ユーザー認証、IP 許可リスト対応
- `tmux` が使える環境では、ページ更新・再接続・サーバー再起動後もセッションを復元
- terminal メタデータをディスクに永続化（ストレージ上限あり）
- `1 / 2 / 4` レイアウトに加えて 3 列・4 列レイアウトの workspace タブ、ブラウザ間同期
- cgroup v2 の准入チェックと、terminal ごとのメモリ・swap・PID・CPU・I/O 制限(任意)
- `[server].host` にカンマ区切りで複数のアドレスを指定可能
- サーバーの shell から `roambench ls` / `roambench attach <name>`

### ファイルワークスペース

- ディレクトリ一覧（ソート、隠しファイル切替、パンくずナビ、フィルタ）
- テキスト編集（下書き復元、find / replace、go-to-line、行番号）
- 新規ファイル / フォルダ、名前を付けて保存、リネーム / 移動、コピー、アップロード、ダウンロード、削除
- 画像・音声・動画のプレビュー
- ファイルブラウザとフォルダ選択の参照ルートを設定可能(`[filesystem] roots`)

### Agent ワークフロー

- Codex、Claude Code、Kimi-CLI、OpenCode など複数の terminal-first ツールを並行運用
- `openclaw` のようなツールを重い IDE なしで扱える
- 別端末やスマホから長時間 agent セッションに復帰
- スクリプト、データジョブ、長時間 CLI タスクの進行監視
- Telegram 通知と、返信によるコマンド送信(polling / webhook)

### タスクボードと agent の監視(実験的)

- タスクボード: プロジェクトとタスクの状態、実行依存、タイムライン表示、自動配置のフロー表示
- ローカルタスク worker(`roambench-worker`)が、領取したタスクを web UI から見える terminal で実行
- 実行と受け入れを分けて記録: 受け入れコマンドが通って初めてタスクは受け入れ済みになる
- タスクパネルで進捗カードを確認し、agent の質問に回答
- terminal レビューハンドオフ: ある agent terminal の出力を別の terminal に貼り付けて送信すると、出典へのリンクを持つタスクカードが作られる
- プロジェクトごとに 1 つの共有メモリを全 agent が共用
- セットアップウィザード: インストール済みの agent CLI を 1 つのモデルアクセスポイントに向ける

### その他

- 軽量・低オーバーヘッド設計
- ヘッダーにリアルタイムメモリ表示
- 英語・簡体字中国語・日本語の UI 切り替え

## タスクボードと agent の監視(実験的)

v0.6.0 から、RoamBench は terminal ワークベンチの上にプロジェクト制御レイヤーを持っています。これは実験的な機能で、データモデルと HTTP API はまだ変わる可能性があります。

- **タスクボード**: 状態と実行依存を持つプロジェクトとタスク、タイムライン表示、タスクを自動配置し実行依存とレビュー参照を別々の線で示すフロー表示
- **ローカルタスク worker**: `roambench-worker` がディスパッチ可能なタスクを領取し、web UI から見える terminal で 1 件ずつ実行します
- **実行は受け入れではない**: 受け入れコマンドが通って初めてタスクは受け入れ済みになります。コマンドがないタスクは「実行済み・未検証」で終わります
- **質問と進捗**: agent は `roambench-agent` から進捗を報告し質問します。タスクパネルか別のサインイン済みブラウザから回答できます
- **terminal レビューハンドオフ**: ある agent terminal から出力をコピーし、別の terminal に貼り付けます。送信した時点で RoamBench がタスクカードを作り、出典へのリンクを保持します
- **共有プロジェクトメモリ**: プロジェクトごとに 1 つの正規ドキュメントを全 agent が読み書きし、`CLAUDE.md` / `AGENTS.md` にポインタブロックを置きます
- **セットアップウィザード**: インストール済みの agent CLI を 1 つのモデルアクセスポイントに向けます。CLI ごとにアダプタを持ち、変更前にバックアップします

セットアップは [Agent integrations](docs/agent-integrations/README.md)、設計の議論は [`docs/project-control-discussions/`](docs/project-control-discussions/) を参照してください。

### 既知の制限

- 同じプロジェクトのタスクはプロジェクトディレクトリを共有します。RoamBench はタスクごとに git worktree を作る代わりに、プロジェクトごとに書き込みタスクを 1 件ずつ実行します(レビュータスクは並行できます)。
- worker の無人実行は Claude CLI のプロトコル(`claude --print --output-format stream-json`)にのみ対応しています。他の agent は対話的な terminal や terminal ハンドオフでは使えますが、worker の executor にはなれません。
- コードレビューは変更ファイル数と diff の概要のみを表示します。行単位の diff やインラインコメントはまだありません。
- RoamBench は単一ユーザー専用です。ロール、複数ユーザーアカウント、SSO はありません。
- `roambench-agent status` は、依存していた「現在のタスク」取得 API の削除に伴い動作しません。`roambench-agent artifact` と `checkpoint` には明示的な `--task` が必要です。
- スマホでは web UI を使います。ブラウザ外の通知には任意の Telegram 連携が必要です。

### ロードマップ

- タスクごとの git worktree により、同じリポジトリの書き込みタスクを並行実行
- エージェントにコメントを送り返せる行単位の diff レビュー
- 派生タスクのコードの明示的なマージと競合の表示
- 1 つのインターフェースでのローカル / リモート runtime の管理

## 必要環境

- Go `1.22+`
- `tmux` 推奨（terminal セッションの永続化に必要）
- Linux またはPTY対応の Unix 系 OS

公式 `v0.6.0` Linux release バイナリは Go `1.27.5` でビルドしています。

`tmux` がなくても動きますが、セッション永続化の信頼性が下がります。

## GitHub Releases からインストール

最新の release アーカイブはここからダウンロードできます:

- [github.com/ianfksyd/roambench/releases/latest](https://github.com/ianfksyd/roambench/releases/latest)

Linux release アーカイブの内容:

- `roambench`
- `roambench-worker`
- `roambench-agent`
- `README.md`
- `LICENSE`
- `roambench.example.toml`
- `roambench.quickstart.toml`
- `roambench.service`

`curl`、`jq`、`sha256sum`、`tar` がある Linux ホストではインストールスクリプトが使えます:

```bash
curl -fsSL https://raw.githubusercontent.com/ianfksyd/roambench/main/scripts/install-roambench.sh | bash -s -- latest "$HOME/.local/bin"
```

その後、信頼できるローカル / LAN 向けの quickstart 設定で起動します:

```bash
APP_BIN="$HOME/.local/bin/roambench"
curl -fsSLo roambench.toml https://raw.githubusercontent.com/ianfksyd/roambench/main/configs/roambench.quickstart.toml
"$APP_BIN" --password-hash
export ROAMBENCH_USER="$(whoami)"
export ROAMBENCH_PASSWORD_HASH='<生成されたハッシュ>'
"$APP_BIN" --config roambench.toml
```

ブラウザで設定したサーバーアドレスを開いてください。quickstart 設定は安全でない HTTP を有効にし IP フィルタを無効にするため、信頼できるローカルネットワークでのみ使ってください。

### ローカルタスク worker(任意)

タスクボードがタスクを自分で実行するには worker が必要です。インストールスクリプトは `roambench-worker` と `roambench-agent` を `roambench` の隣に置きます。worker にサーバーアドレスと agent トークンを渡して起動します:

```bash
export ROAMBENCH_URL=http://127.0.0.1:3000
export ROAMBENCH_TOKEN=<agent-token>
"$HOME/.local/bin/roambench-worker"
```

agent トークンは、サインイン済みのブラウザセッションから `POST /api/project-control/agent-token` を呼び出して取得します。セットアップ手順と executor のオプションは [Agent integrations](docs/agent-integrations/README.md) を参照してください。

## Quick Start

ソースからビルドする最短の経路です。インストールスクリプトで導入済みの場合は、最初の 2 行は不要です。

```bash
make build
cp configs/roambench.quickstart.toml roambench.toml
APP_BIN=<path-to-binary>         # e.g. ./roambench
APP_CONFIG=<path-to-config-file>  # e.g. ./roambench.toml
"$APP_BIN" --password-hash
export ROAMBENCH_USER="$(whoami)"
export ROAMBENCH_PASSWORD_HASH='<生成されたハッシュ>'
APP_CONFIG=${APP_CONFIG:-roambench.toml}
"$APP_BIN" --config "$APP_CONFIG"
```

この quickstart はローカル / LAN 向けの最短経路です。`allow_all_ips = true` と `allow_insecure_http = true` を使うため、安全な公開運用には英語版 README のフルセットアップと [Deployment Hardening](docs/deployment-hardening.md) を参照してください。

## 完全セットアップ

1. バイナリをビルド:

   ```bash
   make build
   ```

2. 設定例をコピー:

   ```bash
   cp configs/roambench.example.toml roambench.toml
   ```

3. バイナリと設定ファイルをセット:

   ```bash
   APP_BIN=<path-to-binary>         # e.g. ./roambench
   APP_CONFIG=${APP_CONFIG:-roambench.toml}
   ```

4. `roambench.toml` を編集:

   - `[auth].single_user` を現在 `$APP_BIN` を実行している Unix ユーザーに設定
   - `[server].allowed_ips` を設定、または信頼できるテスト環境のみ `allow_all_ips = true`
   - terminal 永続化設定を確認

5. パスワードハッシュを生成:

   ```bash
   "$APP_BIN" --password-hash
   ```

6. 生成されたハッシュを `roambench.toml` の `password_hash` に記入

7. RoamBench を起動:

   ```bash
   "$APP_BIN" --config "$APP_CONFIG"
   ```

8. ブラウザでサーバーを開く

## ビルドと実行

```bash
make build
make run
go test ./...
```

PAM ビルド:

```bash
make build-pam
```

## セキュリティ

- 単一ユーザー専用
- デフォルトで IP 許可リストを有効に
- loopback 以外では `allow_insecure_http = true` を明示しない限り TLS を要求

## プロジェクト構成

- [cmd/roambench](cmd/roambench) - CLI エントリポイント
- [cmd/roambench-worker](cmd/roambench-worker) - ローカルタスク worker
- [cmd/roambench-agent](cmd/roambench-agent) - agent 側 CLI(領取、メモリ、質問、設定)
- [internal/auth](internal/auth) - 認証とセッション
- [internal/server](internal/server) - HTTP サーバーと API
- [internal/terminal](internal/terminal) - terminal セッション管理
- [internal/filebrowser](internal/filebrowser) - ファイルブラウザバックエンド
- [internal/controlplane](internal/controlplane) - タスク・質問・進捗の SQLite ストア
- [internal/localruntime](internal/localruntime) - 無人実行 executor のアダプタ
- [internal/agentcfg](internal/agentcfg) - CLI ごとの設定アダプタ
- [internal/agentmem](internal/agentmem) - 共有メモリのポインタ
- [internal/agentprobe](internal/agentprobe) - インストール済み agent の検出
- [internal/gitstatus](internal/gitstatus) - git 状態と変更の概要
- [internal/telegram](internal/telegram) - Telegram 通知
- [web](web) - 埋め込みフロントエンド

## その他

- [Roadmap](docs/roadmap.md)
- [Configuration Guide](docs/configuration.md)
- [Authentication Guide](docs/authentication.md)
- [Deployment Hardening](docs/deployment-hardening.md)
- [All Documentation](docs/README.md)
- [Contributing](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

## 現在のステータス

RoamBench は単一ユーザーのセルフホスト運用にすでに使えます。特に terminal-first のコーディング、agent の監視、軽量なリモート介入に向いています。v0.6.0 からは、実験的なプロジェクト制御レイヤー(タスクボード、ローカルタスク worker、共有プロジェクトメモリ、terminal レビューハンドオフ)も備わっています。terminal は、タスクにあなたが必要なときに引き継ぐ場所のままです。
