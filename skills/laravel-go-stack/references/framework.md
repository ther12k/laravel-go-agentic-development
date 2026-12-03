# Official Laravel Go framework contract

Research date: 2026-12-03. The official announcement on 2026-12-02 introduced the first beta. The inspected application skeleton (`laravel/go`) at [`37f23314e35af2cbd8ee928cb2bb922aaa2207ce`](https://github.com/laravel/go/tree/37f23314e35af2cbd8ee928cb2bb922aaa2207ce) declares Go 1.27 and `go.laravel.com v0.1.1`; that commit's message is `Require go.laravel.com v0.1.1`. The cited framework guides are read from tag [`v0.1.1`](https://github.com/laravel/go-framework/tree/v0.1.1), the released module version the skeleton requires, not from the moving `0.x` documentation head. These are research observations, not a selected or runtime-tested version pair. Obtain explicit beta-risk and version approval; read module-matched guides before implementation. Do not conflate Goravel, Laravel PHP or Laravel Rust with this framework.

## Primary sources

- [Official announcement](https://laravel.com/blog/introducing-laravel-for-go).
- [Application skeleton at inspected revision](https://github.com/laravel/go/tree/37f23314e35af2cbd8ee928cb2bb922aaa2207ce) and [go.mod](https://github.com/laravel/go/blob/37f23314e35af2cbd8ee928cb2bb922aaa2207ce/go.mod).
- [Framework installation guide](https://github.com/laravel/go-framework/blob/v0.1.1/docs/installation.md), [development](https://github.com/laravel/go-framework/blob/v0.1.1/docs/development.md), [database](https://github.com/laravel/go-framework/blob/v0.1.1/docs/database.md), [testing](https://github.com/laravel/go-framework/blob/v0.1.1/docs/testing.md), [migrations](https://github.com/laravel/go-framework/blob/v0.1.1/docs/migrations.md), [deployment](https://github.com/laravel/go-framework/blob/v0.1.1/docs/deployment.md).

The installation guide describes Go 1.27+, Node LTS and `laravel new <name> --go`. Inspect the exact CLI and skeleton before running an installer: it can write files, download dependencies and configure a local environment. A version selection is not installer authorization. Prefer a pinned reviewed source or exact approved CLI artifact in an isolated Docker toolchain. Do not use a moving branch or `@latest` as a recurring build input.

## Native architecture and decisions

Go is built on `net/http`; keep the framework's routing, auth, validation, models, query system, jobs/workflows and Inertia integration unless a concrete requirement warrants an alternative. The native app entry point calls the framework with application options from `bootstrap`. Scope dependencies by application/service/context; do not replace this with global mutable state or speculative abstractions. Respect the actual project conventions rather than imposing a generic `cmd/internal/pkg` template. Keep explicit error handling, typed inputs, clear domain naming, bounded IO and context cancellation.

**The application's Go module is always named `app`**, whatever the project is called, so imports of the project's own packages begin `app/`, for example `app/models`. Do not rename the module to a repository path; that is a framework constraint, not a naming preference. Verify it against the locked skeleton before adopting, since a rename silently breaks every internal import path.

| Layer | Greenfield preference (confirm) |
|---|---|
| Backend | Laravel Go, `go.laravel.com`, native standard HTTP conventions |
| Database | PostgreSQL, native models, query builder and migrations |
| Frontend | Native Inertia + React + TypeScript + Tailwind, scaffold's Vite Plus tooling |
| UI kit | Optional shadcn/ui only after compatibility and need |
| Auth | Native auth/policies; explicit tenancy and resource authorization |
| Jobs | Native queues/workflows only when needed; separately supervised workers |
| Build | Pinned Go toolchain, Go module metadata, Node/npm lock; Docker |
| Tests | Standard testing, native feature helpers, real DB, race tests, browser |

Do not force Gin, Fiber, GORM, sqlc, custom auth, Drizzle, Prisma or a separate React SPA into the framework. Prefer direct handlers and cohesive domain functions; abstract only actual boundaries. External consumers may justify versioned APIs. Choose Redis, Reverb, SSR, schedulers, object storage, search or OpenTelemetry exporters only when justified and approved. Inspect trace attributes and disable live exporters during tests; observability may contain sensitive data.

## Native agent skills

The inspected [AGENTS.md](https://github.com/laravel/go/blob/37f23314e35af2cbd8ee928cb2bb922aaa2207ce/AGENTS.md) and `.agents/skills/` contain seven native skills. Use them for implementation: `writing-laravel-go-apps`, `database-and-models`, `validation-and-input`, `auth-and-authorization`, `queues-and-workflows`, `testing-laravel-go-apps`, `inertia-frontend`. The skeleton also ships a `CLAUDE.md`; treat all project instruction files as upstream-owned. Do not vendor copies of those skills into this profile. Keep the upstream instruction file and append project governance additively. Some generic skill names also exist in Rust scaffolds: scope lookup to the actual project and language, not a global ambiguous name. Verify ZCode discovery and use explicit approved paths if required. Do not assume automatic Boost/ZCode integration.

The installed framework module includes version-specific documentation; inspect the native docs-path helper (`.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh`) before executing it. `go list -m -json go.laravel.com` can help locate the selected module when it is already available; inspect workspace and replace directives. Avoid network or automatic toolchain download during read-only discovery. Confirm the resolved module actually corresponds to the selected source/version, not a local replacement. Module-matched docs are the authority for APIs; this profile's cited guides are a dated snapshot.

## Expected native layout (illustrative)

```text
.agents/skills/
AGENTS.md
CLAUDE.md
main.go
bootstrap/app.go
routes/
handlers/<resource>/
models/
services/
commands/
jobs/
events/
listeners/
database/migrations/
database/schema/       # schema dump plus schema.go embedding it
database/factories/
database/seeders/
resources/js/pages/
resources/views/
public/
storage/
tests/tests.go
tests/feature/
go.mod
go.sum
package.json
package-lock.json
vite.config.ts
```

Add project docs, scripts, Docker and GitHub configuration where needed, not a second architecture. Actual migrations, views and other resources are compiled or embedded; inspect the locked skeleton and build outputs. Keep generated module path and imports consistent with the approved module identity. Go toolchain auto-selection may fetch another toolchain; pin the container and set `GOTOOLCHAIN=local` in reproducible verification, failing if requirements are unmet. Record `go env` only as a sanitized allowlist; never dump credentials or private module URLs unnecessarily.

## Existing applications

Go adoption preserves the actual engine, toolchain and implementation by default. PHP migration preserves the original database product/version, source history, URLs, IDs, business contracts and frontend unless explicitly changed. PostgreSQL, MySQL, MariaDB and SQLite are documented; driver registration is in bootstrap options. MySQL and MariaDB share a driver but the docs specify distinct URL schemes (`mysql://`, `mariadb://`) because their SQL differs. A driver name is not a compatibility result. Read [migration lifecycle](migration.md), [database isolation](migration-database-isolation.md) and [compatibility](migration-compatibility.md). No automatic PHP package, encryption, session or queue equivalence.
