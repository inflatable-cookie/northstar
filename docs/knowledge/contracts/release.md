# Release

A release is an annotated Git tag, `v<x.y.z>`, on a `main` commit whose
`VERSION` and `CHANGELOG.md` name that version. Versions follow semantic
versioning. Releases run through Effigy's release pipeline (`[release]` in
`effigy.toml`). Between releases, skills install from `main`.

Northstar records unreleased changes as changelog fragments; the convention
and adoption steps are the skill's
([references/adopt.md](../../../skills/northstar-docs/references/adopt.md)). Each
change adds one file under `changelog.d/` and `[Unreleased]` stays empty.
`effigy qa:docs` runs `check:changelog`, which fails on malformed fragments
and on direct edits to `[Unreleased]`.

Before 1.0, a breaking change updates its callers and removes the superseded
surface in the same change; no shims or aliases. After 1.0, stable
user-visible contracts are preserved by default.

## Steps

1. Merge all release changes to `main` so the working tree is clean on `main`.
2. Preview the release with `effigy release --plan`.
3. Run `effigy release run`. Effigy validates the tree and `changelog.d/`
   fragments, prepares the release commit (`VERSION`, `CHANGELOG.md`, and
   removed fragments), runs the `qa` certify gate, creates and pushes the
   annotated `v<x.y.z>` tag, and pushes the release commit directly to `main`.
   If closeout fails after the tag is published, recover with
   `effigy release receipt` and `effigy release resume <run>` rather than
   re-running blind. (For a `0.x` minor bump that needs an explicit version
   override until `effigy release run --version` lands: set `VERSION`, run
   `effigy changelog:fold --version <x.y.z> --date <YYYY-MM-DD>`, run
   `effigy qa`, merge to `main`, verify that `VERSION` and the new changelog
   heading agree, then create and push the annotated `v<x.y.z>` tag.)
4. Create a GitHub release from the `v<x.y.z>` tag with the version's
   changelog section as its notes.
5. From the tagged checkout, update installed skills with
   `npx skills add . -g` (see [README.md](../../../README.md#install)).
   Remove any skills retired by the release with `npx skills remove <skill> -g`.

## Verify

- For an installation of the full stack, `effigy check:skill-install`
  verifies shared-copy file contents, executable bits and symlinks within
  each skill. It skips `.effigy/` scratch directories. Check separately
  that any harness links resolve to the intended copies.
- `effigy skill run northstar-docs/check-links` succeeds from a consumer
  repository.
- `effigy check:changelog` passes on a fresh checkout.

## Roll back

From a checkout of the previous tag, run `npx skills add . -g` for the skills
you use. Remove skills introduced after that tag with
`npx skills remove <skill> -g`, and restore any retired skills you still use.
Never move a published tag. A fix ships as the next patch.
