# Laravel Go — Agentic Development Design

**Research snapshot:** 2026-12-03 · **Pinned artefacts:** skeleton [`37f2331`](https://github.com/laravel/go/tree/37f23314e35af2cbd8ee928cb2bb922aaa2207ce) (`go.laravel.com` `v0.1.1`), framework docs tag [`v0.1.1`](https://github.com/laravel/go-framework/tree/v0.1.1) · **Status:** experimental design and Markdown skill, not runtime-validated.

This repository is the proposed standalone source for the `laravel-go-stack` skill: official Laravel Go initialization, adoption of existing Laravel Go applications, and explicitly authorized PHP Laravel-to-Go migration assessment. It targets the official Laravel for Go framework (`go.laravel.com`), not Goravel. It is not an application starter, a converter, or a published marketplace release.

## Choose your mode

| Your project | Skills and prompt |
|---|---|
| Fresh Laravel Go | Explicitly opt in with `initialize-project` and `laravel-go-stack`; use the [initialization prompt](prompts/initialize-laravel-go.md). |
| Existing Laravel Go | Use `adopt-project` with `laravel-go-stack`. Preserve the application and its native guidance; do not re-scaffold. |
| Existing PHP Laravel | Ordinary `adopt-project` stays PHP. Only an explicit request and approval start the read-only [migration assessment](prompts/migrate-php-laravel-to-go.md) with `laravel-go-stack`. |
| Existing Rust, Goravel or another stack | Keep it. This profile authorizes no conversion. |

Elysia remains the Kit's recommended default. Laravel Go and Laravel Rust are independent opt-in experimental profiles. Preserve the existing PHP application's database engine, business behaviour and source repository by default; keeping PHP is a valid outcome. See the [synthetic, unexecuted worked assessment](skills/laravel-go-stack/references/worked-migration-assessment.md).

## Design reading order

- [Strategy and stack](design/01-strategy-and-stack.md)
- [Agent architecture](design/02-agent-architecture.md)
- [Fresh initialization and Go adoption](design/03-project-initialization.md)
- [Docker and deployment](design/04-docker-and-deployment.md)
- [Testing and CI/CD](design/05-testing-and-ci-cd.md)
- [Acceptance and handoff](design/06-acceptance-and-handoff.md)
- [Marketplace integration](design/07-marketplace-integration.md)
- [PHP migration strategy](design/08-php-laravel-migration-strategy.md)
- [Migration architecture and compatibility](design/09-migration-architecture-and-compatibility.md)
- [Migration execution and release](design/10-migration-execution-and-release.md)
- [Package validation and governance](design/11-package-validation-and-governance.md)
- [Implementation roadmap](design/12-implementation-roadmap.md)
- [Research sources and limitations](design/sources.md)

## Install the included skill

Copy the entire [skill directory](skills/laravel-go-stack/README.md) into a supported user or project `.zcode/skills/` or `.agents/skills/` root. Refresh discovery and invoke `laravel-go-stack` in a new task. Open resources from the returned skill directory, not the application root. Leave the framework's native `AGENTS.md` and `.agents/skills/` in place. The [proposed Kit bundle](design/07-marketplace-integration.md) will use a pinned generated copy, not an independent editable skill; it is not shipped.

## Validation scope

The distributable skill is Markdown-only. This repository also contains tooling for the static `docs-package` checks; see [Contributing](CONTRIBUTING.md#static-verification). Report static package checks, live ZCode invocation, framework execution and same-engine migration compatibility separately. Mermaid syntax checking does not prove rendering. No live invocation, Go build, database run, parity check or deployment is established by this design. Acceptance scenarios are `NOT_RUN`; verify exact versions and current documentation for any real project.

## License

This repository is licensed under the [MIT License](LICENSE) (`MIT`), copyright 2026 ther12k. Standalone archives and generated Kit distributions must carry the applicable license text, copyright attribution and any required third-party notices.
