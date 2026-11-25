# Upgrading from 0.3.x to 0.4

This guide describes the `0.4.0-dev` branch, which is not yet a published release.
The main breaking change is the local Unix-socket protocol. Existing explicit
`jobwrap run -- COMMAND` launch syntax and configuration keys remain supported.
The older removal of implicit launch syntax happened in 0.2, not in this update.

## Breaking: local protocol v1 becomes v2

0.3.x clients and workers speak protocol v1. New clients, workers and daemons
speak v2 and reject a mismatched version during the initial handshake. Updating
only the CLI or only `jobwrapd` therefore breaks local queries and launches.
Custom Unix-socket integrations must also implement v2, including wrapper
acknowledgements and identity-checked reconnection.

Upgrade the CLI and daemon together. Upgrade any installed agent skill packages
at the same time: those packages depend on an exact application package version.
Replacing the executable on disk does not upgrade a daemon or worker that is
already running. Check the serving daemon's `/api/v1/server` response or browser
footer after restarting; a binary's `--version` describes the file you invoked,
not an already-running process.

The new `daemon status` reports an incompatible daemon. The new
`jobwrap daemon restart` can stop that daemon using its kernel-verified private-
socket peer PID, so it does not need the old handshake to succeed. It does not
use a stale PID file to select a process.

## Running old jobs: survival does not preserve monitoring

**Plan the daemon upgrade around jobs that require uninterrupted recording.**
Old wrappers have no reconnect support. Restarting their daemon disconnects
those wrappers; independent detached workloads can keep running, but later
stdout/stderr, input/signal control through jobwrap, and their final exit result
cannot be recovered by the new transport. Installing a new binary or skill
cannot retrofit recovery into an old worker.

This limitation already existed for old workers on daemon restart, but it makes
the required upgrade restart consequential. It is not a reason to restart a
scientific computation merely to repair its display. Let important old jobs
finish before upgrading when continuous monitoring matters. If an old detached
job must remain running across the upgrade, preserve its ID and service name,
check its own logs and application readiness, and inspect its user service
separately. Foreground jobs keep their existing launching-session lifetime.
There is no adoption of a child whose PTY-owning wrapper has disappeared.

Only newly launched v2 workers gain reconnection, bounded output replay and
durable final-result recovery. Neither native detached mode nor upgrading adds
reboot restart to ordinary computations. The optional `server-unit` generator
requires separate review and enablement for a named persistent server.

## Compatibility-affecting operational changes

### Automatic daemon startup uses the user service manager

When available, `jobwrap daemon start` and automatic startup create an independent
transient `jobwrapd-…service`. Its environment comes from the systemd user manager
plus explicitly forwarded `DBUS_SESSION_BUS_ADDRESS` and XDG path variables.
It no longer necessarily inherits the launching shell's PATH, Python activation,
display settings or overrides such as `JOBWRAP_BIN`.

If a custom setup depends on those daemon-side variables, arrange the needed
service-manager environment before starting the daemon. For interactive
diagnosis, `jobwrap daemon start --foreground` still runs in the caller's
environment and terminal. Managed-daemon diagnostics are available in its user
journal; the fallback startup's `daemon.log` is not the managed service's log.
If the user manager is unavailable, startup warns and falls back to the previous
session-dependent daemon lifetime.

This change concerns the daemon's environment. `jobwrap run --detach` still
passes the workload's caller environment and cwd over the private socket.

### Human-readable output and pipe exit behavior

`show`/`status` can print additional Python-environment and build-provenance
lines. `daemon status` can report an incompatible protocol. Scripts that parse
line numbers or exact human output should migrate to the new `--json list`,
`--json show`/`status`, `--json doctor`, or detached JSON launch receipt.
JSON mode is opt-in, supports only the documented commands, and is unavailable
in old installations. Existing commands do not switch to JSON by default.

