---
name: compass
description: Assess a repository and visible history of Northstar skill runs to recommend which skill to run next. Use when asked which skill would be most effective now, or when choosing between a targeted skill, hill-climb, level-up, or reframe.
---

# Compass

Read-only router for the Northstar stack. Assess the repository's current
state and any visible history of prior Northstar skill runs, then recommend
the single highest-leverage skill (or short pair) to run *now* — or say
plainly that no skill is needed and normal work should continue. Never start
a recommended skill without the operator's go-ahead.

## 1. Gather lightweight evidence

Check which skills are installed (available skills list) so recommendations
prefer skills the operator has, noting a missing Northstar skill only when it
clearly fits. Don't run full audits — inspect only what is needed to route:

- **Visible skill history:** check recent commits/PRs (`git log`), standing
  `hill-climb` gates or scorecards in `AGENTS.md` or the planning surface,
  `red-pen` retained-surface registers, and `northstar-docs` adoption. Treat
  missing history as unknown, not as proof a skill never ran, and treat prior
  runs or standing scores as one signal among others.
- **Repo signals:** `git status`, branches/worktrees/stray files, manifest or
  dependency age, test suite shape or serial flags, `README.md` clarity, doc
  drift, repeated workaround commits on one flow, or structural friction.
- **Stage and goal:** current project stage (prototype, active development,
  pre-publish, dormant/inherited) and any goal the operator stated.

## 2. Choose the smallest effective intervention

Match the smallest skill that solves the dominant bottleneck. Don't
re-recommend a skill that ran recently unless meaningful churn landed in its
area since then.

- **No skill needed:** no dominant bottleneck is present — keep shipping or
  cut a release (even without a recent `level-up` or standing gate).
- **Targeted standalone skill** when one bottleneck dominates:
  - accumulated branches, worktrees, or stray litter → `housekeeping`
  - lost track of what exists, what's stale, or what depends on it →
    `take-stock`
  - mapping capabilities, implementation evidence, and beta/launch readiness →
    `feature-matrix`
  - unsettled long-horizon direction → `atlas`
  - unexplained bug, regression, or flaky failure → `root-cause`
  - stacked workarounds around an owned constraint → `zoom-out`
  - questionable crate, package, or cross-repo boundaries → `floorplan`
  - suspected overbuilding or dead options → `red-pen`
  - stale, deprecated, or vulnerable dependencies → `bump-deps`
  - brittle/redundant tests or slow/disk-heavy suite → `prune-tests` and/or
    `tune-tests`
  - slow hot path, command, query, or workload needing a step-change →
    `light-speed`
  - weak or stale README / doc drift → `front-door` / `northstar-docs`
  - pre-publish or trust-boundary audit → `security-pass`
  - milestone verification on the default branch → `milestone-qa`
- **`hill-climb` vs `level-up`:**
  - Pick **`hill-climb`** when shape, dependencies, tests, and litter are
    already in reasonable order and you want a quality scorecard or targeted
    floor bump.
  - Pick **`level-up`** when several axes have drifted together (litter,
    dependencies, tests, workarounds, quality) and a coordinated multi-phase
    round beats running skills one by one.
- **`reframe`:** pick when the overall shape fights the project's purpose (or
  a `floorplan` / `take-stock` shows coarse structural debt) so `level-up`
  would polish the wrong design.

When two standalone skills pair naturally (such as `prune-tests` then
`tune-tests`, or `take-stock` then `housekeeping`), name the order and why.
When a `feature-matrix` proposes subsystem scopes, `compass` can route one
approved scope at a time under its normal approval rule.

## Report

Keep it short enough to act on immediately:

1. **Recommended next move:** the single best skill (or short pair) to run
   now, why now, and the concrete evidence from the repo and visible history.
2. **Alternatives (at most two):** a narrower or broader option with its
   trade-off, if the operator prefers a different scope.
3. **Notable skips (only when material):** mention an obvious option you ruled
   out only if it changes the decision (for example, why `hill-climb` instead
   of `level-up`, or why a recently run skill was skipped).

Stop and wait for the operator's go-ahead.
