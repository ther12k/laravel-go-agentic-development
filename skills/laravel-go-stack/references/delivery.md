# Docker, verification and delivery

This is a proposed engineering contract, not a Dockerfile or executed test. Adapt to actual locked versions and project requirements. Docker/Compose is standard for fresh projects; in adoption, stage any approved transition without rewriting a working deployment.

## Development and verification

- A Go+Node development image runs the selected native development commands. Keep source in a persistent task workspace; separate per-task writable build outputs and dependency directories. Use deliberate scoped Go build/module caching, not global deletion or uncontrolled shared caches. Publish web/HMR only to loopback by default; no DB host publish unless explicitly needed and scoped. Verify browser HMR and asset URLs. `laravel dev` and `npm run dev:server`, `dev:queue`, `dev:vite` are observed command families; inspect the selected scripts and whether they start workers or other processes before use.
- Use unique Compose project IDs, volumes, credentials and networks per verification run. Server engines use disposable clusters; SQLite uses appropriate run-owned files. Never inherit app `.env`, `.env.testing` or named connection overrides. No mount of host Docker socket in app containers. Provision images by digest on clean runners before a pull-never step. Allow dependency egress only in the build phase, then prove isolation before tests. Cleanup runs on success/failure, cannot remove another run's resources and must propagate its own failures.
- Go testing helpers can load `.env`, build services and derive numbered test databases from `DATABASE_URL`. `APP_ENV=testing` does not isolate the server, and `DB_CONNECTION` does not select the test target. Enforce offline configuration checks before connections, then active identity checks before bootstrap; guard all effective named/default and derived targets. Read [Go test safety](go-testing-concurrency.md) and [database isolation](migration-database-isolation.md). Never fall back to a development URL.
- Keep the framework's fixed module identity. The scaffold's module is `app`, so internal imports are `app/models`, `app/bootstrap` and so on; a rename to a repository path breaks every internal import and is not an ordinary refactor. Treat module, `go.sum` and `GOWORK` as locked build inputs.

## Command families (verify against actual scripts; not authorization)

```sh
# Run in approved pinned Go environment, with controlled module config.
go mod download
go mod verify
go list -mod=readonly ./...
go vet -mod=readonly ./...
# Check formatting without writing: list tracked Go files via a reviewed script.
# gofmt -l <approved Go files>; fail if output is nonempty.
# Use explicit package/suite inventories and a guarded test environment.
go test -mod=readonly -count=1 -json ./...
# On a supported race-enabled toolchain/architecture, scoped tests:
go test -mod=readonly -race -count=1 ./...
npm ci
npm run types:check
npm run check
npm run build
go build -mod=readonly -trimpath -o app .
```

Go module selection is not the same as an npm frozen lock. Commit `go.mod` and `go.sum`, validate graph, toolchain, replacements and workspace settings. `go mod download` can update sums; `go mod verify` checks downloaded modules but does not prove source trust or vulnerability absence. Compare metadata before/after, fail unexpected drift. Use `GOWORK=off` for standalone project verification where appropriate; do not disable a deliberately approved workspace. Reject unapproved local replacements and direct module fetches. Keep checksum verification active for public modules; private module exceptions explicit and scoped. Pin scanner/tool versions; use `govulncheck` for Go, npm advisory scanning for frontend, and actual image/SBOM inspection. Distinguish reachable findings, module presence, build exposure, and approved risk exceptions. No `go get -u`, routine `go mod tidy` or `npm audit fix` in verification; those are separate dependency changes. Tests with `-count=1` prevent reuse of cached success for external state. Parse `go test -json` to detect zero discovered required tests, unexpected skips and package failures. `go test -race` needs supported platform and suitable build toolchain (often cgo/C compiler); record unsupported targets rather than claiming a pass.

## Production packaging

Use a pinned multi-stage build: install locked frontend dependencies; build assets; compile a Go release binary with approved GOOS/GOARCH, tags and CGO policy. Do not assume `CGO_ENABLED=0`, a scratch image, or static linking works for the actual driver set. Inspect binary linkage and runtime libraries. Use non-root runtime with required CA certs, timezone data if used, compatible libraries and only approved writable paths. The observed Go deployment docs include compiled migrations/seeders/views but external `public/` assets and writable `storage/`; optional SSR needs `bootstrap/ssr/` and `node` running `bootstrap/ssr/app.js`, with the app reaching it at `INERTIA_SSR_URL`. Verify whether schema dumps are embedded and whether loading requires DB CLI clients; the migrations guide states `schema:dump` and schema loading use `pg_dump`/`psql`, `mysqldump`/`mysql` or `sqlite3`. Package those clients only in the approved migration target if necessary. Build and test the actual release image, not just a source tree.

