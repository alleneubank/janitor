# janitor SPEC

`janitor` exists to stop development processes from surviving after their owner
has gone away. This happens in layered tools such as Claude Code, zmx, shells,
Tilt, and `serve_cmd` resources: one layer can die without running a graceful
teardown, while child processes keep running under `launchd` or another
subreaper.

The solution is a small wrapper. It starts the target command in a new process
group, watches for owner-death signals, and by default captures the live
descendant snapshot before teardown to drain the resulting drain set with
`SIGTERM -> grace -> SIGKILL`. `--pgroup-only` explicitly limits teardown to
the original child process group.

## Domain Model

- **Janitor**: the `janitor` process.
- **Original parent**: `janitor`'s parent PID captured before spawning the child.
- **Child process group**: the process group created for the target command;
  the only group Janitor signals wholesale.
- **Drain mode**: the default `snapshot` mode or the `pgroup-only` opt-out.
- **Live descendant snapshot**: the PPID-linked closure rooted at the direct
  child, captured while its ancestry is live and before Janitor sends the first
  teardown `SIGTERM`. It includes only processes whose captured identity and
  PPID chain prove that they descend from the direct child at that point.
- **Escaped descendant**: a member of the live descendant snapshot that is not
  in the child process group, including one that called `setsid()`. Janitor
  handles an escaped descendant as an identity-verified individual process,
  never by signaling its current process group.
- **Drain set**: the original child process group plus the individually handled
  escaped descendants in the live snapshot. Its liveness governs escalation.
- **Process identity**: the PID together with platform-specific evidence that
  the PID still denotes the captured process. On Linux, numeric enumeration is
  only a lead: Janitor acquires a stable `/proc/<pid>` process reference before
  reading the PPID, start-time, and PGID process-table record that proves
  ownership. It retains that reference or a pidfd provably bound to the same
  record for liveness and `pidfd_send_signal`; a pidfd opened after an unbound
  numeric snapshot is not identity evidence. If the process exits or its PID is
  recycled between enumeration and stable-handle acquisition, Janitor rejects
  the record rather than accepting a replacement. On macOS, Janitor captures
  start time and immediately re-reads
  `(pid, start_time)` before each individual `kill(pid, signal)`; a mismatch is
  skipped and diagnosed. macOS exposes an unavoidable validation-to-`kill`
  TOCTOU: PID reuse after the re-read and before `kill` cannot be atomically
  excluded without a stable signal handle. Other BSD platforms retain
  process-group-only teardown and do not advertise descendant draining.
- **Incomplete discovery**: failure to obtain or validate a complete snapshot.
  It is diagnosed, does not prevent original-group cleanup, and never expands
  the signal target set by guesswork.
- **Controlling terminal**: the terminal `janitor` inherits on standard input
  when launched interactively; its foreground process group governs keyboard
  input and terminal-generated signal (`Ctrl-C`/`SIGINT`) delivery.
- **Death trigger**: parent PID change, watched-path disappearance,
  watched-PID exit, or `TERM`/`INT`/`HUP` delivered to `janitor`.
- **Grace window**: bounded delay after `SIGTERM` before `SIGKILL`.
- **Release artifact**: a versioned archive containing the `janitor` binary,
  README, LICENSE, and checksum material for GitHub Releases.
- **Ad-hoc signature**: a credential-free Mach-O code signature that detects
  post-signing byte changes without asserting an Apple-verified developer
  identity.
- **Package-manager distribution**: installation through a hash-verifying CLI
  such as Nix or mise, which does not model browser-downloaded, quarantined app
  distribution.
- **Stable release**: the latest non-draft, non-prerelease GitHub Release
  selected by GitHub's `releases/latest` endpoint.
- **Build metadata**: the package version (from `build.zig.zon`) and the short
  git commit the binary was built from, injected at build time and surfaced by
  the version command so a deployed binary can be matched to its source.

## Requirements

- **REQ-JANITOR-001**: The CLI accepts
  `--watch-path PATH`, `--watch-pid PID`, `--grace-ms MS`, `--poll-ms MS`, and
  requires `--` before the command.
- **REQ-JANITOR-002**: The child command runs in a new process group whose PGID
  is the child PID.
- **REQ-JANITOR-003**: If the original parent PID changes, `janitor` tears down
  the child process group.
