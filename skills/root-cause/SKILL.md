---
name: root-cause
description: Reproduce a bug, isolate variables, and prove the root cause before editing code. Use when debugging a failure, flaky test, or regression whose cause isn't yet proven.
---

# Root cause

Prove why a failure happens before changing production code. Guessing a fix
and running the test suite until it turns green hides the real defect and
leaves fragile patches behind. When the operator asks only to investigate or
explain a failure, stop after proving the cause; apply a fix only when asked
or authorised by a calling workflow.

## 1. Reproduce first

- Capture the exact failing command, inputs, environment, and observed error
  (not a paraphrase). Redact credentials or tokens before quoting commands,
  logs, or environment details.
- Shrink it to the smallest reliable reproduction — ideally a focused test or
  single command. If the failure is intermittent, record how often it triggers
  and under what conditions (parallelism, load, order, timing, platform) so
  you can tell a real fix from luck.
- Don't edit production code until the failure is reproduced and its mechanism
  is proven. If it cannot be reproduced locally, gather available evidence
  (logs, traces, environment diffs) and report what remains uncertain instead
  of guessing a patch.

## 2. Observe before hypothesising

- Read the full error, stack trace, and logs around the failure, plus recent
  changes (`git log`, `git diff`) in the affected path.
- Trace the actual data and control flow through the code rather than assuming
  how a helper, library, or state transition behaves.
- Check boundary assumptions: config, environment variables, versions, cached
  state, concurrency, and test harness setup.

## 3. Isolate and prove the mechanism

- State one falsifiable hypothesis at a time: "If X is the cause, then
  observing or changing Y will produce Z."
- Narrow the search systematically:
  - **In time:** `git bisect` in an isolated checkout or worktree (so local
    state stays untouched) when a regression appeared between revisions.
  - **In space:** binary-search the pipeline, strip inputs, or add targeted
    instrumentation to locate the exact boundary where expected and actual
    diverge.
  - **One variable at a time:** never stack multiple speculative edits while
    investigating.
- Never blame the environment, framework, or flaky hardware without evidence
  ruling out the code under test.
- You have proven the root cause only when you can trace the causal chain from
  trigger to symptom **and** an observed discriminating probe confirms it. If
  evidence is insufficient, stop and report the uncertainty.
- **Stop after three failed attempts:** if three hypotheses or fix attempts
  fail on the same failure, halt rather than trying a fourth patch — question
  the underlying design assumption and hand off to `zoom-out` or `floorplan`
  (if installed) or escalate to the operator.

## 4. Fix and verify (when asked)

- If the obvious fix at the failing site bends around a constraint the project
  owns, hand off to `zoom-out` (if installed) before patching so the owning
  constraint is fixed instead.
- Apply the minimal, direct fix to the proven cause and remove any temporary
  instrumentation or debug logging.
- Verify against the original reproduction (and repeat-run under the triggering
  conditions if the bug was intermittent).
- Add a regression test anchored to the failure mode — and confirm the test
  fails without the fix and passes with it.

## Report

Give the operator:

- the reproduction (command or test, redacted) and observed symptom;
- the proven root cause with `file:line` evidence and the discriminating probe
  that confirmed it (plus ruled-out leads only if they matter);
- the fix landed (or handed off to `zoom-out`) and the regression test, if a
  fix was requested;
- any remaining uncertainty if the failure could not be reproduced or proven.
