# Changelog

All notable changes to this project will be documented in this file.

The format is inspired by Keep a Changelog, with a lightweight structure for this repository.

## [Unreleased]

## [0.6.0] - 2026-12-19

v0.6.0 adds the first cut of the project control layer on top of the terminal workbench: a task board, a local task worker, shared project memory, an agent setup wizard, and terminal review handoff. The control layer is experimental; the README lists its known limitations.

### Added

- Task board: projects and tasks with status, execution dependencies, a timeline view, and a flow view that arranges tasks automatically, with arrows that separate execution dependencies from review references
- Human-created tasks are dispatched without a separate approval step; start, pause, and cancel are available from the board, and each task links to the terminal that runs it
- Task branching and composition: `POST /api/project-control/tasks/{id}/branches` derives tasks from a finished task, and `POST /api/project-control/tasks/{id}/compose` creates a task that depends on all of its sources
- Execution and verification are separate outcomes: a task is not marked accepted until its acceptance command passes, and a task without an acceptance command ends as executed but unverified
- Local task worker (`roambench-worker`): claims dispatch-ready tasks, runs each one in a terminal session created by the server and visible in the web UI, then reports the outcome; the executor comes from `[agent.worker]` (default `claude`) and `-max-concurrent` bounds how many tasks run at once
- Claim API for agents: `claim`, `heartbeat`, and `release` with lease IDs, over HTTP and as `roambench-agent` subcommands
- Progress cards: executor events are stored per task (latest 50) and shown in the task panel, with a terminal snippet as fallback; no extra model calls
- Questions: an agent asks with `roambench-agent ask` (or `POST /api/agent/v1/interactions`) and waits for an answer given from the task panel or another signed-in browser
- Terminal review handoff: copying a selection in one agent terminal and pasting it into another records the source. A paste is only a draft; a task card is created when the pasted text is submitted and the server has verified that an agent CLI owns the terminal's foreground process. The task detail lists source links with an undo button
- Canonical project memory: one shared document per project, seeded from the project brief, readable and writable by every agent (`roambench-agent memory get|append|set`), included in the claim response
- `roambench-agent memory pointer` writes a managed pointer block into CLAUDE.md / AGENTS.md, so agents read the shared memory instead of keeping private copies
- Registering a project inserts the shared memory pointer into the agent memory files that already exist in its workspace (detection only by default); creating the files and touching the global agent memory files are opt-in; idempotent, backed up and reversible through `POST /api/project-control/memory/pointers`
- Agent setup wizard: scans the installed agent CLIs, shows what would change, and applies a model access point to their configuration with a deterministic per-CLI adapter (Claude Code, Codex, OpenCode, Hermes) plus a backup
- `roambench-agent config show|apply`: the same access-point change from the command line
- `[agent.gateway]` configuration for the access point the wizard offers
- Agent detection falls back to the common install directories of agent managers (`~/.opencode/bin`, `~/.openclaw/tools/*/bin`, `~/.nvm/...`, …) when PATH misses them, fixing false "not installed" reports for service-run instances
- Configurable browse roots (`[filesystem] roots`) shown in the file browser and the folder picker; `/` offers the whole machine, `~` the home directory
- Per-user roots in `~/.config/roambench/roots.toml`, manageable from the folder picker (`/api/fs/roots`, add and remove)
- Telegram integration: forwards terminal notifications to a Telegram chat and lets you reply with commands for the matching terminal session (polling or webhook)
- Session commands: `roambench ls` and `roambench attach <name>` from a shell on the server
- Three-column and four-column workspace layouts

### Changed

- Browsing is no longer confined to the home directory: the file browser, the folder picker and the project `repoPath` contract accept any absolute path the service account can reach; symlinks resolve to the real directory
- `[server].host` accepts a comma-separated list of addresses, so one instance can listen on loopback and a tailnet address at the same time
- `GET /api/agent/v1/task` (the single-active-task lookup) is removed and answers `410 Gone`; agents use `POST /api/agent/v1/claim` instead. `roambench-agent status` relied on the removed route and no longer works, and `roambench-agent artifact` and `checkpoint` now need an explicit `--task`
- `roambench-agent ask --wait` continues across pending long polls until an answer, a terminal question status, or the overall deadline, preserving custom choices and feedback
- Composed tasks record all source task IDs in their persisted description
- Linux release binaries are built with Go 1.27.5
- Release archives include `roambench-worker` and `roambench-agent` next to `roambench`, and the installer script installs all three

### Fixed

