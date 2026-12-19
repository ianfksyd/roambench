# RoamBench

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

> 启动、监控、恢复长时间运行的 AI agent 工作，随时随地接回。

RoamBench 是一个面向开发者的自托管工作台，适合同时运行多个 AI coding agent 处理长时间任务。它保住你的 terminal 会话、支持从任何设备重连，并提供刚好够用的文件工具，让你不用拖进一个完整浏览器 IDE 也能保持高效。从 v0.6.0 起，它还在终端之上加了一层实验性的任务看板，用来运行和审查 agent 任务。

## 它解决什么问题

当你在远程机器上运行 Codex、Claude Code、OpenCode、Kimi-CLI 或类似的 terminal-first 工具时，你会反复遇到这些问题：

- 合上笔记本或换设备，会话就断了
- 多个 agent 并行跑的时候很难追踪
- 持续几小时甚至几天的长任务需要随时能重连且不丢状态
- 需要在手机上看输出、查文件、做小修改

RoamBench 用一个轻量 web 层包住 `tmux`，让一切保持活着且可访问。

## 为什么不是 SSH，也不是浏览器 IDE

RoamBench 的边界是刻意收窄的：它只保留远程工作里最值钱的那一层，不试图变成一个完整浏览器 IDE。

| 需求 | SSH | VS Code Remote / 浏览器 IDE | RoamBench |
| --- | --- | --- | --- |
| 用手机接回同一个长时间运行的会话 | 别扭 | 能做，但太重 | 就是为这个场景做的 |
| 让 `tmux` 会话恢复更省心 | 手工拼 | 不是重点 | 内建 |
| 跑 `2 / 4` 分屏的 agent / CLI 工作流 | 手工管理 | 更偏 IDE | 内建 |
| 在 terminal 旁边看文件并做小修改 | 要额外工具 | 能做，但开销更大 | 内建 |
| 单用户自托管且保持低开销 | 可以 | 通常更重 | 可以 |

它不是多用户平台，也不打算替代你本地的完整编辑器去做重度开发。它刻意保持有取舍的产品边界，这样 UI 才能持续保持轻、快、并且在手机上也能用。

## 截图

桌面端 `4` 个 terminal 的长任务 / agent 工作区：

![RoamBench screenshot](docs/screenshot-main.png)

移动端重连到同一个 workspace：

![RoamBench mobile screenshot](docs/screenshot-mobile.jpg)

## 当前能力

### Terminal 与会话管理

- 支持 `password` 或 `pam` 的单用户认证，支持 IP 白名单
- 在启用 `tmux` 时，终端会话可在刷新页面、重新连接和服务重启后恢复
- 终端元数据落盘，并支持总存储上限
- 支持 `1 / 2 / 4` 布局以及三列、四列布局的多窗格 workspace 标签，跨浏览器同步
- terminal 在不同 workspace 中不会重复分配
- 可选的 cgroup v2 准入检查，以及每个 terminal 的内存、swap、PID、CPU 和 I/O 限制
- `[server].host` 支持逗号分隔的多个地址，一个实例可以同时监听回环地址和 tailnet 地址
- 在服务器 shell 里可以用 `roambench ls` 和 `roambench attach <名称>`

### 文件工作区

- 浏览目录，支持排序、隐藏文件切换、面包屑导航和当前目录筛选
- 编辑文本文件，支持草稿恢复、查找替换、跳转到行和可选行号
- 新建文件 / 文件夹、另存为、重命名 / 移动、复制、上传、下载、删除
- 在内置 viewer 中查看图片、音频和视频
- 可配置的浏览根目录（`[filesystem] roots`），用于文件浏览器和目录选择器

### Agent 工作流

- 适合长期挂起多个 terminal-first 工具，例如 Codex、Claude Code、Kimi-CLI、OpenCode 等
- 通过 terminal 直接操作 `openclaw` 等工具，而不是先打开一个重型 IDE
- 在别的设备上接回长时间运行的 agent 会话，手机也行
- 远程看脚本、数据任务和长时间 CLI 工作的进度
- Telegram 通知，并可以通过回复向对应终端发送命令（polling 或 webhook）

