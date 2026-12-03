---
name: reframe
description: Re-anchor a prototype, messy or dormant project around its real vision, plan and execute coarse architectural changes, then run level-up. Use when a codebase has the wrong shape and polishing it in place would waste effort.
---

# Reframe

Step back on a project whose prototype, structure, dependencies, or assumptions
no longer fit what it should be, where running `level-up` directly would polish
code that is the wrong shape. Reconcile vision with reality, design the target
architecture, stress-test the plan with an independent strong model, execute
the coarse changes, and then harden the result with `level-up`.

`reframe` orchestrates `take-stock`, `atlas`, and `level-up` rather than
repeating their rules. If any of those skills is not installed, name it and ask
the operator whether to run that phase manually, skip it, or stop.

Do not change code until the vision and roadmap are confirmed by the operator.

## 1. Take stock and reconcile reality (`take-stock`)

- Run `take-stock` on the repository (or agreed scope) to establish what is
  actually there: shipped surfaces, what's stale or dead, what's in flight,
  and who depends on it.
- Compare stated intent (README, vision docs, agent instructions) against what
  the codebase actually does. Call out where thinking, dependencies, or
  methodology have gone stale.
- Confirm the core question with the operator: what is the point of this
  project now, and is it worth reframing rather than retiring or simply
  tidying?

## 2. Nail down the vision (`atlas`)

- Run `atlas` to settle the project's purpose, audience, core values, desired
  outcomes, constraints, and non-goals.
- Treat existing docs and prototype code as evidence to test, not sunk cost to
  preserve.
- Record the confirmed durable direction in the project's static docs (or ask
  where it should live, per `atlas`). Pause until the operator confirms the
  vision; do not design architecture against an unsettled aim.

## 3. Design the target shape and transition plan

- Step back from the current implementation and design the ideal state that
  matches the confirmed vision. Think big rather than patching around
  prototype scars:
  - **Architecture:** boundaries, splitting out reusable libraries or
    packages, collapsing accidental layers, replacing broken abstractions.
  - **Product and UX:** rethinking functionality, workflows, CLI or API
    surfaces, and interaction models from first principles.
  - **Foundation:** replacing stale dependencies, tooling, or methodology that
    no longer fit.
- Map the path from current state to target state as ordered, coarse
  milestones: what to drop or rewrite cleanly, what to preserve or migrate,
  dependent or compatibility impact, and where the biggest risks sit.
- Identify the project's planning surface (for example Nucleus, an issue
  tracker, or a planning document) so the roadmap is ready to record once
  honed.

## 4. Independent critique (second-model review)

- Hand the confirmed vision, a concise summary of current state and
  dependents, and the proposed target architecture and transition plan to a
  fresh subagent running a different strong model.
- If the harness cannot select a different model, run a fresh independent
  subagent and tell the operator a second model was not available.
- Do not prime the reviewer to agree. Ask it to stress-test the vision and
  plan for:
  - misalignment or gaps between the vision and the proposed shape;
  - overlooked dependents, constraints, migration risks, or unstated
    assumptions;
  - premature splits or overbuilding (extracting libraries or rewriting parts
    that don't earn it) versus timid half-measures that leave the wrong shape
    intact;
  - flawed milestone ordering or missing verification checkpoints.
- Verify the critique's findings yourself. Fold the ones that hold up into the
  vision and plan, and note any you reject with your reason.

## 5. Confirm and record the roadmap

- Present the refined target architecture, ordered milestones, key trade-offs,
  and what the independent review changed to the operator.
- Pause for operator approval before writing to the planning surface or
  changing code.
- Record the approved roadmap in the project's planning surface (or ask where
  it should live if the project has none), and update durable architecture
  docs if the project keeps them.

## 6. Execute the coarse reframe

- Work through the recorded milestones in coherent, reviewable batches — one
  branch or PR per milestone or agreed slice — keeping the project verifiable
  at each checkpoint rather than landing one giant unreviewable rewrite.
- Keep durable docs aligned as major boundaries change. Pause and check with
  the operator if implementation surfaces a discovery that invalidates an
  assumption in the plan.
- Focus on getting the new shape, boundaries, and core behaviour right. Leave
  detailed cleanup, static gate tightening, test pruning, and idiomatic polish
  for step 7.

## 7. Harden the new shape (`level-up`)

- Once the coarse reframe milestones have landed and core behaviour works, run
  `level-up` on the reframed scope to clear leftover litter, cut remaining
  excess, bump dependencies, prune tests, fix workarounds, apply language and
  domain quality skills, and establish a verified quality floor.

## Report

Give the operator:

- the confirmed vision and where durable direction landed;
- the target architecture and roadmap recorded in the planning surface;
- what the independent review surfaced and changed (and which model ran it);
- milestones executed and any deferred or still open;
- the `level-up` scorecard and verified floor.
