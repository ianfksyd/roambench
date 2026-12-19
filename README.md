# RoamBench

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/branding/roambench-lockup-dark.svg">
    <img src="docs/branding/roambench-lockup.svg" alt="RoamBench lockup" width="720">
  </picture>
</p>

> A small self-hosted web workbench for long-running terminal and AI coding sessions.

RoamBench sits between SSH and a full browser IDE. It gives you persistent `tmux`-backed terminals, `1 / 2 / 4` pane workspaces, lightweight file tools, and a browser UI you can reopen from a laptop or phone. Since v0.6.0 it also has an experimental task board that runs and reviews agent tasks on top of those terminals.

It is built for developers who run terminal-first tools such as Codex, Claude Code, OpenCode, Kimi-CLI, or ordinary long-running scripts on a remote machine and want to supervise them without keeping one laptop open all day.

## What You Get

- Keep terminal sessions alive with `tmux`, even when the browser disconnects.
- Reopen the same split terminal workspace from another browser or device.
- Run multiple CLI agents side by side without turning your server into a full IDE host.
- Put agent work on a task board: dispatch tasks, follow progress, answer questions, and keep the link between a review and the output it came from (experimental).
- Inspect files, preview documents/images, and make small edits next to the terminal.
- Stay single-user and self-hosted, with password or PAM auth plus optional IP allowlisting.

## Who It Is For

RoamBench is useful if you already live in terminals and want a small remote control surface for long-running work.

It is not trying to replace VS Code, Cursor, or a full cloud IDE. It is also not a multi-user team platform. The product boundary is intentionally narrow: persistent terminals, split workspaces, file access, and enough project control to keep agent work observable.

## Why Not SSH Or A Browser IDE

RoamBench is deliberately narrow: it keeps the highest-value pieces of remote work without trying to become a full browser IDE.

| Need | SSH | VS Code Remote / Browser IDE | RoamBench |
| --- | --- | --- | --- |
| Reconnect to a long-running agent session from a phone | awkward | possible, but heavy | built for it |
| Keep `tmux`-backed session recovery easy | manual | not the focus | built-in |
| Run `2 / 4`-pane CLI workflows for coding agents | manual setup | IDE-first | built-in |
| Inspect files and make small edits next to terminals | extra tools | yes, with more overhead | built-in |
| Stay single-user and lightweight on a self-hosted box | yes | usually heavier | yes |

It is not a multi-user platform. It is not trying to replace your full local editor for large edits. It stays opinionated so the UI can remain fast, small, and usable on mobile.

## Screenshots

Desktop workspace with `4` terminals for long-running agent and CLI tasks:

![RoamBench workspace screenshot](docs/screenshot-main.png)

Mobile reconnect to the same workspace:

![RoamBench mobile screenshot](docs/screenshot-mobile.jpg)

## Install From GitHub Releases

Download the latest release archive from:

