# Implementation roadmap — bounded handoff

This is an initial backlog proposal, not authorized remote work. Existing Kit and Rust implementation are context, not a reason to redo them. Read actual current repository and open issues before creating duplicates. Standalone repository `ther12k/laravel-go-agentic-development`, created 2026-12-04 on owner instruction; availability and ownership were verified at creation.

| ID | Type / priority / risk | Scope and acceptance | Depends on |
|---|---|---|---|
| GO-01 | task / P1 / medium | Review Go-specific instructions, 3 operating modes and ordinary PHP/non-Go guards; all refs/templates contained; no Rust-specific command leftovers | Owner design acceptance |
| GO-02 | task / P1 / medium | Standalone governance and docs-package validator, valid package and negative tests, actual hosted CI; no app runtime | GO-01 |
| GO-03 | task / P1 / medium | MIT licensing recorded (copyright 2026 ther12k), notices confirmed, exact post-license validated canonical pin | GO-02 |
| GO-04 | feature / P1 / high | Pinned Kit import, preserve Elysia and Rust, shared/reviewed importer, exact license, deterministic generation, both authenticity steps, positive + negative CI | GO-03 |
| GO-05 | task / P1 / low | Actual installed smoke, correct identities, unrelated-directory resource reads, ordinary PHP remains PHP, explicit A0 stops | GO-04 merge, separate install approval |
| GO-06 | task / P2 / medium | One supervised greenfield Go app and actual Docker/test/CI evidence, one bounded vertical slice | Separate product and implementation approval |
| GO-07 | task / P2 / high | One synthetic same-engine PHP-to-Go read-only slice, differential auth/data and route-back; no live data | Separate A0/A1/A2 and rehearsal scopes |
| GO-08 | task / P2 / medium | Documentation/evidence correction, experimental versioned distribution if approved | Actual relevant evidence and owner release decision |

## Recommended sequence

Phase 1: standalone review + static validation. No application scaffold, Go compiler or databases to validate this design. Prepare one scoped standalone change and review. Phase 2: canonical source pin. Phase 3: pinned Kit import, minimal lifecycle dispatch, validator/importer regression tests and hosted authenticity. Phase 4: small installed smoke and evidence record. Phase 5: practical pilots separately chosen. Do not bundle all phases into one PR or one long-running agent session.

Default decisions: Elysia remains recommended; Go and Rust both opt-in; preserve original database/stack and native instructions; ordinary adoption never initiates migration; no automatic external resources or deployments. Suggested Kit version 4.4.0 only if actual version allocation permits it. Standalone version not assumed. No tag/release or repo settings change implied. Require separate human approval at consequential boundaries, not every routine file edit within an authorized task.

## Closure targets

Phase 1 done when package/CI validated at exact revision and review accepted, regardless of runtime NOT_RUN. Import done when exact canonical bytes/license, regeneration and hosted authenticity verified and authorized merge recorded. Installation evidence done when actual observations accurately recorded, including partial NOT_RUN. Do not force green or alter criteria to close. Carry unknowns into practical pilots; no indefinite synthetic audit. Use [maintainer prompt](../prompts/maintainer-handoff.md) for first task and [import prompt](../prompts/integrate-into-agentic-development-kit.md) later.
