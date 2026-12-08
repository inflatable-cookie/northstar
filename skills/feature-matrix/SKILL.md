---
name: feature-matrix
description: Build a pinned-SHA capability matrix and inputs register from code, docs, and deploy config, with validated CSV/Markdown outputs and optional scopes for compass auditing. Use when mapping a project's full capability surface or assessing beta and launch readiness.
---

# Feature matrix

Build a pinned-SHA inventory of a project's capabilities, implementation
evidence, and external dependencies — not just open tickets or known bugs.
Validate the outputs programmatically, run independent review for
consequential inventories, and optionally partition domains into subsystem
scopes for `compass` (if installed).

`feature-matrix` is read-only on the repository: write outputs to a scratch or
operator-chosen directory rather than dirtying the repo unless asked. Stop
after delivering the report and proposed scopes; never dispatch follow-up
skills without operator sign-off.

## 1. Pin revision and scope

- Resolve and pin one exact revision: the fetched `origin/<default>` SHA
  (disclose the age of the local tracking ref if fetch fails), the local
  default SHA for a local-only repo, or the revision the operator named.
- Read from the pinned Git tree or a clean detached checkout/worktree of that
  SHA so neither the author nor reviewers read a dirty checkout or wrong
  branch. If the operator explicitly asks to include uncommitted work, record
  that snapshot separately.
- Match the domains you inspect to the project's shape:
  - **Library:** public APIs, compatibility contracts, packaging, and docs.
  - **CLI:** commands, flags, config, exit codes, packaging, and docs.
  - **Desktop / local app:** UI surfaces, install/update, OS permissions,
    local data/migrations, and offline/sync behaviour.
  - **Hosted service / product:** user and operator/admin UIs, workers/jobs,
    APIs, docs/contracts, deploy blueprints/IaC, and CI.
- Keep repository evidence distinct from live deployment or account evidence.
  Note external systems, accounts, or credentials that cannot be inspected
  from the repo.

## 2. Inventory capabilities and check blind spots

Group capabilities into clean functional domains. Keep one row per coherent
capability; use optional **dotted child IDs** (`F-025.1`, `F-025.2`, …) for
multi-step build slices when a flat split would be noisy or a single row would
hide a subsystem.

Keep priority axes separate when the inventory tracks readiness or audit work
— never mix launch urgency with audit depth in one column:

- **Core matrix columns:** `ID`, `Domain`, `Capability`, `Code Status`,
  `Evidence` (source `file:line`/path, or `Unverified`), and `Depends On`.
- **Optional readiness columns (when applicable):** `Launch Severity`
  (`P0`/`P1`/`P2`/`None`), `Audit Depth` (`Deep`/`Standard`/`Light`/`None`),
  `Predecessor ID` (for tracker crosswalks), and `Next Action`.
- **Code Status:** verify directly against source and deploy/build wiring
  rather than trusting stale trackers (distinguish `Built`,
  `Built (unproved live)`, `Built (unwired in deploy)`, `Misconfigured`,
  `Partial`, `Missing`, or `Unverified`).
- **Inputs Register CSV** (when external, client, ops, or credential
  dependencies exist): `Input ID`, `Input`, `Owner`, `Blocking Rows`,
  `Target Due`, `Status` — including account ownership / bus factor where
  relevant. Record credential names, owners, and availability only; redact
  secret values from all artefacts and reviewer briefs.

For beta/launch readiness or hosted products, run the **blind-spot checklist**
against source, deploy configs, and env manifests — marking each area
verified, `Unverified` (lacking evidence), or `Not applicable` (never conflate
the two):

1. **Edge, runtime config, and deploy parity:** diff every service's deploy
   blueprint/IaC against the app's env/config manifest (missing worker
   secrets, unset trusted-proxy/client-IP config collapsing per-IP rate
   limits, overly broad cookie scopes across environments or legacy hosts,
   single-origin auth/WebAuthn mismatches across apex/www/admin).
2. **Legal, tax, privacy, and public claims:** statutory trader/company
   identity, marketing postal/unsubscribe config, terms/privacy/refunds,
   tax/VAT posture, accessibility, third-party/AI sub-processor privacy/DPIA
   and embed privacy flags, and substantiation for public claims or badges.
3. **Operations, DR, and cutover:** tested backup/restore drills (measured
   RPO/RTO), timed rollback drills, mixed-version deploy windows, legacy URL
   redirects/SEO/DNS cutover, alerting hooks, and abuse/spend caps.
4. **External inputs and bus factor:** credentials, third-party account
   activations/KYC/quotas, DNS/mailboxes, content sign-offs, and production
   account ownership.

## 3. Independent review (for consequential inventories)

Single-model passes miss whole classes of config, edge-topology, and
legal/operational flaws.

- For launch-readiness or high-stakes inventories, run independent read-only
  reviews on 1–2 distinct strong models (2–3 models total across authoring and
  review) where the harness supports it. If only one model is selectable, use
  a fresh session; if independent review isn't available, record that
  limitation plainly.
- Give each reviewer the exact pinned revision and scope (confirming the
  revision they read), ask them to hunt for omissions before reviewing the
  draft, and require source citations.
- Verify every accepted finding yourself against the pinned revision before
  coalescing findings and operator rulings into the final matrix.

## 4. Generate and validate outputs programmatically

Never hand-edit CSV rows or hand-maintain summary counts.

- Generate the Feature Matrix CSV, Inputs Register CSV (if used), and Markdown
  summary via a script using UTF-8 and a strict CSV writer (`csv.writer` or
  equivalent) to handle commas, quotes, and newlines. Use one consistent
  delimiter inside multi-value ID cells (such as `;`), and neutralise leading
  spreadsheet formula characters (`=`, `+`, `-`, `@`) when exporting for
  spreadsheets.
- Validate the generated CSVs programmatically (do not rely on `DictReader`
  silently accepting ragged rows): assert exact headers, exact column count
  per row, unique IDs, valid declared enums, valid `Depends On` and
  `Blocking Rows` references across both CSVs, and 100% coverage of any
  predecessor tracker IDs (with an explicit disposition for obsolete or
  superseded IDs).
- Auto-compute every Markdown summary table and count directly from the
  validated CSV so prose and data cannot drift.

## 5. Optional handoff to `compass`

When the inventory is meant to drive follow-up audits:

- Partition domains into coherent subsystem scopes sized to the repository
  (typically 6–10 for a full product, fewer for a small repo) — never per
  feature row or once across a large monorepo.
- List each proposed scope with its row IDs or paths, priority wave, and
  rationale, then stop for operator sign-off.
- Once approved, run `compass` (if installed) per scope under its own
  approval rule, pacing follow-up work in small batches (such as 2 scopes at a
  time) and tracking any cross-cutting intake in the project's task system.

## Report

Give the operator:

- pinned revision (and any uncommitted snapshot or fetch limitation), reviews
  run (models or limitations), and output file paths;
- validation summary (row, domain, and input counts; zero schema/reference
  errors; predecessor crosswalk coverage if applicable);
- top P0 blockers, operational/cutover risks, unverified areas, and immediate
  external inputs needed;
- proposed `compass` scopes and priority waves (if requested), awaiting
  sign-off.