- **REQ-JANITOR-004**: If the watched path is missing, `janitor` tears down the
  child process group.
- **REQ-JANITOR-005**: `TERM`, `INT`, and `HUP` delivered to `janitor` request
  the same process-group teardown.
- **REQ-JANITOR-006**: Teardown sends `SIGTERM` to the child process group,
  waits through the grace window, and sends `SIGKILL` if any group member still
  exists.
- **REQ-JANITOR-007**: The grace check observes process-group liveness, not only
  the direct child PID.
- **REQ-JANITOR-008**: If the direct child exits by itself while descendants are
  still in the child process group, `janitor` drains the remaining group before
  exiting.
- **REQ-JANITOR-009**: `janitor` exits with the direct child's status when the
  child status is available, encoding signal deaths as `128 + signal`.
- **REQ-JANITOR-010**: On macOS/BSD, parent exit, child exit, watched-path
  deletion, watched-PID exit, and shutdown signals are watched through `kqueue`.
- **REQ-JANITOR-011**: On Linux, parent exit, child exit, watched-path deletion,
  watched-PID exit, and shutdown signals are watched through `epoll` over
  `pidfd`, `signalfd`, and `inotify`.
- **REQ-JANITOR-012**: Supported event backends do not wake periodically while
  idle; timeout waits are used only for the configured teardown grace window.
- **REQ-JANITOR-013**: When `janitor`'s standard input is a terminal, `janitor`
  transfers terminal foreground ownership (`tcsetpgrp`) to the child process
  group after the child is spawned, so an interactive child receives keyboard
  input and terminal-generated signals (`Ctrl-C`) directly rather than through
  `janitor`'s grace-windowed teardown; `janitor` restores the previously
  foreground process group before it exits. When standard input is not a
  terminal, `janitor` leaves terminal state untouched.
- **REQ-JANITOR-014**: If the `--watch-pid` PID exits, `janitor` tears down the
  child process group.
- **REQ-JANITOR-015**: `janitor --version`, `janitor -V`, and the `janitor
  version` subcommand print the package version and the build-time short git
  commit (`janitor <version> (<sha>)`) to standard output and exit 0. The
  version is single-sourced from `build.zig.zon`; the commit degrades to
  `unknown` when built outside a git checkout.
- **REQ-JANITOR-016**: The Claude Code plugin manifest version in
  `plugin/.claude-plugin/plugin.json` equals the package version in
  `build.zig.zon`; `zig build check-plugin-version` enforces the two versions
  stay in sync.
- **REQ-JANITOR-017**: By default, teardown uses snapshot mode: Janitor captures
  the live PPID-linked descendant closure rooted at the direct child before any
  teardown `SIGTERM`, then drains the resulting drain set.
- **REQ-JANITOR-018**: `--pgroup-only` opts out of descendant snapshotting and
  restores process-group-only teardown.
- **REQ-JANITOR-019**: Janitor completes the initial live descendant snapshot
  before signaling `SIGTERM`; descendants already reparented before that point
  are outside this recovery guarantee.
- **REQ-JANITOR-020**: Janitor preserves the original child process-group fast
  path and is the only process group it signals wholesale. It individually
  signals each identity-verified escaped descendant; it never signals every
  process group represented by the snapshot.
- **REQ-JANITOR-021**: Before accepting an individual Linux descendant, Janitor
  acquires a stable process reference and reads the PPID, start-time, and PGID
  process-table record that proves its ancestry through that reference. Janitor
  retains that reference, or a pidfd it has proven is bound to the same record,
  for liveness and `pidfd_send_signal`; opening a pidfd after reading an
  unbound numeric `/proc/<pid>/stat` snapshot does not satisfy this requirement.
  A record is rejected and diagnosed when the process exits or its PID is
  recycled between numeric enumeration and stable-handle acquisition. On
  every platform that supports descendant discovery, a child-to-parent edge is
  accepted only when the parent's identity was captured before the child's
  final PPID read and is unchanged when revalidated after that read; a numeric
  PPID without this binding is incomplete and cannot authorize a signal.
  On
  macOS, Janitor captures start time and immediately re-reads
  `(pid, start_time)` before `kill(pid, signal)`, skipping and diagnosing a
  mismatch. macOS cannot atomically eliminate the validation-to-`kill`
  TOCTOU, so a reuse after revalidation and before `kill` remains an explicitly
  documented platform limit. Other BSD platforms retain process-group-only
  teardown and do not advertise descendant draining.
