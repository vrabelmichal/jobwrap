# Changelog

All notable changes to jobwrap are documented in this file.

## [Unreleased]

The development workspace is versioned `0.4.0-dev`; this is not a published release.
Both binaries must be upgraded together for the new wire protocol.

### Breaking changes and upgrade notes

- The private Unix-socket protocol changes from v1 to v2. Upgrade CLI and daemon
  together and restart the daemon; custom socket clients must implement v2.
  Already-running v1 workers cannot reconnect after that restart, even if their
  detached workloads survive. Schedule the upgrade around continuous-recording
  requirements. New binaries cannot adopt an already vanished wrapper.
- Automatic daemon startup now prefers an independent systemd user service,
  whose environment comes from the user manager and forwarded control paths.
  Custom setups relying on arbitrary launch-shell variables must account for it.
- Human status output gains fields, strict API/WebSocket clients must accept
  additive metadata and `resync`, and embedded Rust consumers must update changed
  message payload types and struct fields. Recovery journals also require disk
  space beyond the existing terminal-log budget.
- See [Upgrading to 0.4](docs/upgrading-to-0.4.md) for compatibility boundaries,
  rollback limitations and the upgrade procedure. Existing explicit launch
  syntax and configuration keys remain supported; no database reset is required.

### Added

- Identity-checked worker reconnection and bounded private recovery journals.
  Recorded output and final results survive daemon outages; completed journals
  are recovered even after worker exit. Auto-started daemons use independent
  transient user services when available, escaping launching-agent cleanup.
- Structured CLI output for list/show/doctor/wait and detached launch receipts;
  confirmed-result waiting with exit/signal propagation and explicit timeout.
- Python launch environment detection for venv, conda and uv, with permission-
  aware environment details, search and filtering, and historical worker/daemon
  build provenance. No arbitrary environment variables are persisted.
- Safe ANSI color/attribute rendering and progress-line updates in the web log
  viewer, streaming UTF-8, complete paged history, byte-offset overlap removal
  and automatic browser reconnection.
- Observed wrapper-contact/output timestamps and disconnect reasons, plus an
  opt-in `server-unit` generator for reviewable persistent named-server units.
  Generation does not install, enable or start services.

- Browser tab titles and page headers identify the machine serving the jobwrap
  interface. `GET /api/v1/server` also reports the hostname.

- A single GitHub release script that builds and verifies both Debian packages,
  publishes them with SHA-256 checksums through `gh`, and tags the exact source
  commit. Local previews, drafts, prereleases, and packaging revisions are
  supported without overwriting existing releases or tags.

- A Debian release builder using Cargo and standard Debian tools, including
  automatic library dependencies, compressed manpages, shell completions, and
  a separately selectable `jobwrap-codex-skills` package for system-wide Codex
  skill discovery. Build and installation choices support unattended use.

- Web interface: a "new job" page at `/jobs/new` (linked from the jobs list)
  so logged-in users can create processes from the browser. It submits the
  same `POST /api/v1/launch` API as the CLI, submits arguments as a
  structured list (one per line, never shell-parsed), generates a fresh
  idempotency key per attempt, and redirects to the job page once the new
  terminal's wrapper has registered the job. When daemon-side creation is
  disabled or fails closed (`[launch] enabled`, `require_preview`), the page
  shows the responsible configuration instead of the form.
- The job details page now shows the recorded command, launch metadata, process
  identifiers, terminal/log metadata, and a permission-aware live Linux
  process snapshot (state, PPID, threads, memory, open file descriptors, and
  disk I/O) from `/proc`.
- `jobwrap daemon start --foreground` runs the daemon attached to the
  current terminal (Ctrl+C stops it) instead of in the background.
- `jobwrap daemon start` prints the web interface URL after starting.
- `server.bind = "tailscale"` binds only the `tailscale0` interface, making
  the web interface reachable from other machines in the tailnet without
  exposing it to the local network or the internet. `bind` now also accepts
  a comma-separated list of targets (for example `loopback,tailscale`), and
  the daemon binds one listener per target. Other non-loopback binds remain
  refused (as documented in the security model), and unrecognized bind
  values are now rejected at configuration validation instead of failing
  later at bind time.

- `jobwrap daemon restart` stops the running daemon, waits for it to
  release its socket, and starts a new one, so configuration and binary
  changes take effect with a single command.
- `jobwrap daemon stop` now waits for the daemon to exit and reports
  `not running` (exit 0) when no daemon is up, instead of failing.

### Fixed

- Closed stdout pipes no longer panic in CLI output. Output log appends seek
  to EOF, recovery restores committed boundaries, and stale connection cleanup
  cannot clear a newly connected worker's control channel.
