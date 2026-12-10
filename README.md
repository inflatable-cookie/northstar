# Northstar

A small stack of agent skills for working on software with coding agents
without explaining the same things every session. Every piece is opt-in, the
skills work in any harness that loads `SKILL.md` folders, and their scripts
need only Python 3.8+ and Git.

Standalone skills work on their own, while the orchestrators (`compass`,
`reframe`, `level-up`) route or compose them — for example, a messy prototype
goes through `reframe` into `level-up`, a slow test suite pairs `prune-tests`
with `tune-tests`, and when a proven bug traces to an owned constraint,
`root-cause` hands off to `zoom-out`.

## The skills

### Orchestrators

- [`compass`](skills/compass/SKILL.md) — read-only router that requires
  `feature-matrix` to break a repository into capabilities and subsystem
  scopes, assesses visible Northstar runs, and recommends which skill to run
  next per scope.
- [`reframe`](skills/reframe/SKILL.md) — re-anchor a project whose structure no
  longer fits its purpose, stress-test and execute coarse structural changes,
  then hand off to `level-up`.
- [`level-up`](skills/level-up/SKILL.md) — chain `hill-climb`, `housekeeping`,
  `red-pen`, `bump-deps`, `prune-tests`, `tune-tests`, `zoom-out`, and
  installed language/domain quality skills into repeatable level-up rounds.

### Direction and critique

- [`take-stock`](skills/take-stock/SKILL.md) — read-only inventory of what a
  project holds, what's stale, and what depends on it before deciding what to
  change.
- [`feature-matrix`](skills/feature-matrix/SKILL.md) — pinned-SHA capability
  matrix and inputs register built from code, docs, and deploy config, with
  validated CSV/Markdown outputs and optional scopes for `compass`.
- [`atlas`](skills/atlas/SKILL.md) — step back and shape a project's
  long-horizon direction.
- [`floorplan`](skills/floorplan/SKILL.md) — read-only architecture critique
  of crate and package boundaries, feature interactions, and how structure
  affects UX.
- [`red-pen`](skills/red-pen/SKILL.md) — review a product or tool for
  overbuilding and recommend what to keep, simplify, or remove.
- [`zoom-out`](skills/zoom-out/SKILL.md) — find and fix narrow fixes and
  workarounds at the constraint they bend around, in triage, change review,
  or an audit.

### Quality, debugging and tests

- [`hill-climb`](skills/hill-climb/SKILL.md) — assess quality or improve a
  codebase, crate, or docs set to a target score.
- [`security-pass`](skills/security-pass/SKILL.md) — defensive code-level
  security review of trust boundaries, input handling, permissions, and secret
  hygiene.
- [`root-cause`](skills/root-cause/SKILL.md) — reproduce a bug, isolate
  variables, and prove the root cause before editing code.
- [`bump-deps`](skills/bump-deps/SKILL.md) — audit dependencies for advisories
  and deprecation, then upgrade to the latest safe versions in reviewable
  batches.
- [`prune-tests`](skills/prune-tests/SKILL.md) — keep only tests anchored to
  intended behaviour.
- [`tune-tests`](skills/tune-tests/SKILL.md) — make a test suite fast,
  parallel, and light on builds, disk I/O, and scratch without weakening
  coverage.
- [`light-speed`](skills/light-speed/SKILL.md) — push a workload against an
  ambitious stretch target (10x–100x), map the levers and compromises, agree
  on a middle ground, and climb against benchmarks.

### Delivery and docs

- [`pr-etiquette`](skills/pr-etiquette/SKILL.md) — human-readable PRs,
  reviews and replies with less agent noise, scored out of 10.
- [`milestone-qa`](skills/milestone-qa/SKILL.md) — run and qualify
  milestone QA against a pinned default-branch SHA from an isolated checkout.
- [`front-door`](skills/front-door/SKILL.md) — product-focused, human-centric
  `README.md` files that explain what the product is rather than narrating the
  code.
- [`northstar-docs`](skills/northstar-docs/SKILL.md) — a lightweight, static
  documentation structure with one owning file per fact, plus link and
  changelog-fragment checks.

### Hygiene and fleet ops

- [`housekeeping`](skills/housekeeping/SKILL.md) — clean up agent litter:
  merged branches, worktrees, orphaned PRs and stray files, without touching
  work in flight.
- [`repo-sweep`](skills/repo-sweep/SKILL.md) — make one mechanical change
  across many repositories, one PR each.

## Install

Install with the [`skills` CLI](https://skills.sh):

```bash
npx skills add inflatable-cookie/northstar
```

This walks you through picking which skills to install, which harnesses to
wire them into, and whether to install globally or in the current project.
If installing selectively, include required dependencies (`compass` requires
`feature-matrix`; `level-up` requires `hill-climb`).

Useful flags:

```bash
# Install a single skill globally
npx skills add inflatable-cookie/northstar --skill red-pen -g

# List available skills without installing
npx skills add inflatable-cookie/northstar --list

# Update installed skills later
npx skills update
```

Without `npx`, copy any folder from `skills/` into `~/.agents/skills/` (or
your harness's skills directory).

## Harness snippet

[`harness/snippet.md`](harness/snippet.md) is opt-in guidance on writing
style, work rhythm and repo hygiene. It's a global instructions snippet rather
than a skill because agents need it in context from the first message — copy
it into your harness's global instructions file (`~/.claude/CLAUDE.md`,
`~/.codex/AGENTS.md`, or equivalent). With a local checkout and Claude Code,
import it instead with `@~/path/to/northstar/harness/snippet.md`.

Everything in the snippet loads in every session, so it stays short. Skills
cost little until used: harnesses load only each skill's name and
description up front, and the full `SKILL.md` when it triggers.

## More

- [Documentation](docs/README.md) — entry point to the repository docs
- [Vision](docs/knowledge/vision.md) — why Northstar exists and what belongs
- [Architecture](docs/knowledge/architecture.md) — how the repository and
  skills are structured
- [Changelog](CHANGELOG.md) — release history

## License

See [LICENSE](LICENSE).
