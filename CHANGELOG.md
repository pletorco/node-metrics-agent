# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [0.11.1] - 2026-12-11

### Fixed

- Preserve host-owned filesystem MBeans when configuration reload removes or re-adds a monitored
  path. Discard the agent's registration record after its MBean is deregistered. (#97)
- Collect cgroup CPU usage and throttling only from the process's verified cgroup v1 or v2
  membership. Report unavailable values and reset rate baselines when membership or statistics
  are missing. (#98)
- Track independent sample timestamps for disk and network I/O. After a failed read, calculate
  rates across the full interval between valid samples to avoid spurious spikes. (#99)

### Security and build

- Update Gradle to 9.9.4, which fixes GHSA-586q-8676-p43g and GHSA-882j-w269-vr32 and includes the
  prior 9.9.2 security fixes. Update the JDKs used in CI and release builds to the November security
  updates, and refresh build and test dependencies.
- Update the shared Trivy scanner to 0.77.0. Retry an invalid or stale vulnerability DB from the
  official upstream registry before marking a scan incomplete.
- Preserve Java 11 and later support, existing JMX domains and Prometheus metric names, and the
  packaged runtime dependency set.

## [0.11.0] - 2026-11-17

### Upgrade notes

- Update copied exporter rules to include the new refresh-engine health metrics and cgroup identity
  labels on PID and PSI metrics. Exporter 1.6.0 is verified to apply these labels; 1.0.1 remains
  scrape-compatible but does not distinguish cgroup identities. Apply `rate()` before aggregating
  across cgroup labels. Existing JMX domains and `pletor_*` metric names remain unchanged.
- Agent initialization is attempted once per loaded agent class. The first `-javaagent` option owns
  configuration; repeated options/entry calls do not retry or replace an engine. Thread-set startup
  failure disables refresh until the cause is fixed and the host JVM restarts; both mode MBeans
  report `BYPASS` rather than false health.
- Memory, PID and cgroup PSI re-resolve membership on a 60-second TTL, then use the next scheduled
  poll. Counters describe the new group without carrying old totals forward. CPU starts a fresh
  throttling window on a detected path change. Separate MBeans/getters are not a transaction.
- Configuration is limited to 64 KiB, filesystem registrations to 256 partitions, and collector
  input/hierarchy sizes have explicit limits. Rejected reads use unavailable/last-good semantics;
  see `docs/COLLECTOR-INPUT-LIMITS.md` and the runbook before upgrading unusual deployments.
- Java 11 and later remain supported; builds use JDK 21. Runtime dependencies are unchanged.

### Added

- `RefreshEngineState`, `RefreshEngineRunning`, `RefreshWorkerCount` and
  `RefreshEngineStartFailureCount` on the observability MBean, with example exporter mappings and
  an inactive/missing-worker alert. Never-polled tasks become stale after startup grace and their
  configured interval, including after failed startup.
- `CgroupVersion` and `CgroupPath` on PID and PSI MBeans; cgroup exporter rules refresh dynamic
  identity labels rather than retaining old cached rule results.

### Fixed

- Prevent agent threads from inheriting application thread-local callbacks and values.
- Initialize once under repeated/concurrent entry, preserve host-owned MBeans, and schedule only
  successfully registered collectors.
- Preserve running collector ownership across removal/re-registration, so a blocked old collector
  cannot consume replacement workers or disappear from stuck/failure/staleness diagnostics.
- Gate dispatcher/worker activation on complete thread-set startup; roll back partial starts and
  cancel queued pending work without host waits, joins, or automatic retry threads.
- Detect same-size/same-mtime configuration edits and atomic replacements through bounded checksum
  polling. Suppress duplicate parsing/application and recover from missed/overflow/unrelated events.
- Follow v1/v2 cgroup migration while the old group remains readable, resolve v1 memory/PID
  controllers independently, recompute ancestor limits, and reject unavailable/invalid membership
  without substituting the root or retaining an expired binding.

### Soak validation

- Add weekly/opt-in Java 11 and 21 soak checks comparing control and enabled packaged agents,
  with real HTTP scrapes, recurring config/collector failures, resource/overhead budgets and
  retained time-series/environment/diagnostic artifacts. Keep expensive checks outside normal CI.

### Reliability and tests

- Bound procfs/sysfs/cgroup streams by total bytes, bytes per line and row count before decoding
  or retaining their contents. Bound block-device enumeration, interface-cache admission, mount
  snapshots and cgroup ancestor traversal. Reject partial cgroup hierarchy evaluations.
- Expose `InputLimitExceededCount`, document per-source limits and unavailable/last-good recovery,
  and run small-heap packaged host tests with `ExitOnOutOfMemoryError`. Compare normal and large
  mount/interface input CPU, allocation and latency with the unchanged agent.

- Preserve the application's global JUL and JMX initialization choices, including config warnings
  and setup delayed beyond 10 seconds. Discover an existing Runtime/OperatingSystem MBean server
  without creating the platform singleton; keep collectors dormant until one is available.
- Send agent diagnostics to stderr on a private daemon with a 256-record queue and bounded output
  lines, without invoking application JUL handlers. Expose diagnostic losses as `DroppedLogCount`
  and verify blocked/throwing output and delayed/no-JMX startup in separate host JVMs.
- Redirect the packaged SnakeYAML internal logger (including its Java 9+ variant) to the private
  diagnostic bridge so constructing the parser cannot initialize JUL or System.Logger.

- Disable read-triggered refresh before MBean publication, including filesystem additions during
  reload and engine startup failures. Expose unavailable filesystem capacity until the first poll.
- Guard launcher task creation as well as thread startup. Drop failures on the JVM startup thread
  without logging; verify missing launcher helpers and blocked stderr in bounded host JVM tests.
- Cap config reads at 64 KiB before allocation/parsing, limit YAML nesting and reject collection
  aliases. Verify last-good config preservation after hostile input and later recovery.
- Preserve in-flight collector state across interval reloads; a blocked collector can no longer
  occupy additional workers after cadence changes. Add combined config/collector/JMX failure
  and recovery coverage, failing async readiness assertions and per-class coverage floors.

### Security

- Gate PRs and release publication on complete runtime/tooling scans, with reviewed expiring
  exceptions. Verify release candidate commit, policy, checksums and identical packaged/scanned
  SBOMs before publishing. Share the reviewed Trivy version across all security workflows.
- Monitor main's full dependency inventory and the published release SBOM daily, retaining separate
  identities and deduplicating finding/failure/recovery alerts. Add scan freshness monitoring,
  maintainer triage policy and expiring, exact-match security exceptions.
- Pin the Trivy scanner and check its official stable releases during CVE workflow runs. Notify
  once per newer version using a GitHub issue, including versions whose notification was closed.
- Expand security scans to resolved runtime, test and build-tool dependencies, including the
  formatter, and check Gradle vendor advisories even when they have no CVE number. Keep the
  packaged SBOM scoped to runtime dependencies. Scans always run and reject incomplete reports,
  missing packages, unavailable sources and stale vulnerability databases.

## [0.10.1] - 2026-11-16

### Security

- Update Gradle to 9.9.1 to address GHSA-3cfg-jpcr-gfp3, GHSA-gqrr-4j89-5267 and
  GHSA-pcp8-98xm-c6pr in the build environment.
- Align build plugin dependencies to Jackson 2.22.3 (CVE-2026-89407, CVE-2026-89425,
  CVE-2026-91776 and CVE-2026-91777) and Guava 33.7.2-jre (CVE-2026-102554).
- Patch the pinned google-java-format formatter's Guava dependency to 33.7.2-jre without
  changing formatter behavior.
- Update Checkstyle to 14.4.0 to replace vulnerable transitive dependencies affected by
  CVE-2025-48734, CVE-2025-48924, CVE-2026-64607, CVE-2026-54399, CVE-2026-54428,
  CVE-2025-67030 and CVE-2026-102554.

These changes secure build tooling. The packaged runtime dependency remains SnakeYAML 2.7,
and the agent continues to support Java 11 and later.

### Build and CI

- Update Gradle to 9.9.1, CycloneDX to 3.5.1, Spotless to 8.11.0 and the Gradle Wrapper
  validation action to v6. The Java 11 target and pinned google-java-format version are preserved.
- The release workflow publishes the `CHANGELOG.md` section of the released version as the GitHub
  release notes (`scripts/release-notes.sh`); a release without a section fails before the build,
  and CI fails a version bump that has no section.

## [0.10.0] - 2026-10-01

Breaking changes to know before upgrading: the JMX domains are now `kr.pletor.*` (were
`co.pletor.*`), so an exporter configuration copied from an earlier version exports none of the
agent's metrics until it is updated (see "Upgrading From 0.9.0 Or Earlier" in `RUNBOOK.md`), and a
counter whose source is unavailable is now absent instead of `-1` (a JMX client reads `null` or
finds no attribute). Prometheus series names (`pletor_*`, and `<attribute>_total` for counters on
exporter 1.x) do not change.

### Added

- Priority 3 metrics of the metrics roadmap:
  - `SystemCpuUserTicks`, `SystemCpuNiceTicks`, `SystemCpuSystemTicks`, `SystemCpuIdleTicks`,
    `SystemCpuIrqTicks`, `SystemCpuSoftIrqTicks` on `CpuMetrics`: the remaining cumulative modes of
    the aggregate `/proc/stat` line, read at no extra cost.
  - `SystemOomKillTotal` on `kr.pletor.node:type=MemMetrics` (`/proc/vmstat`, host-wide) and
    `MemoryOomKillTotal` on `kr.pletor.cgroup:type=MemMetrics` (`memory.events` / `memory.oom_control`).
    A kill of the JVM itself is not reliably visible on Kubernetes; see `RUNBOOK.md`.
  - `SystemOpenFileHandles` and `SystemMaxFileHandles` on `FdMetrics` (`/proc/sys/fs/file-nr`).
  - `kr.pletor.proc:type=MemoryMapMetrics`: `MemoryMapCount` (lines of `/proc/self/maps`, counted as
    raw bytes: about 32 ms at 60,000 mappings) and `MaxMemoryMapCount` (`vm.max_map_count`),
    refreshed once a minute in the low-priority lane.
- Disk operation and I/O time counters, `kr.pletor.node:type=DiskIoMetrics`, from
  `/proc/diskstats` and summed over the same leaf devices as the disk byte counters: completed
  reads and writes, time spent reading and writing, busy time (`io_ticks`), weighted busy time, I/O
  in flight and the number of devices. Rates give IOPS, latency, utilization and queue length.
- Network error and TCP health counters, `kr.pletor.node:type=NetworkMetrics`: receive/transmit
  errors and drops (same interfaces as the byte counters) and, from `/proc/net/snmp` and
  `/proc/net/netstat`, TCP segments sent, retransmitted and in error, failed connection attempts,
  established-connection resets, current connections, listen overflows and drops, and
  retransmission timeouts. Each source is read independently.
- JVM process figures, `kr.pletor.proc:type=ProcessMetrics`, from `/proc/self`: resident set size
  and its peak, anonymous, file and shared parts, swap, native thread count, and the bytes read
  from and written to storage. Context switches are not exposed because `/proc/self/status`
  reports them for the main thread only.
- `CgroupCpuLimitCores` on `kr.pletor.node:type=CpuMetrics`: the effective CPU limit of the
  container in cores (CFS quota over period; the tightest finite limit of the cgroup and its
  ancestors, like `MemoryLimitBytes`; `-1` when unlimited or unavailable). With
  `CgroupCpuUsageNanosTotal` it gives CPU use as a share of the limit. Read from `cpu.max` (v2) or
  `cpu.cfs_quota_us` / `cpu.cfs_period_us` (v1).
- Swap metrics. `kr.pletor.node:type=MemMetrics`: `SwapTotalBytes` (`0` without swap), `SwapUsedBytes`
  and the cumulative counters `SwapInPagesTotal` / `SwapOutPagesTotal` (from `/proc/vmstat`
  `pswpin` / `pswpout`; a missing `/proc/vmstat` is `-1`, not a failure).
  `kr.pletor.cgroup:type=MemMetrics`: `SwapUsageBytes` and `SwapLimitBytes` for the container's own
  cgroup (v2 `memory.swap.current` / `memory.swap.max`; v1 derived from `memsw`; `-1` when swap is
  not accounted). Exporter rules updated for the page counters.
- Pressure stall information (PSI) metrics: `kr.pletor.node:type=PressureMetrics` (from
  `/proc/pressure`, host-wide) and `kr.pletor.cgroup:type=PressureMetrics` (the container's own
  `cpu.pressure`, `memory.pressure` and `io.pressure`, cgroup v2). For CPU, memory and I/O, each
  with `some` and `full`: the kernel's 10-second average in percent (`*Avg10`) and the cumulative
  stalled time in microseconds (`*TotalMicros`, a counter for `rate()`). `-1` when PSI is
  unavailable. Exporter rules updated for the totals.
- `kr.pletor.cgroup:type=PidsMetrics`: `PidsCurrent` and `PidsLimit` from the `pids` controller
  (the tightest finite `pids.max` of the cgroup and its ancestors, with the count of that level;
  cgroup v1 reads the `pids` hierarchy next to `memory`). At the limit the JVM fails with "unable to
  create native thread".
- `MemoryMaxEventsTotal` (`max` in `memory.events`, `memory.failcnt` on v1) and
  `MemoryHighEventsTotal` (`high`, v2 only) on `kr.pletor.cgroup:type=MemMetrics`: the container
  hitting its memory limit, which precedes an OOM kill. Read from the file already used for
  `MemoryOomKillTotal`, so no extra read.
- `src/main/resources/prometheus_alerts_example.yml`: example Prometheus alerting rules for the
  agent's health, memory, CPU and I/O, network and resource limits. A test checks that every metric
  name in it is one the example exporter rules produce, and that every MBean attribute has a
  `@JmxMetricHint` and an exporter rule of the matching type.

### Changed

- **Breaking:** the JMX domains are now `kr.pletor.node`, `kr.pletor.cgroup`, `kr.pletor.proc` and
  `kr.pletor.agent` (were `co.pletor.*`), and the Java package and Maven group are `kr.pletor`
  (`kr.pletor.nodemetrics.agent.AgentLauncher` is the `Premain-Class`). The `-javaagent` jar path
  and the Prometheus series names (`pletor_*`) do not change, but an exporter configuration copied
  from an earlier version matches nothing and exports no agent metrics until its `co.pletor.`
  patterns become `kr.pletor.`: `sed -i 's/co\.pletor\./kr.pletor./g' pletor-node-metrics.yml`.
  Update any JMX client, dashboard or script that reads the MBeans directly in the same way.
- The regular metrics now refresh on 3 worker threads (was 1), and, like the filesystem lane, a
  task is never queued again while its previous run is still queued or running. Before, one hung
  `/proc` or cgroup read blocked every regular metric, and its queued copies then filled the queue
  until the engine dropped everything (`BYPASS`). Now a hung task occupies one worker, is skipped
  (`DroppedCount`) and shows in `StuckTasks`, and the overload mode is left to a genuinely full
  queue.

### Fixed

- With the Prometheus JMX exporter 1.x, a cumulative counter that reads `-1` (source unavailable:
  no PSI, no cgroup, an old kernel) typed as `COUNTER` makes the **whole scrape fail** (HTTP 500,
  "counters cannot have a negative value"; checked with 1.0.1 and 1.6.0), hiding every metric of the
  target; 0.9.0 still reported `-1`. The agent now reports an unavailable counter as **absent**
  (`null` over JMX, skipped by the exporter; it appears once the source becomes available) instead
  of `-1`. This affects all 50 cumulative counters (those of 0.9.0 and the ones added in this
  release) of `CpuMetrics`, `IoRates`, `DiskIoMetrics`, `NetworkMetrics`,
  `PressureMetrics`, `ProcessMetrics`, `OsRuntimeMetrics` and the memory `MemMetrics` beans; gauges
  keep `-1`, and the agent's own `kr.pletor.agent` counters are unchanged. The example rules keep
  the counters typed `COUNTER`, so exporter 1.x exposes them as `<attribute>_total` exactly as
  before (series names do not change). An attribute whose value is `null` is also left out of the
  MBean's attribute list until it has a value, because exporter 1.6.0 fails the whole scrape with a
  `NullPointerException` on a `null` value in an MBean that a rule customizes with
  `attributesAsLabels`. **Note for JMX clients:** a counter attribute can be `null` or not listed.
  See "Unavailable values and the exporter" in `RUNBOOK.md`; a test rejects a counter getter that
  is not a boxed `Long`.

### Build and CI

- CI scrapes the shaded jar through real JMX exporters (1.0.1 and 1.6.0, jars pinned by SHA-256)
  with `scripts/exporter-scrape-test.sh`, which requires HTTP 200, the agent's series, `_total`
  counters and no negative counter.

## [0.9.0] - 2026-09-29

Behavior changes to know before upgrading: MBeans appear about 0.5 s after `main()` starts (up to
5 s when no MBeanServer exists yet), `INFO` log lines appear about 10 s after startup, the ratio
gauges describe a 2 s window instead of 500 ms, and file descriptors are counted every 30 s.

### Added

- Setting `refresh_interval_seconds` (1-60, default 2): how often CPU, memory, cgroup memory and
  I/O rates are refreshed in the background.
- Cumulative counters so rates can be computed over any time range with Prometheus `rate()`:
  `SystemCpuTotalTicks`, `SystemCpuIoWaitTicks`, `SystemCpuStealTicks`,
  `CgroupCpuThrottledPeriodsTotal`, `CgroupCpuThrottledTimeNanosTotal`, `CgroupCpuUsageNanosTotal`
  on `co.pletor.node:type=CpuMetrics`, and `DiskReadBytesTotal`, `DiskWriteBytesTotal`,
  `NetRxBytesTotal`, `NetTxBytesTotal` on `co.pletor.node:type=IoRates`. The existing ratio and
  per-second gauges are unchanged, but they only describe the last refresh window (2 s by default).
- `MemoryWorkingSetBytes` on `co.pletor.cgroup:type=MemMetrics` (exported as
  `pletor_cgroup_memmetrics_memoryworkingsetbytes`): cgroup usage minus inactive file cache, from
  `memory.stat` (`inactive_file` on v2, `total_inactive_file` on v1). `MemoryUsageBytes` includes
  reclaimable page cache and overstates memory pressure for page-cache-heavy workloads.
- Filesystem metrics now refresh on a separate background lane (3 worker threads) with at most one
  queued or running instance per task. Previously a single worker served every metric, so one
  blocked `statvfs` (dead NFS mount) froze all metrics and pushed the engine into `BYPASS`.
- `StuckTaskCount` and `StuckTasks` on `co.pletor.agent:type=Observability` report tasks whose
  refresh has been running for more than 30 seconds.
- `FailingTaskCount` and `FailingTasks` on `co.pletor.agent:type=Observability`, and a throttled
  WARNING log, so failed metric refreshes are visible. Previously beans absorbed read failures
  silently, so `ErrorCount`/`SinkFailureCount` stayed at 0 and staleness was reset by failed polls.

### Changed

- Metrics are refreshed by background threads, never by a scrape. CPU, memory, cgroup memory and
  I/O rates were refreshed every 500 ms, about 30 times per 15 s scrape; they now follow
  `refresh_interval_seconds` (values are at most 2 s old by default). The ratio gauges (I/O wait,
  steal, cgroup throttling) and `*BytesPerSec` now describe the last 2 s window instead of 500 ms,
  which is less noisy; the counters are unchanged. Measured engine work over 20 s: 168 refreshes
  before, 44 with the default.
- Refresh tasks have individual intervals: file descriptors every 30 s (or `refresh_interval_seconds`
  if larger), filesystem and OS runtime every 10 s, OS info every 5 min. This reduces the cost of
  counting file descriptors on brokers with very many open files (about 1.3 ms at 5,000 and 9 ms at
  15,000 open descriptors per count).
- Overload modes are derived from the critical lane only. Skipped runs of a hung background task
  are counted in `DroppedCount` (once per refresh interval) but do not change the mode.
- `MaxTaskStalenessMs` now means "milliseconds behind schedule" (time since last success minus the
  task's interval), so healthy tasks stay near 0 regardless of interval. A task that never
  succeeds is now counted from its registration time instead of being ignored.
- Task success/failure history is preserved across configuration reloads.
- Metric beans share a common `AbstractRefreshingMetric` base class instead of eight copies of the
  same refresh/poll boilerplate.
- `CpuMetrics` reads only the aggregate line of `/proc/stat` instead of every line, and resolves the
  location of the cgroup `cpu.stat` once a minute (or after a read failure) instead of on every
  poll. About 16% less time per poll on a 4-core host; the saving grows with the CPU count.
- `fsmetrics_max_partitions` is capped at 256; larger values were accepted up to `Integer.MAX_VALUE`,
  so a typo could register an unbounded number of MBeans and refresh tasks. A larger value is now
  lowered to 256 with a warning.

### Fixed

- The agent can no longer take the application down or stall it at startup:
  - The `Premain-Class` is now `AgentLauncher`, a tiny class without static state that starts one
    daemon thread and returns. Previously a failure while initializing `MetricsAgent` (e.g. a
    missing class after the agent jar was replaced during a deployment) aborted the whole JVM
    (exit 134) before the application started, and the initialization ran on the application's main
    thread: about 370 ms versus about 57 ms now (10 ms without the agent). The MBeans now appear
    shortly after `main()` starts.
  - Agent threads had no uncaught-exception handler, so an `Error` escaping one of them was passed
    to the application's default handler, which many applications use to exit the JVM. Every agent
    thread now has its own handler, and the dispatcher, workers and config watcher survive any
    `Throwable` (the watcher restarts itself with backoff).
  - Startup is split into independent steps; one metric that fails to initialize is skipped and the
    rest still start.
  - The agent no longer creates the JVM-wide `java.util.logging` `LogManager` or the platform
    MBeanServer ahead of the application. An application that sets `java.util.logging.manager` or
    `javax.management.builder.initial` from `main()` had those settings silently ignored when the
    agent got there first (reproduced with a custom `LogManager`). Records below `WARNING` are now
    held back for 10 s (keeping their time) and `WARNING`+ are published at once; when no
    MBeanServer exists yet the agent waits up to 5 s for the application to create it.
- `MemoryLimitBytes` is now the effective cgroup limit: the tightest finite limit of the cgroup and
  its ancestors. Previously a container without its own limit inside a limited Kubernetes pod (or
  with a limit larger than the pod's) reported `-1` / an unreachable value, so limit-based alerts
  and ratios were wrong.
- Applying a configuration no longer blocks on an unresponsive filesystem. The `stat` calls made
  for configured paths run on bounded probe threads with a 2 s per-call and 5 s per-apply budget;
  a path that does not answer is still registered (and then reported as a stuck task) instead of
  freezing the caller. At startup the caller is the application's main thread, so a dead NFS mount
  listed in `fsmetrics_paths` could previously delay JVM startup indefinitely.
- `CgroupCpuThrottledCount` is a per-window delta but was declared and exported as a counter. It is
  now a gauge (metric type only; the value is unchanged).
- Network throughput is no longer inflated on container hosts: only interfaces backed by a real
  device are summed (bridges, veth pairs, VLANs and bond masters are skipped). Inside a container
  network namespace, where the only interface is virtual, all non-loopback interfaces are summed.
- Config reloader no longer re-parses and re-applies the configuration that was already applied at
  startup.
- Config file is read once per load, so the parsed content and its checksum always match.
- Unknown config keys (e.g. typos like `fsmetric_paths`) now log a warning instead of silently
  falling back to defaults.
- Timer-driven config reload checks back off exponentially after failures in watch mode too;
  file events still retry immediately.
- Refresh cadence uses a monotonic clock, so wall-clock jumps no longer block or hasten refreshes.
- `IoRates` no longer skips rate calculation forever when `System.nanoTime()` is zero or negative.
- `CgroupCpuThrottledRatio` returns 0 for idle windows instead of keeping the previous value.
- Refresh engine no longer stays in `DEGRADED` forever: intentional low-priority drops are not
  counted as overload, so the mode returns to `NORMAL` once the queue drains.
- Config watcher no longer creates the config directory in the host application's working
  directory; it polls until the directory appears.
- Filesystem MBeans are now registered for paths containing `, = : * ?` (ObjectName value quoting).
- `init-config` / `init-kafka-config` quote paths that YAML would otherwise misread (`#`, `: `, ...).

### Build and CI

- Upgraded `org.cyclonedx.bom` from 1.10.0 to 3.4.1 and moved the SBOM configuration to its new API:
  `includeConfigs` is now set on `cyclonedxDirectBom`, `cyclonedxBom` aggregates it and writes
  `build/reports/bom.json` through `jsonOutput`, and `schemaVersion` uses `org.cyclonedx.Version`.
  Left at the plugin defaults, the SBOM would have listed 56 components (test and build tooling)
  instead of the one runtime dependency that ships in the jar. The SBOM is otherwise equivalent
  (same component, CycloneDX 1.5, same dependency graph); the root component's purl and `bom-ref`
  now use the plugin's `?project_path=` form, and license texts are no longer embedded (SPDX ids
  are kept), which shrinks it from 16.8 KB to 3.3 KB.
- Source is formatted with google-java-format through Spotless (`spotlessCheck` runs in `check` and
  CI, `spotlessApply` fixes). The one-off reformatting commit is listed in `.git-blame-ignore-revs`.
- Checkstyle warnings reduced from 321 (main) / 602 (test) to 0 and capped by a ratchet
  (`maxWarnings = 0`), so any new warning fails the build. `MBean` is an allowed abbreviation in
  names (required by the JMX Standard MBean convention); the fixes are Javadoc, blank lines,
  `final` locals and a few private or test-only renames. No public API changed.
- Optional signed build provenance for release jars, in a separate job that only runs when the
  repository variable `ATTEST_RELEASE_ARTIFACTS` is `true` (see `CONTRIBUTING.md`).
- Compile with `--release 11` so the Java 11 API is enforced, not just Java 11 bytecode. This
  immediately caught `Stream.toList()` (Java 16) in tests.
- CI runs the tests on Java 11 and 17 (`-PtestJavaVersion`) in addition to the Java 21 build, and
  smoke-tests the shaded jar as a `-javaagent` on Java 11, 17 and 21 (`scripts/smoke-test.sh`). The
  smoke test covers the CLI, MBean registration, refresh pipeline health, that the agent creates
  no files in the application's working directory, that a broken agent jar cannot stop the
  application from starting, and that the agent does not initialize the `LogManager` or the
  platform MBeanServer before the application does.
- `shadowJar` no longer depends on `test`; CI and the release workflow run `check` explicitly.
- Release workflow verifies the tag before building, runs `check` and the smoke test, and publishes
  a `SHA256SUMS` file next to the jar and SBOM.
- CI validates the Gradle wrapper, cancels superseded runs, and jobs have timeouts.
- Added Dependabot for GitHub Actions and Gradle.

### Documentation

- Clarified that the agent registers JMX MBeans and does not expose an HTTP metrics endpoint by
  itself.
- Added Prometheus JMX exporter usage guidance.
- `RUNBOOK.md` documents how the agent is isolated from the application, the refresh intervals and
  the startup timing of MBeans and log lines.

## [0.8.0] - 2026-06-20

### Changed

- Reintroduced the project as `node-metrics-agent` under Pletor Co., Ltd.
- Changed Java package namespace to `co.pletor.nodemetrics`.
- Changed Maven group to `co.pletor`.
- Changed JMX domains to `co.pletor.node`, `co.pletor.cgroup`, `co.pletor.proc`, and `co.pletor.agent`.
- Changed Prometheus JMX exporter example metric names to the `pletor_*` prefix.
- Reset the public project version to `0.8.0`.
- Replaced legacy CI/release configuration with GitHub Actions.
- Added Apache-2.0 licensing and public contributor/security documentation.

### Preserved

- Fail-open JVM agent startup behavior.
- Bounded async refresh engine with `NORMAL`, `DEGRADED`, and `BYPASS` modes.
- Runtime filesystem metric config reload.
- Agent self-observability MBeans.
- CLI config generation commands.
