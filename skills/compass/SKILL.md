---
name: compass
description: Break a repository down through feature-matrix and assess its visible Northstar history to recommend which skill to run next per subsystem scope. Use when deciding which skill would be most effective now, or when routing follow-up work across a project.
---

# Compass

Read-only router for the Northstar stack. Ground every routing pass in a
`feature-matrix` so the repository is broken down into verified capabilities
and subsystem scopes, then recommend the single highest-leverage skill (or
short pair) to run *now* for the active scope — or say plainly that no code
skill is needed and normal work should continue.

`compass` orchestrates `feature-matrix` rather than repeating its rules.
`feature-matrix` is required: if it is not installed, name `feature-matrix`,
tell the operator to install it and re-run `compass`, and stop. Never start a
recommended skill or follow-up wave without the operator's go-ahead.

## 1. Ground in a current `feature-matrix` and approved scopes

`feature-matrix` owns the pinned-SHA inventory, validation, and scope
proposals; `compass` owns scope approval, resumption, pacing, and routing.

- **Check freshness against the target revision:** compare any existing
  `feature-matrix`'s pinned SHA with the revision `compass` is routing. Reuse
  the matrix only when intervening changes leave the active scope, its
  dependencies, and cited evidence valid (and disclose both SHAs when they
  differ). Otherwise regenerate and validate the matrix through
  `feature-matrix` rather than hand-editing rows into a mixed-revision
  artefact.
- **Resolve scopes and approval:**
  - If no current matrix exists, run `feature-matrix` (with proposed subsystem
    scopes and priority waves) and stop for operator sign-off on the scopes
    before routing skills.
  - If a current standalone matrix exists without approved scopes, propose
    subsystem scopes and priority waves from it and stop for operator sign-off
    before routing.
  - For an explicitly requested subsystem or a genuinely small repo, use one
    bounded matrix scope; an explicit operator scope selection counts as scope
    approval when its boundaries match the matrix (approval to run the
    recommended skill stays separate).
  - After refreshing a stale matrix, reuse prior scope approval when the
    refreshed boundaries and wave order still match; otherwise re-confirm.

## 2. Gather scope evidence and visible history

Check which skills are installed (available skills list) so recommendations
prefer skills the operator has, noting a missing Northstar skill only when it
clearly fits. Don't run full audits — inspect only what is needed to route the
active scope(s):

- **Matrix signals (primary):** inspect the active scope's `Code Status`
  (as defined in `feature-matrix`), optional `Launch Severity` and
  `Audit Depth` when present, and any `Blocking Rows` in the Inputs Register.
- **Visible skill history:** check recent commits/PRs (`git log`), standing
  `hill-climb` gates or scorecards in `AGENTS.md` or the planning surface,
  `red-pen` retained-surface registers, and `northstar-docs` adoption. Treat
  missing history as unknown, not as proof a skill never ran, and treat prior
  runs or standing scores as one signal among others.
- **Repo signals:** `git status`, branches/worktrees/stray files, manifest or
  dependency age, test suite shape or serial flags, `README.md` clarity, doc
  drift, repeated workaround commits on one flow, or structural friction in
  the scope.
- **Stage and goal:** current project stage (prototype, active development,
  pre-publish, beta/launch, dormant/inherited) and any goal the operator
  stated.

## 3. Route the smallest effective intervention per scope

Route one approved subsystem scope at a time — or a small approved batch (such
as 2 scopes in parallel) — never an entire matrix at once and never per
individual feature row. Match the smallest intervention that solves the
scope's dominant bottleneck, and don't re-recommend a skill that ran recently
on that scope unless meaningful churn landed since then.

- **No code skill needed:**
  - The scope has no dominant bottleneck — keep shipping or cut a release.
  - The matrix already identifies a straightforward implementation or
    configuration gap (`Missing`, `Partial`, `Misconfigured`, or
    `Built (unwired in deploy)` with a known cause) — recommend ordinary
    implementation or config work rather than a diagnostic skill.
  - The scope is blocked on `Unverified` or `Built (unproved live)` rows —
    name the specific verification evidence still needed.
  - The scope is blocked only on external/ops/credential inputs from the
    Inputs Register — track those in the project's task system.
- **Targeted standalone skill** when one bottleneck dominates the scope:
  - accumulated branches, worktrees, or stray litter → `housekeeping`
  - lost track of stale pieces, dependents, or work in flight → `take-stock`
  - unsettled long-horizon direction → `atlas`
  - unexplained bug, regression, or flaky failure whose cause is still
    unresolved → `root-cause`
  - stacked workarounds around an owned constraint → `zoom-out`
  - questionable crate, package, or cross-repo boundaries → `floorplan`
  - suspected overbuilding or dead options → `red-pen`
  - stale, deprecated, or vulnerable dependencies → `bump-deps`
  - brittle/redundant tests or slow/disk-heavy suite → `prune-tests` and/or
    `tune-tests`
  - slow hot path, command, query, or workload needing a step-change →
    `light-speed`
  - weak or stale README / doc drift → `front-door` / `northstar-docs`
  - pre-publish, auth, privacy, or trust-boundary audit → `security-pass`
  - milestone verification on the default branch → `milestone-qa`
- **`hill-climb` vs `level-up`:**
  - Pick **`hill-climb`** when the scope's shape, dependencies, tests, and
    litter are already in reasonable order and you want a quality scorecard or
    targeted floor bump.
  - Pick **`level-up`** when several axes have drifted together (litter,
    dependencies, tests, workarounds, quality) and a coordinated multi-phase
    round beats running skills one by one.
- **`reframe`:** pick when the overall shape fights the project's purpose (or
  a `floorplan` / `take-stock` shows coarse structural debt) so `level-up`
  would polish the wrong design.

When two standalone skills pair naturally (such as `prune-tests` then
`tune-tests`, or `take-stock` then `housekeeping`), name the order and why.
Track cross-cutting intake and scope progress in the project's task system,
and regenerate the matrix through `feature-matrix` after a wave lands rather
than letting a stale snapshot drive the next wave.

## Report

Keep it short enough to act on immediately:

1. **Matrix and scope:** the pinned `feature-matrix` revision and path (plus
   the routing target SHA when they differ, or whether `feature-matrix` needs
   to run/refresh first), and the active subsystem scope(s) and priority wave.
2. **Recommended next move:** the single best skill (or short pair), ordinary
   implementation/verification step, or task-system follow-up for the active
   scope, why now, and concrete evidence from the matrix rows, repo signals,
   and visible history.
3. **Alternatives (at most two):** a narrower or broader option with its
   trade-off, if the operator prefers a different scope.
4. **Notable skips (only when material):** mention an obvious option you ruled
   out only if it changes the decision (for example, why `hill-climb` instead
   of `level-up`, why a recently run skill was skipped, or why an external
   input blocker belongs in the task system rather than a code skill).

Stop and wait for the operator's go-ahead.