- Lease handling: a human-created task on a manual project keeps its lease, and a release is accepted only when the task, execution, and lease all match (duplicate, unknown, or expired leases are rejected)
- Worker cancellation waits for the executor's recorded exit and stops its process group without sharing a mutable execution context between goroutines
- Worker progress carries `--lease-id` through the agent CLI; pending progress writes finish before the worker releases its lease
- Terminal task registration validates ownership and preserves the terminal's project and workstream; the card and session binding are persisted together, and invalid terminals leave no task behind
- Terminal review handoff: foreground agent detection traverses non-foreground shell parents, editing a pasted draft keeps the handoff, Ctrl-C and Ctrl-U cancel only unsubmitted provenance, and one paste produces exactly one card
- Approving a checkpoint with a long ID no longer fails with 404
- Tests no longer touch live tmux sessions

## [0.5.0] - 2026-09-01

### Added

- Durable SQLite-backed Interaction and Decision Gateway with authenticated agent and mobile APIs, bounded wait requests, audit/outbox records, and persisted POST idempotency
- Automatic migration of legacy checkpoint and decision state into SQLite, including a read-only pre-migration backup and recoverable task projection
- Interaction expiry and terminal-lifecycle cancellation so pending requests cannot remain open after their session ends
- Optional cgroup v2 admission checks and per-terminal memory, swap, PID, CPU, and I/O controls
- Host and service-cgroup memory pressure reporting in the header
- Inline audio and video preview in the file viewer

### Changed

- Multi-window terminal attachment and workspace assignment are more stable during reconnects
- New terminal requests return a temporary-unavailable response when configured memory, swap, or PSI thresholds are exceeded
- Linux release binaries are built with Go 1.27.0

### Security

- Updated `github.com/gorilla/websocket` from 1.5.1 to 1.5.3, fixing GO-2026-6278

## [0.4.1] - 2026-04-19

### Added

- `roambench-agent` standalone CLI for hook integration
- Agent-as-tool support for tools with `kind: agent` that wait for external callback
- Failure recovery with auto-retry on transient errors and checkpoint creation when retries are exhausted
- Health monitor coverage for phase timeout, stall detection, and agent tool run timeout watchdogs
- Scheduled execution for periodic tool runs on active task phases
- Dashboard agent activity view for running and waiting tool runs

## [0.4.0] - 2026-04-19

### Added

- Extensible tool registry: tool definitions are now data-driven with per-tool timeout, max output, artifact kind, and allowed phases; default tools (repo_status, diff_capture, go_test) preserved as built-in defaults
- Tool CRUD API: `POST/PUT/DELETE /api/project-control/tools` for registering custom tools such as `npm test`, `cargo test`, or `pytest`
- Auto-progression engine: when a tool run passes, the runbook automatically advances to the next phase and starts the matching tool, chaining through phases without manual clicks
- Full runbook orchestration: `start_execution` action launches the first phase, matches a tool, and triggers the auto-progression chain; a single click can drive plan → implement → test → review
- OSC terminal notification parser: streaming parser for OSC 9/99/777 escape sequences with support for BEL and ST terminators and partial sequence buffering
- Notification pipeline: OSC notifications are stripped from terminal output, broadcast via a WebSocket endpoint (`/api/notifications/ws`), and displayed as badges on workspace tabs with browser Notification API support
- Agent adapter API: `GET /api/agent/v1/task`, `POST /api/agent/v1/artifact`, `POST /api/agent/v1/checkpoint` with bearer token auth for agent-neutral integration; any terminal-first agent can get tasks, submit evidence, and request human review
- Agent token management: `POST /api/project-control/agent-token` generates a persistent bearer token for agent API access
- Start Execution button in the project panel replaces Add to queue / Start phase for planned and queued tasks
- Phase status icons: ✓ (completed), ○ with pulse animation (running), ✗ (failed) in the task detail phase list
- Documentation reorganization: docs split into user guides, internal/operational, releases, and competitive analysis with a new index page

### Changed

- `normalizeProjectControlToolID` now accepts any registered tool ID instead of only the three hardcoded defaults
- `projectControlToolAllowedInPhase` uses the tool registry `AllowedPhases` field instead of a hardcoded switch
- `executeLocalProjectControlTool` uses per-tool timeout and max output from the tool definition
- `updateTask` supports agent bypass mode (`ExpectedRowVersion: -1`) for agent API artifact submission
- `start_execution` is now a phase action that starts the first runbook phase instead of only setting task state

## [0.3.2] - 2026-04-13

### Added

- Viewer can now preview DOCX and XLSX files directly in the browser
- PPTX preview now uses in-view slide rendering with next / previous navigation

### Changed

- Release docs and release-note references now point at the `v0.3.2` flow

### Fixed