- Stop/restart can upgrade an incompatible daemon using its kernel-verified
  private-socket peer PID, without trusting stale PID files or wire responses.
- Build identity tracking follows actual Git metadata paths in linked worktrees.

- Debian package metadata now names the package `jobwrap` and includes both
  executables. Shell completions include current subcommands and daemon options;
  signal completion uses the correct argument position and never starts the
  daemon. The packaged user service uses `Type=simple`; the unsupported socket
  activation prototype is no longer included.

- Web status badges now share consistent sizing across states and pages.
  Warning messages no longer override warning badge padding, and compact
  actions align consistently with badges and dashboard filters.
- WebSocket live-output connections now check output permissions without
  seeking to an invalid log offset, so authorized connections can upgrade.
- Daemon startup failures are now visible: `jobwrap` captures the daemon's
  stderr in `daemon.log` under the runtime directory, fails fast when
  `jobwrapd` exits during startup, and includes the captured output
  (for example a busy HTTP port) in the error instead of waiting ten
  seconds for a socket that never appears.
- `server.public_base_url` now defaults to `http://{bind}:{port}` instead
  of a hardcoded `http://127.0.0.1:8765`, so changing `server.port` no
  longer leaves `jobwrap daemon start`, `jobwrap open`, and related URLs
  pointing at the old port. An explicitly configured value is still kept.

### Changed

- The web interface now uses a consistent application header across the jobs
  dashboard, job details, new-job, login, and error pages. Navigation,
  authentication state, login/logout actions, and job-state indicators are
  placed consistently and remain usable on narrow screens.
- The jobs index is now a live dashboard with state summary counts, search and
  state filters, five-second refreshes, responsive job cards/table rows, and
  at-a-glance process, runtime, output, terminal, profile, and visibility
  information from the existing job summaries.
- The job details page is reorganized into overview, process, command,
  terminal-output, and signal-control sections. The browser's live-output
  connection is labeled separately from the job state instead of appearing as
  an unexplained `disconnected` status.

## [0.3.0] - 2026-11-02

### Added

- Job history paging and filters. The dashboard loads one page at a time
  (25/50/100/200 per page), filters by start and finish date ranges, and hides
  jobs that finished more than 7 days ago by default, with a count of hidden
  jobs and a one-click way to include them. Filters are kept in the URL.
  `GET /api/v1/jobs` accepts the same filter parameters and keeps its array
  response; the new `GET /api/v1/jobs/query` returns a page with totals and
  per-state counts.
- Detached job information from systemd. Detached records name their user
  service; `jobwrap show`, the job details API, and the job page report the
  service state, worker PID, and (with cgroup v2 accounting) memory, CPU time,
  and tasks. After a daemon restart a still-running detached job is shown as
  alive with its process snapshot, detached jobs registered by older daemons
  are recognized by their service name, and a disconnected detached job whose
  service has ended becomes `lost` instead of staying `disconnected`.
- Opt-in pruning of old finished jobs: `jobwrap prune --older-than DAYS
  [--dry-run]`, and automatic hourly pruning with `[retention] auto_prune =
  true` and `prune_after_days`. Nothing is deleted automatically by default;
  `defaults.retain_completed_days` still deletes nothing.
- With `[retention] allow_web_prune = true`, logged-in browser users can
  preview and then prune old finished jobs from the dashboard
  (`POST /api/v1/jobs/prune`). Disabled by default; API tokens cannot prune.

### Fixed

- Deleting a job also deletes its event history.
- `jobwrap list` columns line up, and `jobwrap show` reports terminal
  attachment as "attached at launch"/"not attached at launch" rather than the
  ambiguous "detached".

## [0.2.1] - 2026-10-23

### Added

- Optional Debian packages `jobwrap-claude-skills`, `jobwrap-opencode-skills`,
  and `jobwrap-kilo-skills` make the jobwrap skill available to every user of
  Claude Code, OpenCode, and Kilo, alongside the existing
  `jobwrap-codex-skills`. The Claude Code package uses the enterprise skill
  directory `/etc/claude-code/.claude/skills/`. OpenCode and Kilo have no
  administrator skill directory, so their packages add `/etc/opencode/skills`
  or `/etc/kilo/skills` to discovery through a managed configuration file;
  that managed `skills.paths` replaces user and project lists.
- Personal skill setup documents Claude Code's `~/.claude/skills/` location
  and linking the skill to a development checkout.

### Changed

- `packaging/build-deb.py --skills yes|no` selects all skill packages;
  `--codex-skills` remains an alias. Releases upload every skill package.

## [0.2.0] - 2026-10-21

### Added

