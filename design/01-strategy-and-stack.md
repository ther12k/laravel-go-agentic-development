# Strategy and technology selection

## Positioning

Official Laravel Go is a newly announced beta, combining Go's standard HTTP ecosystem with Laravel conventions. The first beta announcement is dated 2026-12-02. Use this as an experimental option for new projects or an explicitly justified migration, not an automatic replacement for PHP, Elysia or Laravel Rust. The inspected skeleton at `37f23314e35af2cbd8ee928cb2bb922aaa2207ce` declares Go 1.27, module `app` and `go.laravel.com v0.1.1`; the cited framework guides are read from tag `v0.1.1`. This is a source snapshot, not a tested compatibility pin for a future app. See [sources](sources.md).

| Layer | Preferred greenfield choice |
|---|---|
| Backend | Official Laravel Go, native router/handlers/services |
| Database | PostgreSQL, built-in query/model/migration facilities |
| Frontend | Inertia React, TypeScript, Tailwind and native Vite Plus tooling |
| Components | shadcn/ui only if useful and compatible |
| Auth | Native sessions/policies; explicit resource and tenant permissions |
| Async | Native jobs/workflows if needed; prove actual worker behavior |
| Toolchain | Approved stable Go and Node LTS, npm, Docker |
| Tests | Native Go/feature tests, same-engine DB integration, race and browser |
| Delivery | GitHub Issues/PRs, Actions, immutable images, owner gates |

Do not introduce a second ORM/router/DI framework or replace Inertia by a SPA without a requirement. Use the framework's native module structure. Do not choose a host upgrade merely to satisfy a container build. Add Redis, SSR, Reverb, search, object storage or OTLP collectors only when product/operations justify them.

## Compare alternatives before choosing

| Factor | Elysia default | Laravel Rust | Laravel Go |
|---|---|---|---|
| Current Kit preference | Established | Optional beta | Optional beta |
| Backend | TypeScript/Bun | Rust | Go |
| Web composition | SPA/API typically | Native Inertia | Native Inertia |
| Agent implementation guidance | Project + Kit | Upstream + Kit | Upstream + Kit |
| Build considerations | TS toolchain | Rust compilation/resources | Go build/test/cache, race platform constraints |
| Main risks | Project integration | Early framework/API change | Early framework/API change, concurrency/zero-value semantics |
| Pilot | Existing familiar tasks | Independent small app | Independent small app |

No performance superiority is promised: measure representative p50/p95/p99, throughput, DB time, error rates and resource use under equal functional contracts, hardware, caching and data. Go's ease of deployment or concurrency is a hypothesis to verify for the workload. A migration must have a business case even if the language is attractive.

## Required compatibility decisions

Record CLI and skeleton commit, selected module/version, toolchain patch, dependency graph/go.sum, frontend lock, target GOOS/GOARCH/CGO/build tags, DB product/version and driver, image digests, optional services, deployment topology and beta upgrade policy. Use installed module docs, not memorized APIs. Unknown or conflicting version compatibility is a blocker for affected implementation; no floating latest install in CI. The [engineering contract](../skills/laravel-go-stack/templates/engineering-contract.md) records evidence.

For brownfield PHP migration the existing database engine and UI/API behavior are defaults. Do not silently adopt PostgreSQL or rewrite Blade/Livewire/Filament to React. Evaluate retaining PHP, extracting a capability, staged coexistence or a single rehearsed cutover. See [migration strategy](08-php-laravel-migration-strategy.md).