- **REQ-JANITOR-022**: Before forced teardown, Janitor performs a bounded
  resweep to narrow the snapshot-to-signal spawn race. A resweep may add only a
  process whose ancestry is proven from a still-matching captured identity and
  whose new child-to-parent edge carries the same before/after parent-identity
  binding as the initial snapshot.
- **REQ-JANITOR-023**: Incomplete ancestry discovery emits a clear diagnostic
  and still drains the original child process group. It never blocks that
  cleanup or broadens the guessed individual signal set. On macOS, where an
  unprivileged user cannot read the identity of another user's process,
  discovery is incomplete only when such a process could be a descendant: its
  numeric parent links lead to a captured process, or cannot be followed to
  launchd. A resweep also stays silent about a process it can identify inside
  the original group, because the forced signal to that group reaches it. It
  still diagnoses a process outside that group that a surviving descendant
  started after launchd adopted the survivor. Those links decide only whether to emit the diagnostic; they never
  authorize a signal. A captured process that has exited but is not yet reaped
  is gone, not unverifiable. The separate
  process-group membership walk proves only whether a live non-zombie member
  remains in the original PGID; an unavailable membership walk is diagnosed
  and conservatively drained, while unrelated ancestry gaps do not prevent the
  retained-zombie fast path.
- **REQ-JANITOR-024**: Janitor decides TERM-to-KILL escalation from liveness of
  the full drain set, not only the original child process group or direct child.
- **REQ-JANITOR-025**: Descendant-aware teardown preserves the direct child's
  exit status as Janitor's exit-status contract when that status is available.
- **REQ-JANITOR-026**: Janitor advertises snapshot descendant draining only on
  platforms where discovery, identity validation, individual signaling, and
  their native verification meet these requirements; unsupported backends retain
  no silent partial descendant-drain claim. On FreeBSD, OpenBSD, NetBSD, and
  DragonFly, observing child exit reaps the group leader; Janitor then latches
  numeric group signaling off rather than risk a recycled PGID, accepting any
  remaining group cleanup breadth it can no longer safely provide.
- **REQ-JANITOR-027**: When teardown starts, Janitor writes one line to standard
  error naming its cause before any other teardown diagnostic:
  `janitor: teardown trigger=<trigger> <subject>`, where the trigger and
  subject are `parent-exit original_parent=<pid> current_parent=<pid>`,
  `watch-pid pid=<pid>`, `watch-path path="<escaped path>"`,
  `signal signal=<TERM|INT|HUP>`, or `child-exit pid=<child pid>` when the
  direct child exits while its group still has members. A run that ends
  without teardown writes no such line.
- **REQ-JANITOR-028**: Janitor writes standard error and standard output at the
  position it shares with the supervised command, never at an offset of its
  own, so saving either to a regular file keeps all earlier output. Each
  teardown diagnostic up to 4096 bytes is one write, so output the command is
  still producing cannot split it.
- **REQ-RELEASE-001**: The repository provides a local macOS release script that
  builds `ReleaseSafe`, applies a credential-free ad-hoc signature, packages
  README and LICENSE beside the binary, extracts the archive, and verifies the
  extracted binary with strict code-signature validation.
- **REQ-RELEASE-002**: Release automation requires no Apple signing identity,
  certificate, password, private key, notarization credential, or other secret.
- **REQ-RELEASE-003**: The macOS release script supports a dry-run mode so
  maintainers can validate the exact build, signing, packaging, extraction, and
  verification commands without credentials or filesystem mutation.
- **REQ-RELEASE-004**: Release archive names include the package version and
  target platform, and each archive has a SHA-256 checksum file.
- **REQ-RELEASE-005**: GitHub Actions creates draft GitHub Releases for version
  tags with prebuilt archives for common Linux and macOS targets.
- **REQ-RELEASE-006**: GitHub Actions delegates macOS packaging to the local
  release script, and only attaches archives whose extracted binaries pass
  strict ad-hoc signature verification.
- **REQ-RELEASE-007**: Release artifacts are built for hash-verifying CLI and
  package-manager installation. Browser/Finder distribution of quarantined
  archives is outside the supported release contract.
