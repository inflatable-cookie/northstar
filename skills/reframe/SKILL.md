---
name: reframe
description: Re-anchor a prototype, messy or dormant project around its real vision, stress-test and execute coarse structural changes, then run level-up. Use when a project's structure no longer serves its purpose and needs a change of shape.
---

# Reframe

Step back on a prototype, messy, or dormant project whose shape, dependencies,
or assumptions no longer fit — where running `level-up` directly would polish
the wrong design. Reconcile reality with vision, design and stress-test coarse
structural changes, execute them in resumable milestones, then hand off to
`level-up`.

`reframe` orchestrates `take-stock`, `atlas`, and `level-up` rather than
repeating their rules. If `take-stock` or `atlas` is missing, name it and ask
the operator whether to cover that evidence or direction step manually or stop;
if `level-up` is missing, note that the closing quality pass will wait until it
is installed or run separately.

Do not record direction, write to the planning surface, or change code without
explicit operator confirmation at each gate.

## 1. Take stock and choose the route (`take-stock`)

- Run `take-stock` on the repository (or agreed scope) to ground the decision
  in evidence, including stated intent versus reality, stale dependencies or
  methodology, dependents, and work in flight.
- Recommend one route:
  - **Reframe** — the current shape blocks the project's real purpose.
  - **Hand off to `level-up`** — the shape still fits; stop `reframe` and run
    `level-up` instead.
  - **Retire** — the project no longer earns its keep; stop with a retirement
    recommendation.
- Continue only when the operator chooses a reframe. Carry any unresolved
  strategic questions into step 2; reuse direction the operator has already
  confirmed instead of re-asking.

## 2. Nail down the vision (`atlas`)

- Run `atlas` to resolve the open strategic questions, treating existing docs
  and prototype code as evidence to test rather than sunk cost.
- Follow `atlas`'s own rule on recording durable direction only when the
  operator asks. Pause until the direction is confirmed; do not design
  architecture against an unsettled aim.

## 3. Design the target shape and transition plan

- Step back from the current implementation and design the target shape that
  fits the confirmed vision. Reuse any recent `floorplan` critique (or run
  `floorplan`, if installed, when boundary friction isn't yet mapped). Think
  big rather than patching around prototype scars — consider architectural
  boundaries, splitting out reusable libraries or packages, rethinking
  functionality and UX, and replacing stale dependencies, tooling, or
  methodology.
- Keep ambition honest: for each proposed structural change, name the confirmed
  outcome it enables, the smaller viable option, the callers or data it
  affects, and the check that proves the milestone works.
- Map the path from the current revision to the target shape as ordered, coarse
  milestones, accounting for work in flight from step 1. Where consumer
  coverage or migration safety is uncertain, make resolving that uncertainty
  part of the milestone before removal or cutover.
- Note which planning surface the project uses (for example Nucleus, an issue
  tracker, or an existing planning document) so the roadmap is ready to record
  once reviewed.

## 4. Independent critique (second-model review)

- Request a read-only critique against a named revision from a fresh subagent
  running a different strong model. Give it the confirmed vision, a concise
  summary of current state, dependents and in-flight work, and the proposed
  target shape and transition plan.
- If the harness cannot select another model, use a fresh same-model subagent
  or session and say so. If neither is available, surface the missing review
  explicitly at step 5.
- Do not prime the reviewer to agree. Ask for prioritized findings that cite
  evidence, explain the consequence, and propose a concrete change, checking
  for:
  - gaps or contradictions between the vision and the proposed shape;
  - overlooked dependents, constraints, migration risks, or unstated
    assumptions;
  - premature splits or overbuilding versus timid half-measures that leave the
    wrong shape intact;
  - flawed milestone ordering, missing verification checks, or milestones that
    should wait.
- Verify each finding yourself. Fold valid plan changes into the draft roadmap,
  and note any you reject with your reason. Never silently alter the confirmed
  vision — return any proposed change to purpose, audience, constraints, or
  non-goals to the operator before relying on it.

## 5. Confirm, record, and authorize execution

- Present the refined target architecture, ordered milestones, key trade-offs,
  what the independent review changed, and any proposed vision adjustments.
- Confirm three things separately with the operator before acting:
  1. any updates to confirmed direction;
  2. recording the roadmap in the project's planning surface (or where it
     should live if the project has none);
  3. which milestone or slice is authorized to start first, and from which
     revision.

## 6. Execute the coarse reframe

- Start each authorized milestone from an agreed revision in a clean checkout,
  working in coherent, reviewable batches (one branch or PR per milestone or
  agreed slice) rather than one unreviewable rewrite.
- Record each slice's branch or PR, verification result, and next action in the
  project's planning surface so a later session can resume cleanly. On resume,
  check what landed and whether overlapping work changed the plan before
  continuing.
- Update current-state architecture docs as changes land (not ahead of them).
  Pause and check with the operator if implementation invalidates an
  assumption in the plan.
- Focus on getting the new shape, boundaries, and core behaviour right; leave
  detailed cleanup, gate tightening, and idiomatic polish for step 7.

## 7. Harden the new shape (`level-up`)

- Once the remaining milestones have landed (or been explicitly deferred) and
  core behaviour is verified, hand off the reframed revision to `level-up`.

## Report

Give the operator:

- the route and vision decisions (and where durable direction landed);
- the roadmap recorded in the planning surface and what the independent review
  changed (including which model ran it, or that it was skipped);
- milestones landed, deferred, or still open;
- a pointer to the `level-up` scorecard once step 7 completes.
