---
name: security-pass
description: Defensive code-level security review of trust boundaries, input handling, permissions, and secret hygiene on owned software. Use when asked for a pre-publication security review or a codebase security audit.
---

# Security pass

Defensive, code-level security review of software the operator owns. Anchor
every check on trust boundaries and security invariants in the repository's
own source, config, and manifests — never probe live external systems or write
exploit payloads. `security-pass` is read-only by default; implement fixes
only when the operator asks.

## 1. Scope and trust boundaries

- Name the scope and what it exposes: CLI, HTTP/RPC API, daemon or socket,
  file parser, plugin/hook boundary, or CI/build workflow.
- Map each **trust boundary**: where untrusted or lower-privilege data enters
  (network requests, CLI arguments, files, environment variables, git or PR
  text, subprocess output, webhooks) and where sensitive actions occur
  (filesystem writes, process execution, database queries, authorisation
  decisions, secret storage, outbound network calls).
- Run the repository's deterministic scanners first if available (`cargo deny`
  or `cargo audit`, `npm audit`, `pip-audit`, secret scanners) so manual
  review focuses on logic and boundary flaws scanners miss. Treat scanner
  results as point-in-time checks and report any scanner that was unavailable.

## 2. Trace boundaries to sinks

Read the actual code along each boundary-to-sink path rather than running a
generic checklist:

- **Authn and authz:** every state-changing or data-reading entry point
  enforces identity and permission checks at the owning layer (not only in UI
  or caller conventions), with deny-by-default behaviour.
- **Input and path handling:** command, SQL, or template injection; path
  traversal (`..`), symlink escapes, and archive extraction outside target
  roots; unsafe deserialisation; unbounded allocations, recursion, or request
  sizes on untrusted input.
- **Secrets and sensitive data:** hardcoded credentials; tokens or keys
  leaked into logs, error messages, crash reports, temp files, or build
  artefacts; missing redaction; insecure secret storage or transport. Redact
  any secret values found before quoting them in findings.
- **Permissions and isolation:** overly broad file, directory, or Unix socket
  modes; world-readable scratch or temp files; TOCTOU races on temp or lock
  files; unsafe subprocess environment inheritance or `PATH` resolution.
- **Defaults and config:** insecure-by-default flags, disabled TLS or
  signature verification, overly broad bind addresses (`0.0.0.0` when
  local-only was intended), or over-privileged CI workflow permissions.

## 3. Classify and prove defensively

Drop speculative findings without a reachable code path. Every finding needs
`file:line`, the trust boundary crossed, and the concrete consequence.

Separate findings into three buckets:

- **Confirmed flaw:** a reachable violation of a security invariant.
- **Defence-in-depth:** hardening that reduces blast radius even though
  another layer currently guards the path.
- **Unverified:** runtime, deployment, or external-service assumptions that
  cannot be proven from the repository alone.

When the operator asks for fixes, verify each confirmed flaw with a standard
defensive regression test using safe local fixtures that asserts the expected
rejection, authorisation check, redaction, or permission mode — confirming it
fails before the fix and passes after.

## Report

Open with a one-line verdict — **ship**, **fix-first**, or **block** — then
give the operator:

- scope, trust boundaries mapped, and deterministic scanner results (noting
  any unavailable scanners);
- **Confirmed flaws** ordered by severity (`file:line`, boundary, consequence,
  minimal hardening fix, and regression test, with secret values redacted);
- **Defence-in-depth** suggestions, listed separately;
- **Unverified** deployment or runtime assumptions.