- **REQ-INSTALL-001**: `install.sh` defaults to the latest stable GitHub Release
  and selects the archive matching the host operating system and CPU
  architecture.
- **REQ-INSTALL-002**: `install.sh` verifies the downloaded archive against its
  release SHA-256 sidecar before installing the binary.
- **REQ-INSTALL-003**: `install.sh` keeps source installation available as an
  explicit fallback for maintainers and unsupported platforms.
- **REQ-PLUGIN-001**: A Claude Code plugin registers a PreToolUse(Bash) hook
  that rewrites the command to run under `janitor`, requiring no per-command
  user action.
- **REQ-PLUGIN-002**: The hook re-injects a shell (`bash -c '<orig>'`) so shell
  operators (`&&`, `|`, `;`) in the original command are preserved (janitor
  execs an argv after `--`, not a shell string).
- **REQ-PLUGIN-003**: A per-session lock file keyed by `session_id` exists
  before any wrapped command runs (janitor tears down immediately if
  `--watch-path` is missing at startup) and is passed via `--watch-path`.
- **REQ-PLUGIN-004**: SessionEnd deletes the lock as a best-effort clean-exit
  teardown; correctness does not depend on it firing.
- **REQ-PLUGIN-005**: The hook fails open -- on any error, unsupported platform,
  or missing `janitor`, the original command runs unmodified.
- **REQ-PLUGIN-006**: The hook does not double-wrap an already-`janitor` command
  and skips configured read-only/trivial patterns.
- **REQ-PLUGIN-007**: The plugin resolves the `claude` session PID (ancestry
  walk, `comm == "claude"`) and passes it via `--watch-pid`, since neither
  parent-PID nor SessionEnd is reliable on a hard session kill.
- **REQ-PLUGIN-008**: In a worktree-isolated Claude Code session (`EnterWorktree`
  or `--worktree`), the hook passes the command through unmodified. Claude
  Code's isolation guard refuses any wrapper that hands a shell a `-c` string,
  so wrapping there would block the command rather than supervise it. The hook
  detects isolation from the latest `worktree-state` record in the session
  transcript (`transcript_path` in the hook input); a missing or unreadable
  transcript keeps the wrapping behavior.

## Invariants

- Janitor snapshots the live PPID-linked descendant closure before any teardown
  `SIGTERM` unless `--pgroup-only` was selected.
- Janitor signals only the child process group wholesale. It signals escaped
  descendants individually only after its platform identity procedure succeeds:
  Linux binds the ancestry-proving PPID, start-time, and PGID process-table
  record to the stable handle used for liveness and `pidfd_send_signal`; a
  pidfd acquired after an unbound numeric record is rejected. macOS
  immediately re-read the captured `(pid, start_time)` before `kill(pid,
  signal)` and skip a mismatch. macOS retains the documented
  validation-to-`kill` TOCTOU; other BSD platforms retain process-group-only
  teardown.
- Discovery failure or an unverifiable descendant never prevents cleanup of the
  original child process group and never broadens the target set by inference.
- The bounded resweep adds only descendants with a still-proven, live ancestry.
- Grace and forced-teardown decisions observe the full drain set.
- `janitor` blocks `SIGTTOU` around `tcsetpgrp` so reclaiming the controlling
  terminal from a background process group cannot stop `janitor`.
- Cleanup logic is idempotent; `ESRCH` while signaling means the group already
  or individually verified target already drained.
- A platform that cannot retain the child zombie never sends a numeric group
  signal after observing and reaping that group leader.
- Parent death is detected as `getppid() != original_parent`, not
  `getppid() == 1`.
- Release automation has no signing or notarization secrets to read, print, or
  persist.
- The macOS binary verified after archive extraction is byte-identical to the
  binary packaged in that archive.
- A GitHub Release remains draft until a maintainer reviews the generated
  artifacts.

## Non-Goals

- No lifetime ownership, continuous fork tracking, daemon, launchd agent,
  cgroup manager, or persistent process registry.
- `janitor` does not allocate a pseudo-terminal or proxy child I/O; it only
  transfers foreground ownership of the controlling terminal it already
  inherited on standard input.
- No Windows support in this implementation.
- `--poll-ms` remains accepted for CLI compatibility, but it is not the idle
  wait mechanism on supported event backends.
