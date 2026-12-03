# Prompt — Laravel Go standalone maintainer, Phase 1

Read this package as a design and proposed skill, not a validated release. Our existing Laravel Rust work established a canonical standalone repository with a pinned generated copy in Agentic Development Kit. Build the equivalent for official Laravel Go, not Goravel.

Proposed standalone: `ther12k/laravel-go-agentic-development`; skill `laravel-go-stack`. No GitHub repository existed at that path when checked on 2026-12-03, so creation is still unauthorized. Preserve Elysia as default, existing Rust as separate opt-in, and ordinary PHP adoption as PHP. No implicit port. Follow the supplied [skill](../skills/laravel-go-stack/SKILL.md), [source research](../design/sources.md), [validation contract](../design/11-package-validation-and-governance.md), [roadmap](../design/12-implementation-roadmap.md) and [distribution contract](../design/07-marketplace-integration.md).

## First response: inspect and propose only

Verify actual repo/version, existing Kit/Rust import machinery and open work. Review current official Go framework and native skills; ensure the docs match exact selected release. Review the provided Go-specific testing, configuration, derived DB isolation, forward-only migration/DDL recovery, module toolchain, concurrency and packaging instructions. Preserve common methodology but do not duplicate Rust-specific implementation advice. Find contradictions and missing resources. Confirm intended standalone name and what exists. Propose one scoped implementation issue, file inventory and acceptance, with the licensing decision and open blockers. Challenge unnecessary complexity. Do not repeat broad toolkit audit.

The `37f2331`/`v0.1.1` pin and the MIT decision were already verified and are reflected in this repository. Re-verify them only if the framework has moved; do not re-derive facts that `design/sources.md` records with their source.

## After separate Phase 1 authorization

Prepare the standalone repository with the complete Markdown design and skill. Add lightweight governance and docs-package validation, with pinned tooling and negative fixtures. Reuse appropriate existing reviewed docs-validation implementation after checking actual source and rights. Test both positive complete package and negative cases; ensure resource links work from package-only directory. Do not claim semantic safety from keyword tests. Keep worked MySQL example fictional, DEFER, NOT_RUN; use canonical outcomes GO_TO_DESIGN, DEFER, NO_GO, STAY_PHP. Keep A1 design separate from A2 code/target creation. Verify no private material, credentials or copied upstream native skills. Repository licensing is MIT, copyright 2026 ther12k; every redistributed archive still needs the exact approved commit and its license text. Never advertise unenabled reporting/security settings.

Do not compile Go, scaffold apps, run Composer/DB or runtime pilots for this phase. Prepare exact local diff, test exits and limitations. Only push/create issue/PR when specifically authorized. If hosted checks run, report actual candidate SHA, event, run and outcomes. Preserve exact revision evidence and immutable pre-state. Separate settings, licensing, merge, release, Kit import and runtime gates. Stop at review. The later [pinned-import prompt](integrate-into-agentic-development-kit.md) is not authorized by this prompt.
