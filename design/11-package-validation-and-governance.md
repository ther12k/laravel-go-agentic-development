# Standalone repository governance and package validation

Proposed first implementation is Markdown repository maintenance only. No Go compilation, framework build, Node application, DB services or migration pilot in `docs-package`. The Go application pipeline is a separate design. Reuse the Rust repo's working validation approach where appropriate, reviewing its source and rights; don't copy its lock or pin values. MIT is the repository license, copyright 2026 ther12k, matching the reviewed Rust profile; attribution requirements still apply to any redistributed archive. Do not publish or import unlicensed material.

## Repository files (implementation checklist)

| Artifact | Purpose |
|---|---|
| README, AGENTS.md | Scope, invocation modes, maintainer safety rules |
| CONTRIBUTING.md, SECURITY.md | Local verification, reporting and evidence boundaries |
| CHANGELOG.md | Unreleased changes, explicit distribution/release state |
| LICENSE | Standard MIT text for this repository; notices as applicable |
| Issue forms and PR template | Type, priority, risk, mode, acceptance and actual evidence |
| Pinned docs validation dependencies/lock | Reproducible lightweight validator |
| scripts/check-docs.* and tests | Structural checks and positive/negative fixtures |
| .github/workflows/docs-package.yml | Actual hosted validation |

Use Kit `type:bug`, `type:feature`, `type:task`; `priority:p0..p3`; `risk:low/medium/high`; optional `mode:greenfield`, `mode:go-adoption`, `mode:php-migration`, `validation`, `marketplace`, `experimental`. Inventory existing remote labels and propose a mapping; no deletions, settings or changes without authorization. Do not advertise private vulnerability reporting before enabled; offer a confirmed private route. Once actual docs-package is successful, separately authorize branch ruleset requiring PR and check; block force pushes and deletion, no `Restrict updates` lockout. Independent review where available; if solo, distinguish owner procedural approval from enforced reviewer count. Verify intended enforcement, not just configuration.

## Standalone docs-package contract

Validate from clean export and package-only directory, not references found accidentally outside the skill. Pinned parser/tool versions; no dependency lifecycle scripts unless specifically reviewed and necessary. Check the complete Markdown tree; validate YAML frontmatter with exact `name` matching folder; ensure referenced required resources and templates exist; reject symlinks, unexpected executable files and escaping paths; check links/anchors, fences, Mermaid syntax where practical; check known private patterns and fake credential detection with redacted logs. Do not claim absence of private material solely from scanning. Require human policy consistency review for A0/A1/A2, same-engine, A3/A4/A5, no implicit migration. Natural-language keyword checks do not prove agent safety. Static tests cannot establish invocation, framework behavior or compatibility.

Minimum fixture coverage:

| Case | Expected |
|---|---|
| Complete valid package | PASS |
| Bad frontmatter/name, missing template, missing resource | FAIL |
| Escaping path, symlink, disallowed file type | FAIL |
| Broken link/anchor, unclosed fence, invalid Mermaid | FAIL for implemented syntax checks |
| Generated fake credential/private-path pattern | FAIL with values redacted |
| Removed or contradictory safety instruction | Human review catches; do not pretend keyword scan proves semantics |

Run from pinned environment and record actual command exits. Hosted `docs-package` should run for PRs and main pushes, pinned action SHAs, minimum read permissions and bounded timeouts. Do not install app dependencies, use production data, execute fixture scripts or add Docker infrastructure to validate text. Required CI must run the actual validator, not just a placeholder.

## Kit importer validation

Reuse existing Rust importer tests and safety invariants rather than rebuilding a second independent implementation unnecessarily. Validate old and new profile behavior, complete inventories and license from exact approved pins. The required positive and negative cases are specified in [distribution contract](07-marketplace-integration.md). Keep offline validation and actual hosted upstream authenticity distinct. Verify CI runs both profiles' authenticity; no moving branches. Include a positive full CLI generation test, not just verifier/authenticator tests. Synthetic source fetches must be local in tests; external authentication uses only the actual approved pin. Test an unmodified fixture succeeds, generated content deterministic, no writes to sibling sentinel when parent path malicious, and both lock and copy cannot jointly bypass authenticity. Keep regeneration failure evidence linked to the tested revision.

## PR checklist

- Approved issue and scope; exact head/base/merge candidate, actual diff reviewed.
- Affected modes, unchanged canonical content, approvals and non-goals.
- Positive/negative checks with actual exits and scope; installed/framework/migration status separate.
- License and provenance, private-data scan plus human review.
- Required hosted result, no weakening or bypass; unresolved blockers remain visible.

Do not require full runtime acceptance for a docs-only PR. No unnecessary rerun on unchanged evidence; rerun changed candidate checks and separate post-merge CI. Close the maintenance task after its approved scope and evidence; record remaining practical pilot as a separate issue.