- [github.com/ianfksyd/roambench/releases/latest](https://github.com/ianfksyd/roambench/releases/latest)

The Linux release archives include:

- `roambench`
- `roambench-worker`
- `roambench-agent`
- `README.md`
- `LICENSE`
- `roambench.example.toml`
- `roambench.quickstart.toml`
- `roambench.service`

Installer script for Linux hosts with `curl`, `jq`, `sha256sum`, and `tar`:

```bash
curl -fsSL https://raw.githubusercontent.com/ianfksyd/roambench/main/scripts/install-roambench.sh | bash -s -- latest "$HOME/.local/bin"
```

Then start with the trusted local/LAN quickstart:

```bash
APP_BIN="$HOME/.local/bin/roambench"
curl -fsSLo roambench.toml https://raw.githubusercontent.com/ianfksyd/roambench/main/configs/roambench.quickstart.toml
"$APP_BIN" --password-hash
export ROAMBENCH_USER="$(whoami)"
export ROAMBENCH_PASSWORD_HASH='<paste the generated hash>'
"$APP_BIN" --config roambench.toml
```

Open the configured server address in your browser.

Quickstart notes:

- `roambench.quickstart.toml` is optimized for getting a local/LAN demo running quickly.
- It enables insecure HTTP and disables IP filtering.
- For anything exposed beyond a trusted network, use the full setup and deployment hardening docs.

### Local task worker (optional)

The task board needs a worker to run tasks on its own. The installer puts `roambench-worker` and `roambench-agent` next to `roambench`. Give the worker the server address and an agent token, then start it:

```bash
export ROAMBENCH_URL=http://127.0.0.1:3000
export ROAMBENCH_TOKEN=<agent-token>
"$HOME/.local/bin/roambench-worker"
```

The agent token comes from `POST /api/project-control/agent-token` in a signed-in browser session. See [Agent integrations](docs/agent-integrations/README.md) for the setup steps and the executor options.

## Current Capabilities

### Terminal & Session Management

- single-user authentication with `password` or `pam`, plus IP allowlist
- terminal session persistence across page reloads, reconnects, and server restarts when `tmux` is available
- disk-backed terminal metadata with a configurable storage cap
- multi-pane workspace tabs with `1 / 2 / 4` grid layouts plus three-column and four-column layouts, with cross-browser sync
- unique terminal assignment across workspaces
- visible right-side scrollbar in each terminal pane
- optional cgroup v2 admission checks and per-terminal memory, swap, PID, CPU, and I/O controls
- one instance listening on several addresses at once (`[server].host` accepts a comma-separated list)
- `roambench ls` and `roambench attach <name>` from a shell on the server

### File Workspace

- directory listing with sorting, hidden-file toggle, breadcrumb navigation, and current-directory filtering
- text file editing with draft recovery, find / replace, go-to-line, and optional line numbers
- `New File`, `New Folder`, `Save As`, rename / move, copy, upload, download, delete
- image, audio, and video preview in the built-in viewer
- configurable browse roots (`[filesystem] roots`) for the file browser and the folder picker

### Agent Workflows

- well suited for keeping multiple terminal-first tools running side by side, including Codex, Claude Code, Kimi-CLI, OpenCode, and similar CLI workflows
- steer terminal-first tools such as `openclaw` without loading a heavy desktop IDE
- reconnect to long-running agent sessions from another device, including your phone
- watch scripts, data jobs, and long-running CLI tasks without babysitting SSH
- Telegram notifications with command replies (polling or webhook)

### Task Board And Agent Supervision (Experimental)

- task board with projects, tasks, execution dependencies, a timeline view, and an automatically arranged flow view
- local task worker (`roambench-worker`) that runs claimed tasks in terminals visible from the web UI
- execution and acceptance tracked separately: a task is accepted only when its acceptance command passes
- progress cards and agent questions answered from the task panel
- terminal review handoff that links a task to the terminal output it was copied from
- one canonical project memory per project, shared by every agent
- agent setup wizard that points installed agent CLIs at one model access point

### Project Control Foundation

- runbook phases for plan, implement, test, and review style workflows
- auto-progression from one phase to the next when registered tools pass
- extensible tool registry for commands such as `go test`, `npm test`, `cargo test`, or `pytest`
- agent-neutral HTTP API and `roambench-agent` CLI for task lookup, artifact submission, and human checkpoints
- durable SQLite-backed interaction and decision gateway for answering agent requests from another authenticated browser
- failure recovery, health monitoring, scheduled execution, and global agent activity visibility
- terminal notification monitoring through OSC escape sequences and browser notifications

### General

- lightweight, low-overhead behavior intended to stay responsive on modest self-hosted machines
- live host and service-cgroup memory pressure indicator in the header
- interface language switching for English, Simplified Chinese, and Japanese

## Task Board And Agent Supervision (Experimental)

Since v0.6.0 RoamBench has a project control layer on top of the terminal workbench. It is experimental: the data model and the HTTP API can still change.

- **Task board**: projects and tasks with status and execution dependencies, a timeline view, and a flow view that arranges tasks automatically and separates execution dependencies from review links
- **Local task worker**: `roambench-worker` claims dispatch-ready tasks and runs each one in a terminal you can watch in the web UI
- **Execution is not acceptance**: a task is marked accepted only when its acceptance command passes; without one it ends as executed but unverified
- **Questions and progress**: agents report progress and ask questions through `roambench-agent`; you answer from the task panel or another signed-in browser
- **Terminal review handoff**: copy output from one agent terminal and paste it into another. When you submit it, RoamBench opens a task card that keeps the link to the source
- **Shared project memory**: one canonical document per project that every agent reads and writes, with pointer blocks in `CLAUDE.md` / `AGENTS.md`
- **Agent setup wizard**: points installed agent CLIs at one model access point, with a per-CLI adapter and a backup

See [Agent integrations](docs/agent-integrations/README.md) for setup details, and [`docs/project-control-discussions/`](docs/project-control-discussions/) for the design discussion.

### Known Limitations

- Tasks in one project share the project directory. RoamBench runs one write task per project at a time (review tasks may run alongside) instead of creating a git worktree for each task.
- The worker's headless executor speaks the Claude CLI protocol (`claude --print --output-format stream-json`). Other agents work in interactive terminals and through terminal handoff, but not as worker executors.
- Code review shows changed-file counts and a diff summary. Line-level diffs and inline comments are not available yet.
- RoamBench is single-user. There are no roles, multi-user accounts, or SSO.
- `roambench-agent status` no longer works, because the single-active-task lookup behind it was removed. `roambench-agent artifact` and `checkpoint` need an explicit `--task`.
- On a phone you use the web UI. Notifications outside the browser need the optional Telegram integration.

### Roadmap

- git worktree per task, so write tasks on one repository can run in parallel
- line-level diff review with comments sent back to the agent
- explicit merge of code from derived tasks, with conflicts shown
- local and remote runtimes managed from one interface

## Requirements

- Go `1.22+`
- `tmux` recommended for persistent terminal sessions
- Linux or another Unix-like environment with PTY support

Official `v0.6.0` Linux release binaries are built with Go `1.27.5`.

Without `tmux`, RoamBench still runs, but terminal session persistence is reduced.

## Build From Source Fast Path

Fastest setup for trusted local or LAN testing:

```bash
make build
cp configs/roambench.quickstart.toml roambench.toml
APP_BIN=<path-to-binary>         # e.g. ./roambench
APP_CONFIG=<path-to-config-file>  # e.g. ./roambench.toml
"$APP_BIN" --password-hash
export ROAMBENCH_USER="$(whoami)"
export ROAMBENCH_PASSWORD_HASH='<paste the generated hash>'
APP_CONFIG=${APP_CONFIG:-roambench.toml}
"$APP_BIN" --config "$APP_CONFIG"
```

Notes:

- this path is intentionally optimized for setup speed, not hardening
- `configs/roambench.quickstart.toml` enables insecure HTTP and disables IP filtering
- use it only on trusted local or LAN environments
- for a safer deployment, follow the full setup below

## Full Setup

1. Build the binary:

   ```bash
   make build
   ```

2. Copy the example config:

   ```bash
   cp configs/roambench.example.toml roambench.toml
   ```

3. Export the binary and config you are using for this setup:

   ```bash
   APP_BIN=<path-to-binary>         # e.g. ./roambench
   APP_CONFIG=${APP_CONFIG:-roambench.toml}
   ```

4. Edit `roambench.toml`:

   - set `[auth].single_user` to the Unix account that runs the service today via `"$APP_BIN"`
   - set `[server].allowed_ips` or enable `allow_all_ips = true` for trusted testing
   - review the terminal persistence settings

5. Generate a password hash:

   ```bash
   "$APP_BIN" --password-hash
   ```

6. Put the generated hash into `password_hash` in `roambench.toml`.

7. Start RoamBench:

   ```bash
   "$APP_BIN" --config "$APP_CONFIG"
   ```

8. Open the server in your browser.

## Build And Run

```bash
make build
make run
go test ./...
```

Release bundles for GitHub Releases:

```bash
make release-packages TAG=v0.6.0
```

PAM build:

```bash
make build-pam
```

## Upgrade Notes

- front-end assets are embedded into the Go binary
- after changing files under [web](web), rebuild and restart the RoamBench service to serve the updated UI
- without `tmux`, restarting the RoamBench service can interrupt active shells and running tasks

## Configuration

RoamBench currently looks for config files in this order:

1. `./roambench.toml`
2. `~/.config/roambench/roambench.toml`
3. `/etc/roambench/roambench.toml`

You can also pass an explicit config path:

```bash
APP_BIN=<path-to-binary> # e.g. ./roambench
"$APP_BIN" --config /path/to/roambench.toml
```

Useful CLI flags:

- `--config`: explicit config file path
- `--host`: override config host
- `--port`: override config port
- `--password-hash`: generate a `bcrypt` hash from stdin and exit

## Terminal Persistence

When `tmux` is available, RoamBench uses it as the terminal backend.

- terminal metadata is persisted to disk
- idle sessions are removed after `terminal.idle_timeout`
- persisted metadata is capped by `terminal.persist_max_bytes`
- by default the metadata directory is `~/.local/state/roambench/terminals`

This keeps memory usage low while still allowing session recovery after restart.

Without `tmux`, RoamBench still works, but server restart safety is reduced and active tasks may be interrupted.

## Workspaces

The browser UI supports workspace tabs with `1 / 2 / 4` terminal panes, or three or four panes side by side.

- each workspace can be renamed
- each workspace can use a different layout
- each terminal can appear only once across workspaces
- workspace state is persisted on the server for the current RoamBench user
- the browser keeps a local cached copy as a fallback

## Security Notes

- RoamBench is single-user only
- default deployments should keep IP filtering enabled
- for non-loopback hosts, RoamBench expects TLS unless `allow_insecure_http = true` is explicitly enabled

## Project Layout

- [cmd/roambench](cmd/roambench) - CLI entrypoint
- [cmd/roambench-worker](cmd/roambench-worker) - local task worker
- [cmd/roambench-agent](cmd/roambench-agent) - agent-side CLI (claims, memory, questions, config)
- [internal/auth](internal/auth) - authentication and sessions
- [internal/server](internal/server) - HTTP server and API
- [internal/terminal](internal/terminal) - terminal session manager
- [internal/filebrowser](internal/filebrowser) - file browser backend
- [internal/controlplane](internal/controlplane) - SQLite store for tasks, interactions, and progress
- [internal/localruntime](internal/localruntime) - headless executor adapter
- [internal/agentcfg](internal/agentcfg) - per-CLI configuration adapters
- [internal/agentmem](internal/agentmem) - shared memory pointers
- [internal/agentprobe](internal/agentprobe) - installed agent detection
- [internal/gitstatus](internal/gitstatus) - git status and change summaries
- [internal/telegram](internal/telegram) - Telegram notifications
- [web](web) - embedded front-end assets

## More

- [Roadmap](docs/roadmap.md)
- [Configuration Guide](docs/configuration.md)
- [Authentication Guide](docs/authentication.md)
- [Deployment Hardening](docs/deployment-hardening.md)
- [All Documentation](docs/README.md)
- [Contributing](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

## Status

RoamBench is already usable for self-hosted single-user workflows, especially terminal-first coding, agent supervision, and lightweight remote intervention. Since v0.6.0 it also carries an experimental project control layer: a task board, a local task worker, shared project memory, and terminal review handoff. The terminal remains where you take over when a task needs you.
