---
name: laravel-go-stack
description: Opt-in experimental profile for official Laravel Go (go.laravel.com), fresh projects, existing Go adoption, and explicitly approved PHP Laravel-to-Go migration. Apply version-matched native guidance, Docker, Go verification, same-engine data safety, and staged parity and recovery gates. Never infer migration consent.
---
# Laravel Go technology profile

Status: experimental design; no runtime acceptance is claimed. This profile complements `initialize-project` and `adopt-project` from Agentic Development Kit. It is not Goravel, Laravel Rust, a general Go framework, a fixed starter, or an automatic PHP converter. Use only the installed lifecycle skill and actual project instructions within owner authorization. A missing companion or resource is a blocker; ask before substituting a workflow.

Framework facts here were read at skeleton `37f2331` (`go.laravel.com` `v0.1.1`) and documentation tag `v0.1.1`. The framework is in beta and its documentation head moves independently of releases, so re-read the module-matched guides before relying on any API detail. Do not cite or implement from the moving `0.x` documentation head.

## Choose mode explicitly

| Situation | Companion | First action |
|---|---|---|
| Fresh Laravel Go | `initialize-project` | Discovery and explicit beta/stack acceptance; no scaffold yet |
| Existing Laravel Go | `adopt-project` | Preserve project, audit incrementally |
| Existing PHP Laravel, ordinary adoption | `adopt-project` | Stay PHP; do not start Go migration |
| Existing PHP Laravel, explicit Go migration request | `adopt-project` | Ask for or verify A0 read-only assessment scope; stop at decision gate |
| Other existing stack, including Rust or generic Go | `adopt-project` | Preserve it; this profile does not authorize conversion |

Elysia remains the Kit recommendation. Go is opt-in, not a replacement for another approved stack. The owner may choose to retain PHP, defer or reject a port. No interpretation of an assessment recommendation as implementation permission.

## Load only relevant references

Read [framework](references/framework.md), [delivery](references/delivery.md), [Go testing and concurrency](references/go-testing-concurrency.md), and [acceptance](references/acceptance.md) for Go work. For explicit PHP migration also read [lifecycle](references/migration.md), [compatibility](references/migration-compatibility.md), [database isolation](references/migration-database-isolation.md), [cutover](references/migration-cutover.md), and [migration acceptance](references/migration-acceptance.md). The [worked assessment](references/worked-migration-assessment.md) is fictional, NOT_RUN. Resolve paths relative to the actual installed skill directory, not the application CWD. Use the companion's issue/approval workflow. Do not search unrelated projects, private session histories, or internal app databases to locate resources.

## Shared execution contract

- Validate repository identity, absolute task workspace, Git state, approved revision and write scope before commands. Preserve dirty user work; use durable separate workspaces for substantial tasks. Preflight disk/memory, process/port conflicts, network, toolchain and resource ownership. Worktree and loopback are not isolation guarantees. No global cache pruning.
- Consult the exact selected framework/module, CLI, skeleton and native skills. Treat the research snapshot as information, not a locked compatibility result. Keep native `AGENTS.md`, `CLAUDE.md` and `.agents/skills` intact; load the correct language-specific guidance. Respect the scaffold's fixed module name `app`, so internal imports stay `app/...`. No global install, host toolchain upgrade, or hidden auto-execution. Record approved versions, Go module graph, frontend lock, toolchain and image digests in the [engineering contract](templates/engineering-contract.md).
- Keep Go code idiomatic and close to actual Laravel conventions. No speculative repository layers, extra routers, ORM, queue stack, SPA architecture or services unless justified. For greenfield, PostgreSQL and Inertia React are preferences; migration retains the existing engine and UI contracts. Build only an approved slice.
- Verify configured and active test targets before any framework bootstrap or mutation. Inspect `tests.New`, `TestMain`, init functions, named connections, `.env.testing`, per-test overrides and RefreshDatabase. No fallback to dev credentials. `DB_CONNECTION` does not choose the test database: the helper derives numbered copies from `DATABASE_URL`, documented for PostgreSQL and MySQL only. Treat those derived databases and `SeedOnce` data as additional targets; run in dedicated disposable resources. Remember that a test client's transaction is never committed, rows are invisible to separately started workers, and auto-increment IDs are not reset. Test cache is not fresh external-state evidence. No live provider calls.
- Use native format/vet/test/build, frontend commands and actual packaged-image checks; Go race detection and cancellation tests for concurrent code. Use [delivery](references/delivery.md) for command families; no command is a permission grant. A production binary may include destructive maintenance commands; runtime DB privileges and deployment identity are actual controls.

## PHP migration phases

1. M0 / A0: explicitly approved read-only assessment. Inventory source PHP/Laravel/Composer, routes, actors, policies, Eloquent semantics, actual schema and ledger, existing engine/version, sessions/crypto, jobs, UI, integrations, operations and baseline limits. Do not run project scripts, tests, installers, queries or exports merely to inspect. Use [assessment](templates/migration-assessment.md) and [matrix](templates/migration-compatibility-matrix.md). End with GO_TO_DESIGN, DEFER, NO_GO or STAY_PHP, none grants implementation.
2. M1 / A1 then A2: design capability parity, ownership, route transition, availability, RPO/RTO, risks and acceptance. Preserve engine/schema/IDs/contracts by default; separate redesign, engine conversion and unrelated upgrades. Use [ownership](templates/migration-ownership.md). Only explicit A2 for the named workspace/slice and checks authorizes Go target creation and implementation. A1 is design only.
3. M2 / A2: implement approved vertical slices, not mechanical translation. Use separate same-engine, same-version synthetic test targets; characterize PHP behavior and compare Go results. Single writer per capability by default; no competing schedulers, automatic dual writes or live shadow calls. Resolve hard auth, encryption, schema and queue contracts first. A3 separately authorizes any real/existing-data movement. Use [issue](templates/migration-issue.md) and [evidence](templates/migration-evidence.md).
4. M3 / A4: separately authorize isolated rehearsal and later production traffic transition. Verify forward-only migration and schema authority, compatibility, single-writer fencing, queued and external effects, recovery including preservation of post-cutover writes. Treat a `NoTransaction` migration as re-runnable from its first statement after any failure, and rehearse the rerun. Use [runbook](templates/migration-cutover.md). Production access, real data and routing changes are not implied by A2 or merge.
5. M4 / A5: hand off agreed development scope to the canonical backlog; no indefinite adoption. Retain PHP rollback artifact and recovery access until approved retirement after reconciliation and rollback window. Never run an invented down migration. Report development, merge, cutover and retirement readiness separately.

## Evidence and stopping rules

Use immutable before-state and append-only corrections, exact revisions/merge candidates, actual test inventory, command exits, ownership and cleanup results. Distinguish observed facts, suspected defects, reproduced failures, proposals and unknowns; report partial execution as partial, not PASS. Security exceptions require explicit owner approval and expiry. Limit repeated unsuccessful attempts addressing the same suspected cause to two without new evidence; distinct evidenced causes may justify scoped attempts only within authorization and resource limits. Stop on material safety failure, missing scope or required human interaction. Maintain a durable [checkpoint](templates/task-checkpoint.md) and resume from the actual state. No production access, real-data transfer, persistent reset, remote writes, deployment or retirement without applicable approval. Do not infer authorization from silence or green CI.
