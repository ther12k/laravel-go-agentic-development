# Verification, Go testing and GitHub CI/CD

Authoritative technical requirements: [delivery](../skills/laravel-go-stack/references/delivery.md), [Go testing and concurrency](../skills/laravel-go-stack/references/go-testing-concurrency.md), [database isolation](../skills/laravel-go-stack/references/migration-database-isolation.md). This is application CI design; the Markdown profile repository uses a much smaller `docs-package` check, described in [package validation](11-package-validation-and-governance.md).

## One verification interface

| Entrypoint | Purpose | Safety |
|---|---|---|
| dev | Native Docker-first dev | Explicit dev configuration only |
| check | Read-only formatting, vet, frontend checks | No app boot or DB |
| test unit | Approved DB-free package/test inventory | No network/DB dependency |
| test integration | Feature, persistence, auth and external-state checks | Isolated run-owned engine |
| test migration | Fresh, rerun, real prior schema upgrade | Guarded packaged runner, no persistent reset |
| test concurrency | Race, deterministic synchronization/cancellation | Supported race toolchain, isolated targets |
| test browser | Real Inertia/API interaction | Explicit run-owned URL, no localhost fallback |
| verify | All currently mandatory checks and cleanup | Fail closed on missing/failed/skipped checks |

Do not create a second test runner if native tools suffice. Keep test inventory and required job set explicit. Module verification is not a frozen lock guarantee; pin Go version/container and verify `go.mod`, `go.sum`, GOWORK and replacements before/after. Use `-mod=readonly` where supported and detect changes even in sums. `go mod tidy` belongs in an approved dependency update, not CI normalization. `gofmt -l` is a check, `gofmt -w` edits. Use native app commands only within approved target environment. `go test -count=1 -json` provides uncached external-state evidence; parse events for nonzero expected cases and actual exits. Race coverage must actually execute on a supported platform, not simply compile. No blanket assertion relaxations or unapproved quarantines.

The pinned framework docs also constrain what a passing suite means. `DB_CONNECTION` does not select the test database; the test helper derives numbered copies from `DATABASE_URL`, and those copies are documented as created on PostgreSQL and MySQL only, so MariaDB derivation is unproven. Each client's transaction is never committed, so a test cannot observe its own writes through a separately started worker. Auto-increment IDs are not reset by rollback, so fixed-ID assertions are invalid. Treat these as design constraints on assertions and isolation, not as verified behaviour of an installed release.

## Application pipeline

```mermaid
flowchart TD
  A[Push or PR on actual branch/base] --> S[Static and frontend]
  A --> U[Unit]
  A --> I[Guarded integration and race]
  A --> M[Migration checks]
  A --> V[Advisory and image security]
  A --> B[Browser and image smoke]
  S --> C[ci-required]
  U --> C
  I --> C
  M --> C
  V --> C
  B --> C
  C -->|All mandatory success| R[Reviewed merge candidate]
  C -->|Failed skipped missing cancelled| F[Block merge]
```

This is an illustrative complete release pipeline; an initial minimum CI may stage browser/image checks with explicit BLOCKED status and retained release requirements, not pass them silently. Discover actual GitHub plan and permissions. Use PR checks against current merge candidate SHA, task push triggers for bootstrap and actual PR base branch (stacked PRs included). Pin actions by full SHA; private repo checkout needs `contents: read`; no privileged `pull_request_target` or production secrets. Provision base/service images by digest on clean runners; don't assume local cache. Required aggregate runs even after upstream failure and fails for unexpected missing, skipped, cancelled or failed mandatory jobs. Demonstrate both a legitimate green candidate and negative failure in authorized disposable branches. Required-check success is not proof of branch protection; read back and test actual enforcement separately.

## Security and evidence
Check complete Go module and npm resolved graphs, toolchain, artifact dependencies and build exposure. Run a pinned govulncheck version; document its analysis mode and limitations, supplement as needed with dependency inventory and image scan. A reachable vulnerability is different from a merely present module, but development/build dependencies still carry risk. Never self-approve exceptions. Record advisory ID, version, path, runtime/build/CI exposure, mitigation, owner, approval and expiry; proposed/expired/rejected remain failing under the approved policy. Separate security regression tests from scanning.

## Standalone docs-package validation

The profile repository's own check is deliberately much smaller than the application pipeline above. It runs Node only: no Go toolchain, no framework scaffold, no database service, no browser, no Docker. It validates the Markdown tree, so it proves structure and citation integrity, never framework behaviour.

What it enforces: a committed, deterministic dependency set installed with lifecycle scripts disabled; the complete Markdown tree parsed; YAML frontmatter with exactly `name` and `description`, the name matching the skill directory; every required reference and template present; relative links and heading anchors resolving; fenced code blocks closed; Mermaid diagrams accepted by the pinned parser; symlinks, hard links and executable package files refused; package links unable to escape the skill subtree; and a narrow credential tripwire whose findings are reported with values redacted.

What it does not prove: that the skill is actually discovered or invoked, that its instructions are safe when followed, that Laravel Go behaves as documented, or that any migration is compatible. A green run is package evidence only. Report it separately from invocation, framework execution and migration acceptance.

```mermaid
flowchart TD
  A[Pinned Node install, scripts disabled] --> B[Parse repository Markdown inventory]
  B --> C{Frontmatter and required resources}
  C -->|invalid| F[Fail with diagnostic]
  C -->|valid| D{Links, anchors, fences, diagrams}
  D -->|broken| F
  D -->|valid| E[Package evidence only, not runtime proof]
```

Save commands and actual exit codes, source/head/merge SHA, test inventory, logs with secrets redacted, fixture/target identity and cleanup. Capture browser screenshots/traces only when useful and sanitize; visual evidence is supplementary to assertions. Classify mocked, native in-process, real DB, real browser and external integration separately. Verify prior valid evidence only for matching revision/environment. Preserve original records and append corrections. Keep authorization and merge readiness distinct; no automatic deployment from green CI.