- `jobwrap run --detach` (`-d`) starts an independent transient systemd user
  service and returns its registered job ID, URL, and unit name. Servers and
  tasks survive their launching terminal or agent's process/cgroup cleanup.
  Detached mode requires `systemd-run` and a working user manager and reports
  an error when they are unavailable.
- Detached workers preserve native Linux argv, environment, and cwd bytes,
  reuse the existing PTY/output/control paths, and keep workload environment
  values out of unit arguments, persisted job metadata, and debug rendering.
  Startup claims are bounded, expiring, and consumed once. Registration failure
  terminates and reaps the detached child.
- `jobwrap status JOB_ID` is a read-only alias for `show`. Detailed CLI status
  includes final exit codes and termination signals.
- Lifecycle documentation and agent skills explain detached launches, readiness
  checks, user-service inspection, and the current lack of wrapper reconnection
  after daemon restart. Detached services survive that restart, but monitoring
  records become disconnected.

### Changed

- **Breaking CLI change:** commands start only through `jobwrap run [OPTIONS]
  -- COMMAND [ARGS...]`. Bare `jobwrap COMMAND`, `jobwrap -- COMMAND`, and the
  former `wrap` subcommand are rejected before creating a job. This prevents
  mistyped queries from accidentally launching workloads. No executable alias
  named `wrap` or `jwrap` is installed. Help, docs, skills, and all completions
  use the explicit interface.
- Debian metadata suggests systemd and dbus-user-session for optional detached
  launches. The local owner-only detached operation does not enable the
  experimental HTTP launch API.

### Fixed

- Preserve non-UTF-8 environment values in PTY execution instead of panicking
  during UTF-8 conversion, and replace inherited environment keys correctly.

## [0.1.3] - 2026-10-08

### Added

- Web pages and server metadata identify the host running jobwrap, making
  browser tabs distinguishable across machines.
- Shared job links open successfully, and login returns users to the requested
  job page.

### Fixed

- Continue recording PTY output when the launch terminal becomes unavailable,
  and drain output after forwarding TERM or HUP.
- Record and broadcast wrapper disconnections with the observed connection
  reason. The job page makes clear that a disconnected workload may still be
  running and its finish status is unknown.

## [0.1.2] - 2026-10-08

### Added

- Consistent build identity in `jobwrap --version`, `jobwrapd --version`,
  `GET /api/v1/server`, and a footer on every web page. It includes the
  application version, source Git commit, and whether sources were modified
  at build time. `-V` retains the short version output.
- Debian verification checks the packaged binaries against the package's
  upstream version and the source commit used for the build.

### Fixed

- Browser sessions use `SameSite=Lax` so job links shared by agents can be
  opened with an existing login. State-changing requests keep their
  same-origin protection.
- Private job pages offer login and return to the requested job after
  successful authentication. Login return destinations are restricted to
  application pages.

## [0.1.1] - 2026-10-07

### Fixed

- `jobwrap auth set-password` restores terminal echo after reading the password,
  including read failures. The password reader now borrows its terminal file so
  the restoration guard runs before the file descriptor closes. Failures to
  disable echo are reported instead of reading a password with echo enabled.

## [0.1.0] - 2026-08-01

### Added

- `jobwrap COMMAND...` wrapper mode with a full pseudo-terminal:
  - interactive input/output, colors, progress bars, prompts;
  - terminal resize propagation;
  - Ctrl+C / Ctrl+Z / resume on the child's process group;
  - RAII terminal restoration on every exit path;
  - correct child exit-code propagation.
- Per-user `jobwrapd` daemon with:
  - auto-start under a lock;
  - private Unix socket with `0600` permissions and peer-UID verification;
  - job registry with an explicit, centrally validated state machine.
- Typed wire protocol (length-prefixed JSON, base64 binary payloads).
- SQLite persistence for job metadata, events, tokens, sessions, and audit.
- Append-only terminal output logs with per-job byte limits.
- Loopback HTTP API (`/api/v1`) and WebSocket live output streaming.
- Authentication:
  - Argon2id password hashing with a non-echoing prompt;
  - HttpOnly + SameSite=Strict browser sessions;
  - scoped API tokens stored hashed, shown once;
  - password attempt rate limiting.
- Authorized process control: input, SIGINT, SIGTERM, SIGSTOP, SIGCONT,
  SIGKILL, delete, with a single authorization entry point.
- Embedded browser interface (no build pipeline).
- Configuration with profiles, precedence, provenance, and validation.
- CLI subcommands: `list`, `show`, `logs`, `signal`, `stop`, `open`,
  `daemon`, `config`, `auth`, `token`.
- PTY integration tests covering the plan's acceptance criteria.

### Non-goals for 0.1

- arbitrary command execution through the HTTP API;
- internet-facing TLS server;
- Windows/macOS support;
- full tmux/screen replacement.
