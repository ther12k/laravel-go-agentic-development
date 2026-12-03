# Laravel Go stack profile — experimental

Use this profile with the Agentic Development Kit lifecycle skills. It targets the official `go.laravel.com` framework, not Goravel. It supports fresh Go initialization, existing Go adoption, and explicitly scoped PHP-to-Go migration assessment. It does not supply an application generator or a standalone complete lifecycle workflow.

## Install and invoke

Copy the entire skill directory into a supported ZCode skill root, for example `~/.zcode/skills/laravel-go-stack/`, or a project-local skill root after checking the installed client. Refresh and start a fresh task. Verify actual discovery, source and returned base directory. Standalone expected identity: `laravel-go-stack`. Future Kit expected identity: `agentic-development:laravel-go-stack`. The latter is proposed, not installed by this archive. Avoid duplicate copies. Keep the applicable license with distributed files after owner licensing approval.

- Fresh: use `initialize-project` and `laravel-go-stack`; ask for Go beta and stack acceptance before scaffolding.
- Existing official Go: use `adopt-project` and the profile; preserve stack and current application.
- Existing PHP: ordinary adoption stays PHP. Explicit migration request with A0 read-only scope may load migration guidance; no code generation, data access, test execution or port from assessment alone.

Read [SKILL.md](SKILL.md). References and templates are not necessarily loaded automatically; resolve them from the returned skill directory. The seven native skills from the actual Go scaffold remain under upstream ownership. Do not install copies of them from this package.

## Resources

[Framework](references/framework.md) · [Delivery](references/delivery.md) · [Go test and concurrency](references/go-testing-concurrency.md) · [Acceptance](references/acceptance.md)

[Migration lifecycle](references/migration.md) · [Compatibility](references/migration-compatibility.md) · [Database isolation](references/migration-database-isolation.md) · [Cutover](references/migration-cutover.md) · [Migration acceptance](references/migration-acceptance.md) · [Synthetic worked example](references/worked-migration-assessment.md)

Templates: [engineering](templates/engineering-contract.md), [assessment](templates/migration-assessment.md), [matrix](templates/migration-compatibility-matrix.md), [ownership](templates/migration-ownership.md), [issue](templates/migration-issue.md), [evidence](templates/migration-evidence.md), [cutover](templates/migration-cutover.md), [checkpoint](templates/task-checkpoint.md).

All behavioral and runtime scenarios begin NOT_RUN. No automated migration, compiled app, executable installer or additional permissions are included. Framework details were read at skeleton `37f2331` (`go.laravel.com` `v0.1.1`) and documentation tag `v0.1.1`; re-read the module-matched guides in a real project. This repository is MIT-licensed. The canonical remote is `ther12k/laravel-go-agentic-development`, published 2026-12-04 with owner approval; a pinned Kit distribution still requires separate approval.