### 任务看板与 agent 监督（实验性）

- 任务看板：项目、任务、执行依赖、时间轴视图，以及自动排布的流程视图
- 本地任务 worker（`roambench-worker`）在网页可见的终端里执行领取到的任务
- 执行和验收分开记录：只有验收命令通过，任务才算验收通过
- 在任务面板里看进展卡、回答 agent 的提问
- 终端交接：把一个 agent 终端里的输出粘贴到另一个终端并提交，会建一张带来源链接的任务卡
- 每个项目一份共享记忆，所有 agent 共用
- 接入向导：把已装的 agent CLI 指向同一个模型接入点

### 其他

- 整体轻量、低开销，在普通自托管机器上也能保持较快响应
- 顶部实时显示内存指标
- 界面支持英文、简体中文、日文

## 任务看板与 agent 监督（实验性）

从 v0.6.0 起，RoamBench 在终端工作台之上多了一层项目控制层。它是实验性的：数据模型和 HTTP API 都还可能变。

- **任务看板**：项目和任务带状态和执行依赖，有时间轴视图；流程视图自动排布任务，并用不同的连线区分执行依赖和审查引用
- **本地任务 worker**：`roambench-worker` 领取可以派发的任务，每个任务在一个网页里能看到的终端中执行
- **执行完成不等于验收通过**：只有验收命令通过，任务才标记为验收通过；没有验收命令的任务以“已执行、未验证”结束
- **提问与进展**：agent 通过 `roambench-agent` 上报进展、提出问题；你在任务面板或另一个已登录的浏览器里回答
- **终端交接**：从一个 agent 终端复制输出，粘贴到另一个终端。提交时 RoamBench 会建一张任务卡，并保留指向来源的链接
- **共享项目记忆**：每个项目一份 canonical 文档，所有 agent 都读写它，并在 `CLAUDE.md` / `AGENTS.md` 里放入指针块
- **接入向导**：把已装的 agent CLI 指向同一个模型接入点，每个 CLI 一个适配器，改动前先备份

配置步骤见 [Agent 接入文档](docs/agent-integrations/README.md)，设计讨论见 [`docs/project-control-discussions/`](docs/project-control-discussions/)。

### 已知限制

- 同一个项目的任务共用项目目录。RoamBench 让每个项目同时只跑一个写任务（审查任务可以并行），还没有做到每个任务一个 git worktree。
- worker 的无人值守执行器只支持 Claude CLI 协议（`claude --print --output-format stream-json`）。其他 agent 可以在交互终端里使用，也可以走终端交接，但不能作为 worker 的执行器。
- 代码审查只显示变更文件数和 diff 摘要，还没有逐行 diff 和行内批注。
- RoamBench 只支持单用户，没有角色、多用户账号或 SSO。
- `roambench-agent status` 不能用了，因为它依赖的"当前任务"查询接口已经移除。`roambench-agent artifact` 和 `checkpoint` 需要显式传 `--task`。
- 手机上用的是网页界面。浏览器之外的通知需要可选的 Telegram 集成。

### 路线图

- 每个任务一个 git worktree，让同一仓库的写任务可以并行
- 逐行 diff 审查，批注可以发回给 agent
- 对派生任务的代码做显式合并，并显示冲突
- 在一个界面里管理本地和远程 runtime

## 环境要求

- Go `1.22+`
- 推荐安装 `tmux`，这样 terminal 会话可以持久化
- Linux 或其他支持 PTY 的类 Unix 系统

官方 `v0.6.0` Linux release 二进制是用 Go `1.27.5` 构建的。

没有 `tmux` 也能运行，但 terminal 会话持久化能力会弱很多。

## 从 Release 安装

