---
name: tune-tests
description: Make a test suite fast, parallel, and light on builds, disk I/O, and scratch without weakening what it guards. Use when tests are slow, serialised, over-building dependencies, or churning the drive.
---

# Tune tests

Make a test suite fast, parallel, and cheap on builds, disk I/O, and scratch
space without weakening what it guards. Every change must preserve behaviour
coverage and determinism. If a test guards nothing or is coupled to internals,
leave it for `prune-tests` (if installed) rather than optimising dead weight.

## 1. Baseline

- Start from a clean tree and a green suite; fix failing tests first.
- Measure the same command, configuration, and cache state you will re-measure
  later, and record:
  - **Cold build, warm rebuild, and run time** separately.
  - **Slowest tests:** per-test timings from the runner, listing the top
    outliers.
  - **Parallelism:** local and CI worker budgets and any blanket serialisation
    flags (`--test-threads=1`, `--runInBand`, `-p 1`, `#[serial]`, or
    equivalent).
  - **Build and disk footprint:** attribute disk writes before tuning so you
    know whether the suite is actually the culprit, splitting test/fixture
    writes, compiler/build writes, and other host activity (using per-process
    disk I/O counters, or pointing `TMPDIR` at a throwaway sparse image/volume
    and reading its write counter before and after — note that attached disk
    images often ignore ownership, which can make permission-checking tests
    fail from the measurement setup rather than a regression). Record the
    resolved dependency graph, manifest and command feature sets,
    `dev-dependencies`, number of test binaries, bytes written, peak scratch
    size, and files left behind (including gitignored artefacts).

## 2. Find bottlenecks

Focus on what the baseline actually shows:

- **Slow tests:** fixed sleeps, generous timeouts, or coarse polling loops;
  repeated heavyweight setup (migrations, server/browser starts, cold CLI
  spawns) per test instead of shared read-only fixtures or direct in-process
  calls; oversized datasets, matrix/fuzz iteration counts, or
  production-strength crypto/hashing cost factors in unit tests.
- **Forced serialism:** shared mutable globals, process-wide `env` or working
  directory mutations, hardcoded ports or fixed temp paths, shared database
  files, and blanket serial flags kept long after the conflict was fixed.
- **Over-building and feature bloat:** mismatched or wide feature sets across
  workspace packages, `dev-dependencies`, or sibling commands sharing a build
  directory (such as `clippy --all-features` versus `test` or selectors with
  different `-p` package sets) that compile crates in multiple variants or
  pull in large optional subtrees (`full`, extra TLS/compression/ICU/regex
  stacks); heavy test-only dependencies replaceable by stdlib or a small
  helper; many small integration-test crates or binaries (such as separate
  `tests/*.rs` files in Rust) that each link independently.
- **Drive churn:** disk-backed databases, temp files, or copied fixture trees
  where in-memory stores (`:memory:` SQLite, byte buffers, virtual
  filesystems) or reading immutable fixtures in place test the same behaviour;
  nested package installs or sub-builds spawned inside tests; megabytes of
  debug logs or snapshots written on passing runs.
- **Scratch waste:** temp files or caches leaked into `/tmp` or written inside
  the repository tree; oversized binary fixtures or golden blobs; per-test
  build or target directories that duplicate compilation artefacts.

## 3. Optimise in batches

Start with the largest measured bottleneck and work down, landing one category
per commit and running targeted checks after each.

Pause for operator approval before changing a project contract:

- adopting or switching a test runner (such as `cargo nextest` or
  `pytest-xdist`);
- splitting slow end-to-end or integration tests out of the default test
  command into an opt-in tier;
- changing public or shared dependency features that affect downstream
  callers.

Preserve every failure mode each test guards:

- Never delete assertions, narrow edge cases, or silently skip tests for
  speed. When changing an execution boundary, fixture, or test budget
  (subprocess to in-process, disk to `:memory:`, smaller fuzz/property counts),
  name the failure modes it guarded (such as CLI wiring, file locking, or
  persistence), keep a targeted boundary test where needed, and verify the
  cheaper test still fails when that behaviour breaks.
- Replace sleeps and polling with event, channel, or condition waits,
  deterministic clocks, or tight bounded waits.
- Isolate concurrent state — OS-assigned ephemeral ports (`:0`), per-test
  RAII temp dirs, in-memory or per-test schemas, and injected config/cwd —
  then remove blanket serial guards. Keep a narrowly scoped serial guard for
  resources that genuinely cannot be isolated.
- Consolidate dependency feature sets carefully: inspect the resolved
  dependency graph per affected build, preserve intentional feature
  differences rather than enabling the union everywhere, align feature flags
  and package sets across sibling commands sharing a build directory (or use
  a workspace-hack crate where the toolchain doesn't unify features), drop
  unneeded `default-features`, and review lockfile diffs. When merging
  fragmented integration-test binaries, check that tests previously isolated
  by process boundaries do not now share process state.
- Keep non-filesystem tests in memory, read immutable fixtures in place,
  respect the harness-provided `TMPDIR`, and scope every temp directory to
  its test's lifetime so nothing leaks or writes to the workspace. Expect
  tests that check real volume properties (free-space reserves, ownership,
  permissions, sticky or non-writable ancestors, symlinked paths) to need
  real disk rather than a RAM disk or attached image.

## 4. Verify

- Re-measure cold build, warm rebuild, run time, slowest tests, and disk or
  scratch footprint using the same commands and cache states as step 1.
- For dependency or feature changes, rerun affected package-level builds and
  supported CI configurations (including minimal or default-feature builds
  where supported), and test every workspace member a shared lockfile change
  touches.
- For concurrency or timing changes, test under the project's actual local and
  CI worker budgets (accounting for nested workers and shared services),
  stress-repeat the affected tests concurrently, and vary test order where the
  runner supports it.
- Confirm a full test run leaves `git status` clean and leaves no leaked temp
  or gitignored scratch artefacts behind.

## Report

Give the operator:

- before and after measurements (cold build, warm rebuild, run time, slowest
  tests, and disk/scratch footprint);
- parallelism changes, remaining narrowly scoped serial guards, and
  concurrency verification results;
- build, feature-set, and lockfile changes, with the configurations verified;
- any contract changes proposed or approved, and tests left slow with their
  reasons.