- File selections now open in Viewer first, so extensionless plain-text files no longer force the split editor layout
- Single-pane desktop workspaces can widen the embedded file panel with a horizontal drag handle while keeping the current default width as the minimum
- Inline PDF preview no longer gets blocked by Chromium-family extension-backed PDF viewers
- PDF / Office file rows now use clearer file-type badges in the file browser

## [0.3.1] - 2026-04-12

### Added

- Mobile reconnect screenshots are now included in the README and launch materials
- Added a reusable release packaging flow for Linux `amd64` / `arm64` archives plus `.sha256` files
- Added a generic GitHub-release installer script and a release packaging guide

### Changed

- README and launch copy now lean on cross-device reconnection with proof assets, not just phone-first claims
- Release helpers now have a clean path for building tagged binaries with injected version strings

### Fixed

- File browser rows now show compact file type badges instead of generic file icons
- Japanese README messaging now matches the updated English and Chinese positioning more closely

## [0.3.0] - 2026-04-11

### Added

- Viewer empty state can open a new draft directly from pasted clipboard text or images
- Added release-note drafts and installer defaults for the `v0.3.0` release flow

### Changed

- Runtime identifiers are now fully aligned on `roambench`; legacy `liteterm` environment variable, cookie, config-path, and state-directory fallbacks were removed
- Viewer empty-state copy now makes the clipboard-first draft flow more explicit
- Publish helpers and README release-note links now point at the current `v0.3.0` release draft

### Fixed

- Closing viewer edit mode now returns the viewer to its empty state instead of forcing the editor into split layout
- Opening a file preview while a viewer draft has content now goes through the same discard flow instead of silently replacing draft state

## [0.2.2] - 2026-04-10

### Added

- Viewer can create a new draft from pasted or typed text and save it into the current file browser directory
- Viewer can accept pasted images, preview them, and upload them as new files
- Workspace tabs now have scroll controls for overflowing tab lists
- Added a Windows native app planning document covering Wails, ConPTY, packaging, and opencode installation
- Added launch posting helper docs and dynamic install script release notes

### Changed

- Release-prep cleanup now uses generic publishable defaults, a template `systemd` unit, and sanitized public-facing assets and docs
- Workspace tab scrolling and drag reordering behavior is more consistent across desktop and mobile layouts

### Fixed

- Terminal attachment processes are now reaped so tmux attach clients do not remain as zombie child processes
- Workspace tab clicks are no longer swallowed by tiny pointer movement during drag detection
- Workspace tab dragging now reorders correctly in both directions

## [0.2.0] - 2026-04-05

### Added

- Server-side workspace state sync with browser-local fallback, so the same user can recover views across browsers and devices
- Completed file-workspace actions for `New File`, `New Folder`, `Save As`, rename / move, copy, drag-and-drop upload, and upload cancel
- Safer editor features including unsaved-change warning, draft restore, find / replace, go-to-line, optional line numbers, and clearer save-state feedback
- File browser breadcrumb navigation and current-directory filtering
- A quickstart configuration for faster trusted local/LAN trials, plus a launch playbook for GitHub, Hacker News, Reddit, and community posts
- A lightweight evidence page with a real runtime snapshot from a live multi-terminal session
- A formal [RoamBench rebrand checklist](docs/internal/rebrand-checklist.md) covering the public rename and later code-level migration

### Changed

- Terminal panes now expose a visible right-side scrollbar instead of relying only on overlay system scrollbars or keyboard history navigation
- Workspace persistence is no longer browser-only; the server now keeps the authoritative workspace copy for the current signed-in user
- README positioning now leads with phone-friendly Codex / Claude Code reconnection and a shorter fast-path setup
- Public-facing docs and launch copy now use the `RoamBench` product name with technical identifiers aligned on `roambench`

### Fixed

- Logging in from another browser or computer no longer drops back to only the first view when synced workspace state is available

### Notes

- Front-end assets are embedded into the Go binary, so updating the UI requires rebuilding and restarting the service

## [0.1.0] - 2026-04-03

Initial public release.

### Added

- Single-user web terminal with password or PAM authentication
- IP allowlist support and TLS-aware startup validation
- Persistent terminal sessions backed by `tmux`
- Disk-backed terminal metadata persistence with idle cleanup and storage limits
- Browser workspaces with `1 / 2 / 4` terminal layouts
- Unique terminal assignment across workspaces
- Renameable workspace tabs
- Built-in file browser, text editor, and image viewer
- Browser-local UI preferences for language, fonts, and terminal theme
- Live memory indicator for process RSS, system used memory, and total memory

### Notes

- Terminal session state lives on the server
- Workspace layout state lives in the browser
