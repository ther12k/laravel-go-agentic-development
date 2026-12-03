# Docker-first deployment architecture

The authoritative skill contract is [delivery](../skills/laravel-go-stack/references/delivery.md). This document explains the design. No Dockerfile is included or claimed to work. The actual locked framework and scaffold determine commands, files, build order and flags.

## Development

```mermaid
flowchart LR
  B[Browser] -->|loopback web and HMR| W[Go and Node development services]
  W --> D[(Approved dev DB)]
  W --> C[Scoped dependency and build caches]
  D --> V[Persistent dev volume or SQLite file]
  W --> F[Persistent source workspace]
```

One Compose project per application workspace. Native dev command may run server, queue and Vite; inspect which processes it starts. Prefer native tooling rather than another watcher. Choose combined/separate containers based on product requirements. Do not publish DB port by default; configure HMR and ingress explicitly. Preserve dev volumes on normal stop, never global prune. SQLite is an approved file target, not a server container. Verification is separate from development.

## Verification isolation

```mermaid
flowchart TD
  P[Preflight workspace and allowed operations] --> B[Build with allowed registry access]
  B --> G[Offline config guard]
  G --> I[Run-owned DB or file identity probe]
  I --> T[Guarded test bootstrap]
  T --> V[Tests and assertions]
  V --> C[Owned cleanup and exit result]
  I -->|mismatch| X[Stop before framework boot]
  T -->|failure| C
```

Use pinned image pulls, explicit run ID and credentials, independent targets, no inherited development secrets, process and network restrictions verified by canaries. Server helper-created numbered DBs must all be within an isolated cluster. SQLite tests that need a retained file must not use a helper's in-memory substitute. No host Docker socket mounted inside the app. Two parallel runs demonstrate isolation and cleanup ownership. Resource constraints produce BLOCKED, not silent skipping. Use persistent workspaces for long tasks; temporary verification resources are disposable with teardown records.

## Production and release

```mermaid
flowchart TD
  R[Reviewed source revision and locks] --> F[Build frontend assets]
  R --> M[Resolve approved Go modules and toolchain]
  F --> B[Compile release binary]
  M --> B
  B --> A[Verified image digest and SBOM]
  A --> J[One-shot migration identity]
  A --> W[Web runtime identity]
  A --> Q[Worker / scheduler when selected]
  J --> D[(Approved database)]
  W --> D
  Q --> D
  H[HTTPS ingress] --> W
  W --> S[Durable or external storage]
```

The pinned `v0.1.1` Go docs describe compiled migrations, seeders and views; public assets and writable storage are still required. SSR adds its bundle and a Node process running `bootstrap/ssr/app.js`. Schema dump load uses the database's command-line client even though the dump is embedded in the binary. Check actual build tags, embed patterns, linkage and architecture before choosing a minimal runtime; do not assume static linking, CGO=0 or scratch compatibility. Only package necessary runtime libraries and scoped writable directories. If schema tools are needed, consider a migration-specific target with matching source identity instead of bloating the web runtime. Test the actual artifact, including migration CLI, asset manifest/HTTP, storage permissions, startup, graceful shutdown, worker restart and failure paths. The documented shutdown budget is 20 seconds by default with 503 responses at the limit, and a replaced binary reaches workers only after `queue:restart`. `/up` does not prove current schema or queue readiness.

Set approved base path and bind inside container; no automatic public default change. Runtime roles cannot administer schema or create/drop DB. Binary commands are not restricted by file removal alone. Migration is one serialized authorized release job even if the runner uses a DB lock. Use only normal migrations and verified catalog/ledger, no production fresh/reset/seed. MySQL/MariaDB partial DDL needs a forward repair/reconciliation procedure, and a `NoTransaction` migration that fails re-runs from its first statement, so it must be safe to run twice. Roll out compatible changes before app, preserve old artifact during rollback window. Separate production operation permission from code merge. For PHP coexistence, consult [migration release](10-migration-execution-and-release.md).