The inspected deployment guide describes the binary serving by default, `APP_BASE_PATH`, explicit `SERVER_HOST`/`SERVER_PORT` for containers and `/up` startup health. Graceful shutdown stops accepting connections on `SIGTERM`, waits up to 20 seconds by default, and answers 503 for requests still running at the limit; `SERVER_SHUTDOWN_TIMEOUT` must sit below the process manager's kill timeout. Verify exact flags/config at the locked version. Keep public ingress/TLS separate, trust only approved proxies, and do not change an existing default bind just for tests. Keep production debug off, keys injected and stable, no baked `.env`, real secrets, build tools or test fixtures. Persistent/external storage must survive replica/release changes. No unrestricted maintenance role in runtime: the binary can contain seed/reset/migration commands even when source is absent.

## Migrations and release

The Go docs at the pinned `v0.1.1` tag describe forward-only, named, registered migrations and a database lock. They do not establish PHP migration-ledger interoperability. Prefer one owner-authorized, serialized migration execution even if the locked runner has a lock. Run regular migrations on a new disposable target for fresh verification, rerun and compare exact ledger/catalog, test upgrade from real prior schema and synthetic data. Check every intended migration registered; out-of-order and unregistered entries need explicit review. Do not edit applied migrations. MySQL/MariaDB DDL may implicitly commit; prove partial failure recovery instead of assuming atomic rollback. A migration registered with `NoTransaction` commits each statement as it runs, and after a partial failure the next `migrate` re-executes the whole migration from the top, so its statements must be safe to run twice; verify that for every such migration before release. Do not use `migrate:fresh` on an existing/persistent/shared target. `--force` bypasses prompts, not authorization. For a separately approved production release, the observed packaged runner form is `./app migrate --force`; use the actual packaged binary under the dedicated migration identity and validated target. If schema dumps exist, verify their contents, client dependencies, fresh/upgrade behavior and prior-ledger preservation; never casually squash history during a PHP port. Application boot must not become schema administration.

Check non-root startup, health and schema readiness, asset requests, UI/API, storage, debug/error policy, SIGTERM drain, worker restart/queue handoff and scheduler uniqueness where applicable. A worker runs the code it was built with, so a deploy that replaces the binary must run `./app queue:restart` and, when sub-minute schedules exist, `./app schedule:interrupt`. `/up` alone is not schema readiness. Build once, record digest and provenance, promote the same verified artifact. No publishing, deployment or real traffic without separate approval.

## Verification and CI contract

| Job | Required proof |
|---|---|
| static | read-only formatting, vet, compile/type checks, no DB |
| frontend | locked install, script checks, types and asset build |
| unit | explicit nonempty pure Go suite |
| integration | guarded same-engine DB, auth/tenant denial, persistence, errors |
| migration | actual normal runner fresh/rerun, prior upgrade when applicable |
| concurrency | race/cancellation/timeout/cleanup for affected concurrent code |
| advisory | Go/Node vulnerability and relevant artifact scans; proposed exceptions fail |
| browser | real Inertia browser behavior and explicit run-owned URL |
| image | actual artifact build, startup, assets and migration contract |

Reuse lifecycle GitHub conventions. Check repo plan, effective permissions, triggers for actual PR base and branch pushes, private checkout `contents: read`, pinned action SHAs, exact candidate revision, clean-runner dependency availability. Use a fail-closed aggregate that rejects mandatory failures, cancelled, skipped, missing and empty test outcomes. Document the mandatory job set; optional jobs have explicit applicability, not ignored failures. Browser and image are release gates even when capacity temporarily blocks them. Verify actual GitHub CI separately from local verification and branch enforcement. No `pull_request_target` shortcut, production secrets in PRs, direct-main bootstrap, or Restrict updates lockout. One canonical `check/test/verify` interface; avoid duplicating orchestration. Record exact test inventory and cleanup. Use [acceptance](acceptance.md) for proof and [cutover](migration-cutover.md) for migration-specific requirements.
