---
name: light-speed
description: Push a workload's performance against an ambitious stretch target (such as 10x–100x), map the levers and compromises required for the extremes, agree on a sensible middle ground, and optimise against benchmarks. Use when a hot path, command, query, or build needs a step-change in latency, throughput, memory, or I/O (for test-suite speed, use tune-tests).
---

# Light speed

Asking for a modest speedup produces timid micro-optimisations. Use an
outrageous stretch target (such as 10x, 50x, or 100x) as a forcing function
to uncover algorithmic and structural levers, measure how close you are to
the physical or algorithmic floor (the speed-of-light limit), surface the
compromises required to reach the extremes, settle with the operator on a
sensible middle ground, and climb toward it against reproducible benchmarks.
(For test-suite speed and scratch footprint specifically, use `tune-tests`,
if installed.)

## 1. Pin the workload, baseline, and invariants

- Name the exact workload, primary metric (wall time, p50/p95 latency,
  throughput, peak memory, bytes written, or binary/bundle size), and
  representative inputs at realistic scale — not toy fixtures.
- Capture a reproducible benchmark command pinning build mode, environment,
  and warm/cold cache state, run it multiple times to record both central
  tendency and spread, and take a profile (CPU, allocations, I/O, locks, or
  query plans) showing where the cost actually goes. Never optimise blind.
- State the **non-negotiable invariants** up front: correctness contracts,
  durability or consistency guarantees, security and validation boundaries,
  and public APIs that must not be broken or bypassed for speed.

## 2. Design for the stretch target

Ask what would have to change to hit the stretch target (e.g. 50x or 100x),
comparing the profile against the physical or algorithmic floor (Amdahl's
law, I/O bandwidth, syscall count, minimum work required).

Group candidate levers into three tiers, estimating each lever's expected
multiplier from the profile (not guesswork) along with its cost:

- **Clean wins:** algorithmic fixes, eliminating redundant work, allocations,
  or round-trips, batching, streaming, indexing, better data layouts, or
  parallelism that preserve every invariant and keep the code clear.
- **Trade-off wins:** changes that spend another resource or add real
  complexity (caching and invalidation, precomputation, memory-for-speed,
  concurrency complexity, lazy paths, or internal format changes).
- **Extreme compromises:** changes needed only for the far end of the stretch
  target (relaxing durability or consistency, skipping validation, `unsafe`
  code, brittle micro-tuning, bespoke formats, or breaking caller contracts).

## 3. Settle the middle ground

Present the baseline, profile breakdown, theoretical floor, and three tiers
in one concise summary. Recommend a **sensible middle-ground target** and
ordered batch plan — taking the clean wins and high-leverage, maintainable
trade-off wins while rejecting unsafe bypasses, broken contracts, and
diminishing-return minutia.

Pause for the operator to confirm the target and approve any trade-offs
before editing code.

## 4. Climb in measured batches

Work from highest profiled leverage down — one lever per commit (or one
measured batch when coupled changes only deliver a gain together) —
re-running repeated trials of the pinned benchmark under the same build,
environment, and cache conditions alongside the test suite after each batch:

- Never bypass validation, authorisation, error handling, durability, or
  safety checks to move a benchmark number.
- Accept a lever only when the improvement clearly exceeds observed run-to-run
  variance, covers the same end-to-end work (without shifting setup or cache
  refresh outside the timed window), and stays within agreed data-freshness
  and secondary-metric limits. Revert any change that fails this bar or whose
  complexity outweighs its gain.
- Don't get bogged down in minutia: stop when the agreed target is reached,
  when remaining levers fall near noise or offer diminishing returns for their
  complexity, or when you hit the real architectural/physical floor — report
  the remaining ceiling instead of churning code for 2% tweaks.
- Check secondary metrics (memory, tail latency, cold start, disk writes,
  binary size) and data freshness for regressions, add tests covering new
  fast paths and edge cases, and keep the benchmark command (or budget check,
  if the project tracks perf budgets) so gains don't silently regress.

## Report

Give the operator:

- the benchmark command, workload, and before/after table (baseline →
  per-batch progression → final result against both the agreed target and the
  stretch target);
- levers landed, levers reverted for insufficient gain, and extreme
  compromises deliberately rejected with their reasons;
- secondary-metric checks and invariant/test verification;
- the remaining bottleneck and theoretical floor if another push is ever
  wanted.
