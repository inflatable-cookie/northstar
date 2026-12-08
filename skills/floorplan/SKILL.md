---
name: floorplan
description: Read-only critique of whether a project's crate, package, module, or cross-repo boundaries fit its product behaviour, feature interactions, and UX. Use when questioning how a codebase or set of connected repositories is laid out or how its structure affects users and callers.
---

# Floorplan

Judge whether a project's layout serves the workflows and behaviours it already
intends to support — not whether it matches a textbook pattern. `floorplan` is
read-only by default; if the operator asks to implement a specific verdict,
carry it out under the project's compatibility rules.

## 1. Scope and ground in the live repo

Match the lens to the repository's shape:

- **Single package:** module boundaries and public API seams.
- **Workspace:** the relevant crate or package edges.
- **Multi-app monorepo:** the affected app or shared workflow and its
  cross-app dependencies.
- **Connected repositories:** when a workflow spans multiple repositories
  (such as an app and a linked library or companion tool), inspect them as one
  system — check what each repo owns, whether the split earns its keep (real
  reuse or release independence), and where cross-repo handoffs, version
  coupling, or duplicated concepts add friction.
- **Library:** judge caller experience (integration, API ergonomics, error
  handling) rather than GUI UX.

Read stated intent first (`README.md`, `docs/knowledge/vision.md`,
`docs/knowledge/architecture.md`, or ADRs if present), then inspect manifests,
public exports, entry points, and dependency edges. Use recent git co-change
history as a lead for hidden coupling when it helps explain a trace.

## 2. Trace real workflows across boundaries

Dependency edges alone rarely explain friction. Pick concrete user or caller
workflows — especially where distinct features meet — and trace them end to
end:

- **Outward (structure → UX):** Follow a workflow from its public entry point
  through each package handoff to the owner of the state or rule. Check where
  internal boundaries force awkward flows, split or repetitive config, raw
  internal errors, or inconsistent behaviour across features that feel like
  one product.
- **Inward (surface → core):** Trace a UI, CLI, or transport convention inward
  to see where surface quirks distort core domain packages or rules.
- **Boundary health:** Along each trace, look for shallow pass-through
  wrappers that add indirection without hiding complexity, premature
  micro-splits, god packages or `common`/`utils` dumping grounds, circular or
  inverted dependencies, and callers reaching into internals.
- **Feature interaction:** Check how features meet in shared state, ordering
  assumptions, competing flags or modes, duplicated concepts, and scattered
  conditionals.
- **Intent versus reality:** Note where the real layout has drifted from
  documented architecture, separating deliberate trade-offs from accidental
  scars.

For each candidate issue, test the counterfactual: what improves for users or
maintainers if this boundary moves, and which callers would have to change?

## 3. Verdicts and report

Skip pattern dogma (such as demanding Clean Architecture or Hexagonal layers
for their own sake). Every finding needs concrete evidence (`file:line`, trace
handoff, dependency edge, or co-change lead) and a real consequence.

Give each finding one verdict:

- **Keep** — an intentional trade-off that earns its place; say why so it
  isn't churned later.
- **Reshape** — tighten a public seam, invert a dependency, or consolidate
  shared state within the current layout.
- **Merge or split** — collapse shallow over-split packages or repos, or
  extract a distinct domain from a god package.

Structure the report:

1. **Overall verdict** on the project's shape: fits well, localized structural
   friction, or the overall layout fights the product's purpose (recommend
   handing off to `reframe`, if installed, instead of patching around it).
   When a finding is really about overbuilt features or localized workarounds
   within a sound layout, point to `red-pen` or `zoom-out` (if installed).
2. **Compact boundary map** only when it clarifies the traces.
3. **Findings ordered by leverage** (highest UX or maintenance friction
   removed first): trace and evidence, consequence, verdict, concrete next
   move, and caller or migration impact.
4. **Unverified areas** (such as external consumers or runtime data) listed
   separately from confirmed findings.