Closing a CLI stdout pipe early now exits quietly with success instead of a Rust
panic. A pipeline consumer must not interpret that success as completion of a
workload. Use `wait JOB_ID` for a confirmed result: it returns the child's exit
code, 128 + signal on termination, 124 on timeout, or an error for a lost outcome.
A timeout does not stop the job. Exit code 124 can also be a child's actual code;
use final status when that distinction matters.

### API and WebSocket consumers

HTTP remains under `/api/v1`; existing endpoint names, list-array responses,
job-state tags and raw base64 output slices remain supported. The historical
`sequence_start` field is still a byte offset. New `execution` and `monitoring`
metadata is additive; strict decoders that reject unknown fields must be updated.
Python environment paths follow working-directory permissions and may be absent.

WebSocket output events now include `byte_offset` (an integer for recorded output
or null for live-only output), and lagged subscribers can receive
`{"type":"resync"}`. Update exhaustive event decoders to accept `resync` and
ignore future unknown fields. On resync/reconnect, catch up available recorded
bytes from the saved cursor; do not use the event `sequence` as a byte offset.
Null-offset output cannot be replayed from recorded history. See the maintained
[API reference](api.md) and the shipped
[agent API reference](../skills/jobwrap/references/api.md).

Refresh existing browser tabs after the daemon upgrade to load the new client.
The browser now renders ANSI attributes and progress-line edits rather than
showing every control byte literally. It is a bounded log viewer, not a full
terminal emulator; CLI/API retrieval still supplies the recorded raw bytes.

### Storage and downgrade limits

There is no new SQLite schema migration or required database reset. Old job
records load with defaults for new fields, so old jobs can lack provenance and
monitoring details. New jobs also create private `.recovery` journals beside
terminal logs. Recovery output has a separate 512 MiB framed-data per-job limit
and 4 GiB aggregate limit, plus a small lifecycle reserve, in addition to normal
terminal-log storage. Budget disk space for both. Normal new-version job
pruning/deletion removes the associated journal; this does not enable automatic
pruning by default.

Downgrade is not a seamless monitoring handoff: v2 workers cannot reconnect to a
v1 daemon either. Older software may discard the new JSON metadata when it
rewrites a record, and its cleanup does not know about recovery journals. Take a
consistent state/configuration backup using a SQLite-aware backup procedure
before migration if rollback matters. Finish important new jobs before
switching back; restoring a backup does not restore a dead wrapper or its PTY.

## Rust source compatibility

Consumers embedding the workspace crates must also update their source:

- `ClientToDaemon::RegisterJob` now carries `Box<RegisterJob>`.
- `DaemonToClient::JobDetail.job` is now `Option<Box<JobSummary>>`.
- `RegisterJob`, `JobRecord` and `JobSummary` have new metadata fields; update
  explicit struct literals. Saved JSON uses defaults for missing new fields.
- `ServerEvent::Output` includes `byte_offset: Option<u64>`; update constructors
  and exhaustive patterns.
- Protocol enums include new acknowledgement/truncation messages. Extend
  exhaustive matching and implement the new semantics rather than just changing
  the advertised version number.

Boxing changes Rust source types, not the serialized JSON nesting.

## Upgrade sequence

1. With the old installation, record CLI/daemon versions and inventory active
   jobs and their services. Let jobs requiring continuous recording finish, or
   explicitly account for the old-worker monitoring loss described above.
2. Take a consistent backup of configuration and persistent state if rollback
   is needed. Keep workload data and application logs independently available.
3. Install matching new application and installed skill packages. Confirm the
   CLI's `--version` and the companion daemon binary's `--version`; on Debian the
   daemon binary normally lives at `/usr/libexec/jobwrap/jobwrapd`.
4. When the monitoring interruption is acceptable, run:

   ```sh
   jobwrap daemon restart
   jobwrap --json list
   ```

5. Check the serving daemon's version/build, refresh browser tabs, and check old
   surviving workloads through their own readiness/logs or user-service status.
   Launch future long-running tasks with `jobwrap run -d -- COMMAND` to use new
   worker recovery. Do not duplicate an old workload solely because its record
   says `disconnected` or `lost`.
