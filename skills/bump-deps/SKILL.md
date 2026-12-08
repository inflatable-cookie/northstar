---
name: bump-deps
description: Audit dependencies for advisories and deprecation, and upgrade to the latest safe versions in reviewable batches when asked. Use when auditing or updating a project's dependencies.
---

# Bump deps

Audit a scope's dependencies for vulnerabilities, deprecation, yanked releases,
and unmaintained packages, and — when upgrades are requested or authorised by
a calling workflow — update to the latest safe versions in reviewable batches.
An audit-only request is complete after the report.

## 1. Scope and audit

- Work only on the manifests and lockfiles the scope owns; if it owns none,
  stop and say so.
- Run the ecosystem's advisory tooling (such as `cargo deny`, `npm audit`,
  `pip-audit`, or `govulncheck`) for vulnerable, deprecated, unmaintained, or
  yanked dependencies. Where the tool reports only vulnerabilities, check
  registry metadata for the rest, and note any tooling that was unavailable.
- Check for recorded pins (comments, lockfile notes, or docs explaining why a
  dependency is held back) and keep any pin whose reason still holds.

If the operator only asked for an audit, stop here and report.

## 2. Plan the upgrades

- Start upgrades from a clean tree and a green test suite.
- Target each owned dependency — including dev dependencies — to its **latest
  safe version**: a non-prerelease release at least two weeks old with no open
  advisory. A fix for an open vulnerability or yanked release may be newer;
  note that in the report.
- Remediate transitive advisories through the owning direct dependency or
  lockfile resolution rather than adding direct manifest pins for transitive
  packages, unless no owning upgrade exists.

In one message, pause for operator approval on:

- advisories no safe bump can fix (include a recommended replacement or
  mitigation for each);
- any bump that requires a migration outside the scope;
- any bump that raises the toolchain or runtime requirement;
- any bump that raises the dependency floor a published package's callers
  must meet.

## 3. Apply in batches

- Land compatible bumps together in one batch. If the combined batch fails,
  isolate or revert the failing bump while keeping earlier verified work.
- Land each breaking bump (including a `0.x` minor) in its own batch, fixing
  what it breaks and removing workarounds the upgrade made unnecessary.
- Run the test suite after each batch. In a workspace, test every member a
  shared lockfile change touches.
- Re-run the advisory audit after the last batch. Hold any change that leaves
  an unresolved advisory and report it.

## Report

Give the operator:

- compatible and breaking bumps landed (with any security or yanked-release
  exceptions to the two-week cooldown);
- pins kept and their recorded reasons;
- advisories resolved, still open, or awaiting a replacement decision (plus
  any unavailable audit tools);
- any workspace members or external callers affected.