- No recovery guarantee for ancestry already reparented before the teardown
  snapshot; it is not recoverable through a PPID snapshot alone.
- No defense against a supervised process adversarially evading teardown, such
  as `setpgid`-ing back into the zombie-led original group after an empty
  membership observation and forking inside the teardown window. Janitor
  supervises cooperative-but-messy processes; a descendant actively working
  to escape cleanup is out of scope (ratified 2026-07-17).
- Darwin group-membership enumeration may count an unreaped zombie member as
  live because XNU's `proc_listpids` walks `zombproc` too. The error is in
  the conservative direction only: an occasional unnecessary grace wait,
  never a broadened signal set.
- No claim that Darwin/BSD can atomically bind `kill(pid, signal)` to the
  captured start-time identity; their validation-to-`kill` TOCTOU is an
  unavoidable native-platform limit.
- No claim that FreeBSD, OpenBSD, NetBSD, or DragonFly can continue original
  group cleanup after their child-exit observation reaps the group leader;
  numeric PGID signaling stops at that point to prevent reuse misdelivery.
- No Developer ID identity, Apple notarization, Gatekeeper approval, signed
  macOS `.pkg`, or browser/Finder distribution contract.
- No Windows binary release until the implementation supports Windows process
  supervision semantics.

## Acceptance Criteria

- [x] `janitor -- sh -c 'exit 7'` exits with status 7.
- [x] `janitor --version`, `janitor -V`, and `janitor version` print the
      `janitor <version> (<sha>)` banner and exit 0.
- [x] Deleting `--watch-path` kills a TERM-ignoring descendant with `SIGKILL`.
- [x] Sending `SIGTERM` to `janitor` kills a TERM-ignoring descendant with
      `SIGKILL`.
- [x] Parent process exit kills a TERM-ignoring descendant with `SIGKILL`.
- [x] Killing a `--watch-pid` process kills a TERM-ignoring descendant with
      `SIGKILL`.
- [x] `zig build test` runs unit tests and the e2e process tests.
- [x] `zig build fmt` passes.
- [x] Supported platforms use kqueue/epoll event waits instead of idle polling.
- [x] Process-tree unit tests prove that an old descendant process-table record
      whose numeric PID is recycled before stable-handle acquisition cannot add
      the unrelated replacement—even when the acquired stable handle names that
      replacement—to the drain set. (Verified by the `src/process_tree.zig`
      unit suite.)
- [ ] With a controlling terminal, the child process group becomes the
      terminal's foreground process group after spawn, and the original
      foreground process group is restored after teardown.
- [ ] Non-terminal standard input leaves terminal foreground state untouched
      (the `sh`-based teardown e2e tests keep passing unchanged).
- [x] Local macOS release automation has a syntax check and dry-run path that
      proves credential-free ad-hoc signing and archive-roundtrip verification.
- [ ] Draft GitHub Release automation builds ReleaseSafe archives for common
      Linux and macOS targets with SHA-256 checksums.
- [x] `install.sh` defaults to the latest stable GitHub Release asset, verifies
      checksums, and installs the selected binary.
- [x] Release documentation describes the package-manager distribution boundary
      and credential-free ad-hoc signature verification.
- [x] `janitor cc-hook pretooluse` rewrites a Bash command under `janitor` and
      fails open on malformed input.
- [x] The Claude Code plugin manifest and hooks JSON are valid and register the
      expected hooks.
- [x] Default teardown snapshots a live `setsid()` descendant before TERM and
      drains it with the full drain set.
- [x] `--pgroup-only` retains process-group-only teardown and leaves an escaped
      descendant outside Janitor's drain set.
- [x] An identity mismatch or PID-reuse candidate is skipped and diagnosed;
      the original group still drains. (Verified by the unit and e2e suites.)
- [x] Incomplete discovery is diagnosed without broadening individual signal
      targets, and bounded resweep admits only proven live descendants.
      (Verified by the unit and e2e suites.)
- [x] Acceptance evidence includes the unit and e2e suites executed natively
      on each advertised snapshot descendant-drain platform: macOS and Linux.
      (macOS run recorded in traceability; Linux run recorded in
      `.rl/results/native-linux-verify-d21bee5.md`.)

