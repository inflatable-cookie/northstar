# Changelog

All notable changes to Northstar are documented here. Unreleased changes are
fragments in `changelog.d/`, folded into this file when a release is cut.

## [Unreleased]

## [0.14.0] - 2026-12-10

### Changed
- Make `feature-matrix` a required part of `compass`, so `compass` grounds project routing in a current `feature-matrix` and recommends the next skill per approved subsystem scope rather than routing whole repositories without a capability map. Existing `compass` users who install selected skills will need `feature-matrix` installed as well.

## [0.13.0] - 2026-12-08

### Added
- Add the `feature-matrix` skill for building a pinned-SHA capability matrix and inputs register from code, docs, and deploy config, with validated programmatic CSV/Markdown outputs, optional independent review, a launch blind-spot checklist, and optional scope partitioning for `compass`.

## [0.12.0] - 2026-12-08

### Added
- Add `compass` (read-only router recommending which Northstar skill to run now), `bump-deps` (extracted from `level-up` step 6 for standalone dependency auditing and safe upgrades — existing `level-up` users who install selected skills will need `bump-deps` for step 6), `root-cause` (reproduce, isolate, and prove a bug's cause before editing code), `security-pass` (defensive code-level security review of trust boundaries, permissions, and secret hygiene), and `light-speed` (stretch-target performance optimisation push against benchmarks).

### Changed
- Configure `[release]` and `[release.gates]` in `effigy.toml` (raising `minimum_effigy_version` to `0.15.0`) and update `docs/knowledge/contracts/release.md` to run Northstar releases through `effigy release`.
- Tighten cross-skill handoffs (`reframe` with `floorplan`, `floorplan`/`red-pen`/`zoom-out` boundaries, `root-cause` with `zoom-out`, `take-stock` with `housekeeping`, and `level-up` docs/README updates), clarify `floorplan` and `take-stock` trigger descriptions, and group the skill list in `README.md`.

## [0.11.1] - 2026-12-07

### Changed
- Tighten `tune-tests` with field-tested disk attribution (splitting test writes, build writes, and host activity), cross-command feature-set alignment, sparse-volume write-measurement caveats, and real-disk guidance for volume-sensitive tests.

## [0.11.0] - 2026-12-07

### Added
- Add the `tune-tests` skill for making test suites fast, parallel, and light on builds, disk I/O, and scratch without weakening coverage, and wire it into `level-up` after `prune-tests`.

## [0.10.0] - 2026-12-04

### Added
- Add the `floorplan` skill for read-only architecture critiques of crate and package layout, feature interactions, and how structure affects UX.

## [0.9.0] - 2026-12-04

### Added
- Add the `front-door` skill for writing, rewriting, and auditing product-focused, human-centric `README.md` files.

## [0.8.0] - 2026-12-03

### Added
- Add the `reframe` skill for re-anchoring projects whose structure no longer serves their purpose, stress-testing and executing coarse structural changes, and handing off to `level-up`.

### Changed
- Effigy catalogs now describe and group documented tasks and hide internal checks from the default task list.

## [0.7.0] - 2026-11-27

### Changed
- Add a dependency step to `level-up`: once the suite is green, audit for vulnerable, deprecated or unmaintained dependencies and report the ones a bump can't fix with a recommended replacement, then upgrade every dependency to its latest safe version (stable, at least two weeks old, no open advisory). Major bumps go in their own batches, and the operator approves replacements and bumps that reach outside the scope or raise callers' requirements.
- Lower the default `pr-etiquette` review target from 9 to 8, so sound PRs with minor gaps are approved with non-blocking suggestions; let a task brief or the project's agent instructions set the target with a `PR review target: N` line; and have reviewers report through a task system's protocol when it publishes reviews, instead of posting their own.
- Shrink the stack's context footprint: shorter skill descriptions (about 30% smaller, and these load in every session), `pr-etiquette` review and reply guidance moved into `references/` so opening a PR loads half as much, and the harness snippet's copy instructions moved to the README so importing it loads only the guidance.

## [0.6.0] - 2026-11-27

### Added
- Add `housekeeping`, a skill that removes proven-safe merged branches, stale tracking refs and clean agent worktrees, and lists remaining litter (unmerged branches, stale PRs, stashes, stray files) for explicit selection, plus repo hygiene rules in the harness snippet. `level-up` runs it before the baseline.
- Add `pr-etiquette`, a skill for human-readable pull requests, review comments and replies that cuts agent PR noise and uses scores out of 10 for descriptions, review findings and approval.

### Changed
- Teach `red-pen` to respect retained-surface registers and avoid recommending cuts based only on missing callers.
- Extend `level-up` to check for missing or loose language static quality gates (compiler strictness, linters, formatters) and wire up operator-approved gates before the quality pass.
- Apply a review pass across the skills: tighter triggers for `zoom-out`, `take-stock`, `hill-climb`, `red-pen`, `atlas`, `milestone-qa` and `northstar-docs`; a read-only default for `zoom-out` audits; safer setup and production-code handling in `prune-tests`; unanchored readers and floor-based stopping in `hill-climb`; clearer orchestration in `level-up`; and removal of the Northstar-specific `template/README.md` from the docs starter.
- Broaden `zoom-out` to catch single-site workarounds that bend around constraints the project owns (escapes, near-copies, post-hoc fixups, shadow state and similar), add a change-review mode and a shared Fix / Propose / Contain / Leave verdict, and update `level-up` step 7 to match.

### Fixed
- `check-links.py` handles far more real-world Markdown without false alarms or missed links: frontmatter variants, escaped characters, fenced code inside list items, footnotes, nested badge links, stray backticks in tables and lists, `?query` targets, and GitHub's heading and HTML anchor rules. The script's docstring now states what it supports and its known limits.

## [0.5.0] - 2026-11-20

### Added
- Add `milestone-qa` to run and qualify milestone QA against a pinned `main` SHA from an isolated checkout using repository-declared selectors.

### Changed
- Make `hill-climb` scoring consistent across rounds by defining every top-end anchor (7–10), binding scores to verified finding severity, and scoping re-reads to modified or below-target parts.

### Fixed
- Harden `OSError` and flag handling in `check-links.py`, `changelog.py`, and `check-skill-install.py`, strip inline code spans before HTML anchor extraction, and tighten wording in `architecture.md`, `atlas`, and `prune-tests`.

## [0.4.0] - 2026-11-20

### Added
- Add `zoom-out` to identify and replace stacked symptom fixes with lower-level solutions (and catch narrow fixes during triage), and integrate it into `level-up`.

### Fixed
- Fix edge cases in `check-links.py`, `changelog.py`, and `check-skill-install.py`, expand their self-tests, and tighten skill and guardrail wording across the repository.

## [0.3.0] - 2026-11-20

### Added
- Add `level-up` to chain `hill-climb`, `red-pen`, `prune-tests`, and relevant installed third-party quality skills into repeatable improvement rounds.

### Changed
- Replace the manual bash install script in README with `npx skills add` and tighten the repository docs.

## [0.2.1] - 2026-11-19

### Changed
- Use a single fresh reader for small hill-climb scopes and split broader reviews across readers.

## [0.2.0] - 2026-11-19

### Added
- Add `red-pen` to review overbuilt products and tools and recommend what to keep, simplify, or remove.

### Changed
- Give `hill-climb` an assessment mode, a defined baseline, and a clear stopping point for improvement runs.

### Fixed
- Make cross-repository sweeps and docs adoption safer, and fix the link checker and changelog fold on common inputs.

## [0.1.0] - 2026-11-19

### Added
- Added changelog fragments as a canonical feature: each change drops one `<reference>.<type>.md` file in `changelog.d/`, `check:changelog` guards the format and keeps `[Unreleased]` empty, and `effigy changelog:fold` folds the fragments into `CHANGELOG.md` when a release is cut.
- `atlas`, a standalone skill for shaping a project's long-horizon direction with the operator. It records into `docs/knowledge/` and leaves planning to the project's own system.
- `harness/snippet.md`, the opt-in snippet for a harness's global instructions file; it carries the writing style, which moves out of `docs/knowledge/contracts/internal-writing-style.md`.
- The harness snippet gains a work-rhythm section (act rather than report, batch with targeted checks, step back from churn, name the next step or say the work is finished) and a writing rule to keep document and UI text short; it now explains importing it from Claude Code's `CLAUDE.md`.
- `hill-climb`, a skill for raising quality at least one level per run: a fixed rubric rated out of 10 per part plus integration, unanchored independent reads, verification before acting, correctness-first batches, and the rubric kept afterwards as a standing gate for workers and reviewers.
- `prune-tests`, adapted from caldoai/skills (MIT): keep only tests anchored to intended behaviour, with guardrails for the source of intent, which duplicate survives, a commit before deleting, and a coverage comparison after.
- `repo-sweep`, a skill for making one change across many repositories: scope from the fetched default branch, order so nothing breaks between merges, isolated worktrees, targeted checks, one PR per repository.
- `take-stock`, a read-only audit skill: inventory from the fetched default branch, live/stale/dead/unknown with evidence, dependents, and a short report that ends with the operator's decisions.

### Changed
- `atlas` no longer assumes `northstar-docs`: it reads whatever states a project's purpose, and records direction into the knowledge files when the project uses them, otherwise into its planning surface, and asks the operator when neither exists.
- `check-links` is its own script, `scripts/check-links.py`, with its own self-test; the `cut` migration helper and the `cut` catalog task are removed, since no repository still has the layouts it migrated.
- Northstar is a small knowledge-structure skill with a copy-ready `template/`, the link check and changelog fragments. Planning, briefs, papercuts and task state belong to each project's own task system.
- Renamed the docs skill from `northstar` to `northstar-docs` (folder, `name`, and the Effigy catalog alias, now `effigy skill run northstar-docs/<task>`); Northstar itself is the stack.
- `northstar-docs` treats docs as static foundations: `docs/README.md` is the entry point to the docs rather than a current-state page, and knowledge records durable facts and reasons, never status or lists that mirror the code. `references/knowledge.md` is folded into `SKILL.md`.
- The skill's scripts all run on Python 3.8+ with no dependencies. The Effigy catalog is an optional wrapper: every script runs directly.

### Removed
- `bundle-docs/`, `template-bundle/`, the router and modes, the command skills, the working-rules contract, roadmaps, logs, handoffs, lifecycle records, `PAPERCUTS.md`, and the checks that served them. Git keeps them.
- `agents/openai.yaml` from the docs skill; `SKILL.md` frontmatter covers every harness.
- `docs/knowledge/questions.md` from the starter and the skill. Open questions belong in the project's planning system; durable answers go straight into the owning knowledge file.
- Retired concepts: `docs/knowledge/retired.toml`, the `retired-concepts` check and its catalog task. Agents reimplementing retired ideas proved rare enough not to justify the check. `check-links` takes frozen paths from `--frozen` only.
- The `northstar-ui` module and its build, review, brief and design-guidance references. Use a maintained design skill, such as Impeccable.
- Language-quality packages (2026-11-18): the package host, lifecycle, registry, schemas, fixtures, route checks and the `language-quality-pack` contract. Consumer repositories drop their quality profiles and `northstar:*-quality` AGENTS.md blocks. Use a maintained language skill instead, such as BeautifulRust for Rust.
