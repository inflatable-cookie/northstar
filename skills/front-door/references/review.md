# Review a README

Part of `front-door`; its voice and anti-slop rules apply here too.

Use this rubric both as the private self-check when drafting a README and when
asked to audit or review an existing one.

## Steps

1. **Cold-reader pass:** Read the first screen as a stranger arriving from a
   link. In 10 seconds, can you tell what the product is, who it is for, and
   why it exists without looking at the code?
2. **Verify against reality:** Check every command, flag, prerequisite, path,
   link, badge, and product claim against the live repository (not memory).
   Distinguish confirmed defects (broken primary commands, false claims, dead
   local paths) from evidence you cannot verify in this environment (internal
   URLs, private registries, unreleased installs); note unverified items
   plainly rather than treating them as defects.
3. **Evaluate five dimensions:**
   - **Product clarity** — leads with what the product *is* and the problem it
     solves, not how the code is built.
   - **Concrete proof** — shows the product in action (a legible visual with
     alt text, a contrast, or a working example with output) where useful; a
     single example can cover both proof and first use.
   - **Fit-for-purpose onboarding** — gives the reader the right next step for
     this repo (install and first run for a library or CLI, access or runbook
     links for an internal service, package routing for a monorepo root).
   - **Right-sized runway** — links out to deeper docs instead of dumping
     manuals, file trees, or boilerplate sections.
   - **Human voice** — direct, scannable, free of AI slop, hype filler, emoji
     bullet walls, and decorative badge bloat.

## Score (1–10)

- **10** — a cold reader knows what the product is in 10 seconds, sees
  concrete proof where useful, has a clear next step, and every sentence earns
  its place.
- **9** — clear, accurate, human, and well-scoped; minor polish at most.
- **8** — accurate and useful, but padded, slightly mechanics-first, or
  missing a sharp proof or example.
- **7** — explains what the code does rather than what the product is, buries
  the point, or carries noticeable template bloat or AI slop.
- **5–6** — reads like a code inventory or generic boilerplate form, misses
  key onboarding steps, or has stale sections, broken secondary links, or dead
  optional badges.
- **3 or below** — contains material false claims, a broken primary path
  (install, first run, or core entry link), or leaves a reader unable to tell
  what the product is.

Any confirmed material false claim or broken primary path caps the score at 3.

## Reporting an audit

When reviewing an existing README for the operator (not a private self-check):

1. Open with a single line giving the score and the main gap, such as
   `6/10: leads with tech stack and file layout instead of what the product is.`
2. List concrete findings with the offending passage or section and why it
   hurts a cold reader; call out any items you could not verify separately.
3. Name the highest-leverage fixes in priority order. Don't rewrite the file
   unless asked.