从下面的地址下载最新的 release 压缩包：

- [github.com/ianfksyd/roambench/releases/latest](https://github.com/ianfksyd/roambench/releases/latest)

Linux release 压缩包里包含：

- `roambench`
- `roambench-worker`
- `roambench-agent`
- `README.md`
- `LICENSE`
- `roambench.example.toml`
- `roambench.quickstart.toml`
- `roambench.service`

在装有 `curl`、`jq`、`sha256sum` 和 `tar` 的 Linux 主机上，可以用安装脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/ianfksyd/roambench/main/scripts/install-roambench.sh | bash -s -- latest "$HOME/.local/bin"
```

然后用可信本地 / 局域网的快速配置启动：

```bash
APP_BIN="$HOME/.local/bin/roambench"
curl -fsSLo roambench.toml https://raw.githubusercontent.com/ianfksyd/roambench/main/configs/roambench.quickstart.toml
"$APP_BIN" --password-hash
export ROAMBENCH_USER="$(whoami)"
export ROAMBENCH_PASSWORD_HASH='<填入刚生成的 hash>'
"$APP_BIN" --config roambench.toml
```

在浏览器里打开配置里的服务地址。快速配置会开启不安全的 HTTP 并关闭 IP 过滤，只适合可信的本地或局域网环境。

### 本地任务 worker（可选）

任务看板需要一个 worker 才能自己执行任务。安装脚本会把 `roambench-worker` 和 `roambench-agent` 放在 `roambench` 旁边。给 worker 服务地址和 agent token，然后启动：

```bash
export ROAMBENCH_URL=http://127.0.0.1:3000
export ROAMBENCH_TOKEN=<agent-token>
"$HOME/.local/bin/roambench-worker"
```

agent token 需要在已登录的浏览器会话里调用 `POST /api/project-control/agent-token` 获取。配置步骤和执行器选项见 [Agent 接入文档](docs/agent-integrations/README.md)。

## 快速试用

这是从源码构建的最快的本地 / 局域网试用路径。已经用安装脚本装好二进制的，可以跳过前两步：

```bash
make build
cp configs/roambench.quickstart.toml roambench.toml
APP_BIN=<path-to-binary>         # e.g. ./roambench
APP_CONFIG=<path-to-config-file>  # e.g. ./roambench.toml
"$APP_BIN" --password-hash
export ROAMBENCH_USER="$(whoami)"
export ROAMBENCH_PASSWORD_HASH='<填入刚生成的 hash>'
APP_CONFIG=${APP_CONFIG:-roambench.toml}
"$APP_BIN" --config "$APP_CONFIG"
```

说明：

- 这条路径优先追求"几分钟跑起来"，不是安全加固版
- `configs/roambench.quickstart.toml` 会开启不安全 HTTP，并关闭 IP 白名单
- 只适合可信的本地或局域网环境
- 如果你要正式部署，按下面的完整配置流程来

## 完整配置

1. 构建二进制：

   ```bash
   make build
   ```

2. 复制示例配置：

   ```bash
   cp configs/roambench.example.toml roambench.toml
   ```

3. 导出你本地启动时使用的二进制和配置：

   ```bash
   APP_BIN=<path-to-binary>         # e.g. ./roambench
   APP_CONFIG=${APP_CONFIG:-roambench.toml}
   ```

4. 编辑 `roambench.toml`：

   - 把 `[auth].single_user` 改成当前通过 `$APP_BIN` 启动服务的 Unix 用户
   - 设置 `[server].allowed_ips`，或者只在可信测试环境下启用 `allow_all_ips = true`
   - 检查 terminal 持久化相关配置

5. 生成密码哈希：

   ```bash
   "$APP_BIN" --password-hash
   ```

6. 把生成出来的哈希填入 `roambench.toml` 的 `password_hash`

7. 启动 RoamBench：

   ```bash
   "$APP_BIN" --config "$APP_CONFIG"
   ```

8. 在浏览器中打开服务地址

## 构建与运行

```bash
make build
make run
go test ./...
```

PAM 构建：

```bash
make build-pam
```

## 升级说明

- 前端资源是内嵌进 Go 二进制里的
- 修改 [web](web) 下的前端文件后，需要重新构建并重启 RoamBench 服务
- 如果当前不是 `tmux` 模式，重启 RoamBench 服务可能会中断正在运行的 shell 和任务

## 配置

RoamBench 当前默认按这个顺序查找配置文件：

1. `./roambench.toml`
2. `~/.config/roambench/roambench.toml`
3. `/etc/roambench/roambench.toml`

也可以显式指定：

```bash
APP_BIN=<path-to-binary> # e.g. ./roambench
"$APP_BIN" --config /path/to/roambench.toml
```

常用 CLI 参数：

- `--config`：指定配置文件路径
- `--host`：覆盖配置文件中的 host
- `--port`：覆盖配置文件中的 port
- `--password-hash`：从标准输入生成 `bcrypt` 哈希并退出

## Terminal 持久化

当系统中存在 `tmux` 时，RoamBench 会优先使用它作为 terminal 后端。

- terminal 元数据会写入磁盘
- 空闲 session 会按 `terminal.idle_timeout` 自动清理
- 元数据总量会受 `terminal.persist_max_bytes` 限制
- 默认存储目录是 `~/.local/state/roambench/terminals`

没有 `tmux` 时，RoamBench 仍可运行，但服务重启时对正在运行任务的保护会明显变弱。

## Workspaces

前端支持带 `1 / 2 / 4` 布局，以及三列、四列布局的 workspace 标签。

- 每个 workspace 都可以重命名
- 每个 workspace 都可以有不同布局
- 每个 terminal 在所有 workspace 中只会出现一次
- workspace 状态会按当前 RoamBench 用户持久化到服务端
- 浏览器里仍保留本地缓存副本，作为回退

## 安全说明

- RoamBench 只支持单用户模式
- 默认部署建议保持 IP 白名单开启
- 非 loopback 地址下，除非显式设置 `allow_insecure_http = true`，否则 RoamBench 会要求 TLS

## 项目结构

- [cmd/roambench](cmd/roambench) - CLI 入口
- [cmd/roambench-worker](cmd/roambench-worker) - 本地任务 worker
- [cmd/roambench-agent](cmd/roambench-agent) - agent 侧 CLI（领取、记忆、提问、配置）
- [internal/auth](internal/auth) - 认证与会话
- [internal/server](internal/server) - HTTP 服务与 API
- [internal/terminal](internal/terminal) - terminal 会话管理
- [internal/filebrowser](internal/filebrowser) - 文件浏览器后端
- [internal/controlplane](internal/controlplane) - 任务、问答和进展的 SQLite 存储
- [internal/localruntime](internal/localruntime) - 无人值守执行器适配
- [internal/agentcfg](internal/agentcfg) - 各 CLI 的配置适配器
- [internal/agentmem](internal/agentmem) - 共享记忆指针
- [internal/agentprobe](internal/agentprobe) - 已安装 agent 的检测
- [internal/gitstatus](internal/gitstatus) - git 状态与变更摘要
- [internal/telegram](internal/telegram) - Telegram 通知
- [web](web) - 内嵌前端资源

## 更多

- [Roadmap](docs/roadmap.md)
- [Configuration Guide](docs/configuration.md)
- [Authentication Guide](docs/authentication.md)
- [Deployment Hardening](docs/deployment-hardening.md)
- [All Documentation](docs/README.md)
- [Contributing](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

## 当前状态

RoamBench 已经适合单用户自托管场景使用，尤其适合 terminal 优先的编码、agent 协作和轻量远程接管。从 v0.6.0 起，它还带一层实验性的项目控制层：任务看板、本地任务 worker、共享项目记忆和终端交接。终端仍然是任务需要你时接管的地方。