## Risk Classification

- **HIGH — widened process-signal authority and public CLI/default behavior:**
  REQ-JANITOR-017 through REQ-JANITOR-026 make descendant-aware teardown the
  default, add the public `--pgroup-only` opt-out, and authorize individual
  process signals outside the original child process group. Signal safety and
  the documented platform limits are implementation gates.
- **PLAN gate:** The widened signal authority and public default/CLI change are
  ratified for REQ-JANITOR-017 through REQ-JANITOR-026, subject to their
  signal-safety invariants, acceptance criteria, and independent review gate.
  This SPEC is the durable approval record for this HIGH-risk change.

## Test Traceability

- REQ-JANITOR-001: `src/root.zig` parse tests.
- REQ-JANITOR-002, REQ-JANITOR-004, REQ-JANITOR-006,
  REQ-JANITOR-007: `src/e2e.zig` `testWatchPathKillsProcessGroup`.
- REQ-JANITOR-005, REQ-JANITOR-006, REQ-JANITOR-007:
  `src/e2e.zig` `testSignalKillsProcessGroup`.
- REQ-JANITOR-003, REQ-JANITOR-006, REQ-JANITOR-007:
  `src/e2e.zig` `testParentDeathKillsProcessGroup`.
- REQ-JANITOR-014: `src/root.zig` parse tests, `src/e2e.zig`
  `testWatchPidKillsProcessGroup`.
- REQ-JANITOR-027: compiled-binary `src/e2e.zig`
  `testWatchPathKillsProcessGroup`, `testWatchPidKillsProcessGroup`,
  `testParentDeathKillsProcessGroup`, and `testSignalKillsProcessGroup` (TERM,
  INT, HUP) each require exactly one trigger line naming the trigger and its
  subject; `testTrivialExitSkipsGraceWindow` requires empty standard error when
  no teardown runs; `src/root.zig` `teardown trigger line keeps an escaped path
  and the child-exit subject on one line each`.
- REQ-JANITOR-028: compiled-binary `src/e2e.zig`
  `testStderrFileKeepsEveryLine`, with the command still writing to the same
  standard error file when teardown starts. The `cc-hook` standard output
  writer has no automated coverage.
- REQ-JANITOR-015: `src/root.zig` `versionLine` test, `src/e2e.zig`
  `testVersionCommand`.
- REQ-JANITOR-016: `src/check_plugin_version.zig` and `zig build
  check-plugin-version`.
- REQ-JANITOR-009, REQ-JANITOR-025: `src/e2e.zig` `testNormalExit` and
  `testTrivialExitSkipsGraceWindow`, which preserves a direct child's exit
  status while proving its retained PGID-reservation zombie does not consume
  the teardown grace window or emit diagnostics.
- REQ-JANITOR-010, REQ-JANITOR-011, REQ-JANITOR-012: `src/root.zig` watcher
  backend selection, plus native and cross-target builds.
- REQ-JANITOR-009, REQ-JANITOR-010: `src/e2e.zig`
  `testChildExitObservedUnderProcessTableContention` (macOS), which fails
  when a kqueue supervisor misses a child exit announced before the child is
  waitable; `src/root.zig` test "Darwin stop reports leave the child running
  and terminal reports keep their status".
- REQ-JANITOR-013: `src/e2e.zig` `testInteractiveForegroundHandoff`.
- REQ-RELEASE-001, REQ-RELEASE-002, REQ-RELEASE-003, REQ-RELEASE-004:
  `scripts/release-macos.sh`, `sh -n scripts/release-macos.sh`, and
  `scripts/release-macos.sh --dry-run --target aarch64-macos`.
- REQ-RELEASE-005, REQ-RELEASE-006, REQ-RELEASE-007:
  `scripts/test-release-automation.sh` and `.github/workflows/release.yml`.
- REQ-INSTALL-001, REQ-INSTALL-002, REQ-INSTALL-003: `install.sh`, `sh -n
  install.sh`, `JANITOR_INSTALL_DRY_RUN=1 ./install.sh`, and
  `JANITOR_INSTALL_FROM_SOURCE=1 ./install.sh`.
- REQ-PLUGIN-001, REQ-PLUGIN-002, REQ-PLUGIN-006: `src/cc_hook.zig` `decide`,
  `matchesSkip`, `buildWrappedCommand`, and `singleQuoteEscape` tests; plus
  `plugin/hooks/hooks.json`.
