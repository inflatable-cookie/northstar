---
name: front-door
description: Write, rewrite, or audit a product-focused README.md. Use when creating, updating, or reviewing a project's README.
---

# Front door

A `README.md` is the repository's front door. It tells a cold human reader what
the product is, who it is for, and why it exists — not an inventory of how the
code is wired.

Writing or rewriting a README is below. To audit or score an existing one, read
[references/review.md](references/review.md). The voice and anti-slop rules at
the end apply to both.

## 1. Ground in product and code first

For narrow updates (fixing a command, adding an option, updating a link),
preserve the existing structure and keep the edit focused; don't turn a small
update into a product interview.

For a new README or a rewrite, read product and vision docs first
(`docs/knowledge/vision.md`, existing `README.md`, landing copy, or design
docs), then inspect manifests, entry points, and scripts. Code tells you what
the implementation does, not what the product is or who needs it. Ask the
operator focused questions only when a missing audience, problem, or
differentiator would materially change the opening.

## 2. Shape the README

Use an inverted pyramid and include only sections that earn their place:

- **Opening (above the fold):** The project name and 1–2 plain sentences
  saying *what the product is* (category and mental model), *who it's for*,
  and *what changes for them*. A reader should know in 10 seconds whether it
  is for them — before seeing a single framework, flag, or file tree.
- **Proof (show, don't just tell):** Give one concrete artifact that makes the
  product click — a current, legible screenshot or short recording of the task
  in context (with alt text), a tiny before/after contrast, or a working
  example with real output. For a library, one example can serve as both proof
  and first use. Never leave broken image placeholders.
- **Next step / onboarding:** Match what the reader actually needs next. For a
  CLI or library, give prerequisites, install, and the shortest honest path to
  first working output. For an internal service, point to access, deployment,
  or the runbook. For a monorepo root, route readers to the right packages.
- **Why this / scope:** Briefly state the point of view, key trade-offs, and
  honest non-goals (who or what it is *not* for) when that helps a reader
  decide. Saying what you don't do builds more trust than hype.
- **Where to go next:** Links to deeper docs (`docs/`, API reference,
  contributing guide, license). The README is a runway, not the manual — link
  out instead of pasting reference docs in.

Omit sections that add no value: empty roadmaps, generic "Fork → Branch → PR"
tutorials, "Built With" stack lists (unless the stack matters to an adopter),
and contact or acknowledgement filler. A small library or CLI may only need an
opening, one example, install, and a license line.

## 3. Voice and anti-slop rules

- Lead with the reader, their task, and the result, not implementation
  narration ("A CLI that turns OpenAPI specs into typed TypeScript clients for
  frontend teams" rather than "A Node package built with Commander and chalk
  that parses YAML").
- Keep badges minimal and truthful (at most a few high-signal ones, such as
  release, CI, or license, and only if they work).
- Never use:
  - Emoji-prefixed feature bullet walls (`⚡ Blazing Fast`,
    `🛡️ Enterprise-Grade`).
  - Hype adjectives and empty marketing filler (*revolutionary*, *seamless*,
    *empowers*, *cutting-edge*, *robust*, *next-generation*, *blazingly fast*).
  - Throat-clearing openings (*"In today's fast-paced..."*) or fake-profound
    contrasts (*"It's not just X — it's Y"*).
  - Directory trees, file lists, or exhaustive flag tables that mirror the
    code and go stale.

## 4. Verify and self-score

Before finishing, verify the draft against the live repository and score it
privately out of 10 using [references/review.md](references/review.md). Rewrite
until it scores 9+ and keep the score private. If a verification gap can't be
resolved by rewriting (such as an unrunnable command, private link, or missing
visual), flag it to the operator instead of guessing.

Distilled from *Art of README*, *Make a README*, *Standard Readme*, and
*Readme Driven Development*.