- REQ-PLUGIN-003, REQ-PLUGIN-004: `src/cc_hook.zig` `lockPathForBase` test and
  `cc-hook session-end` lock deletion; plus `plugin/hooks/hooks.json`.
- REQ-PLUGIN-005: `src/cc_hook.zig` `parsePreToolUse` lenient/defaulting tests
  and the fail-open `main`; plus `plugin/hooks/hooks.json`
  (`janitor cc-hook ... 2>/dev/null || true`).
- REQ-PLUGIN-007: `src/cc_hook.zig` `resolveClaudePidWalk` and `isShellComm`
  tests.
- REQ-PLUGIN-008: `src/cc_hook.zig` `worktreeStateFromTranscript` tests,
  compiled-binary `src/e2e.zig` `testCcHookWorktreeIsolationPassthrough`, and
  the live-CLI `scripts/cli-e2e.sh` (`sh -n` in CI; sessions run on demand).
- REQ-JANITOR-017, REQ-JANITOR-019, REQ-JANITOR-020, REQ-JANITOR-024,
  REQ-JANITOR-025: compiled-binary `src/e2e.zig`
  `testWatchPathDetachedDescendant` default-mode and `--pgroup-only` coverage,
  which each require Janitor to preserve the direct child's SIGTERM status.
- REQ-JANITOR-018: `src/root.zig` `parse defaults to snapshot draining and
  accepts pgroup-only` and compiled-binary `src/e2e.zig`
  `testWatchPathDetachedDescendant` opt-out coverage.
- REQ-JANITOR-021, REQ-JANITOR-022, REQ-JANITOR-023:
  `src/process_tree.zig` identity-validation, PID-reuse, bounded-resweep,
  incomplete-discovery, unrelated-process-exclusion, and `parent identity
  binding rejects recycled parent slots` and `group membership walk distinguishes
  disappearance from unavailable entries` table-driven unit coverage; Darwin
  parent-link coverage in `processes that cannot be descendants leave discovery
  complete`, `a possible descendant that could not be bound leaves discovery
  incomplete`, and `resweep warns about a survivor's later child only when no
  signal reaches it`; Darwin zombie classification; Darwin
  kernel-filtered membership enumeration coverage for retained-zombie-only,
  another member, and enumeration failure; Linux-native
  `native current-process target liveness uses retained linux handle` coverage;
  plus
  `src/root.zig` `discovery plan executes original-group cleanup and reports
  limitations`, which executes the production plan with a recorder and captures
  incomplete/capture-failure diagnostics, and `stale descendant identity from
  completed discovery is diagnosed`, which captures the stale-identity
  diagnostic from the production reporter; `group membership is independent
  from ancestry completeness`, `membership unknown after child exit drains
  without latching the group dead`, and `membership complete with only retained
  zombie preserves immediate reap fast path`, which exercise the distinct
  ancestry and group-membership decision seams.
- REQ-JANITOR-022: compiled-binary `src/e2e.zig`
  `testWatchPathTermEscapeDescendant` proves a descendant captured in the
  original group can call `setsid()` from its TERM handler, be rediscovered
  from its retained identity during the bounded resweep, and be individually
  drained after the original group dies. `src/root.zig`
  `escaped captured target escalates individually while the original group
  remains live` additionally proves the resweep-unavailable planner path
  retains a live, escaped captured target for individual KILL alongside the
  original-group KILL; its identity-mismatch companion proves that stale
  identities are diagnosed and skipped.
- REQ-JANITOR-026: `src/root.zig` `discovery plan executes original-group
  cleanup and reports limitations` proves that unavailable discovery reports a
  limitation while retaining group cleanup; `README.md` documents that Linux
  and macOS are the only advertised snapshot-drain platforms and that other
  BSD platforms remain group-only and stop numeric group signals after reaping
  a child leader. `nix develop -c zig build -Dtarget=x86_64-linux`,
  `-Dtarget=x86_64-freebsd`, and `-Dtarget=x86_64-netbsd` compile-check the
  platform backends; Linux e2e runs natively, while FreeBSD and NetBSD are not
  native-verified here because they are deliberately not advertised
  descendant-drain platforms.
