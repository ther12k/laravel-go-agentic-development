# Coexistence and compatibility design

Use [compatibility contracts](../skills/laravel-go-stack/references/migration-compatibility.md) and [engine isolation](../skills/laravel-go-stack/references/migration-database-isolation.md) as the authoritative skill requirements.

## Example bounded migration topology

```mermaid
flowchart LR
  C[Existing clients] --> I[Explicit capability routing]
  I --> P[PHP retains writes and identity]
  I --> G[Approved Go read capability]
  P --> D[(Existing engine and schema)]
  G -->|Scoped read only identity| D
  P --> Q[PHP queues and scheduler]
  O[Single schema authority] --> D
```

The diagram is illustrative, not a proposed live route change. In a first read-only slice keep PHP as sole writer, identity authority and schema authority. Prove read-only privileges, absence of cache/session/token writes, job dispatch and external calls. A GET route is not inherently side-effect-free. Keep separate runtimes/credentials, namespace sessions/cache/jobs unless interoperability is demonstrated. No uncontrolled production mirroring or dual writes. If a slice requires cross-capability transactions, define the whole boundary rather than arbitrarily splitting routes.

## Critical compatibility surfaces

| Source area | Required Go proof |
|---|---|
| Routes, validation, errors | Exact status, headers, response shapes, redirects, optional/nullable/zero inputs |
| Eloquent | Scopes, casts, observers, relations, soft deletes, locking, ordering |
| Auth/token | Password/hash formats, token lookup/scopes, tenant denial, revocation, MFA, reauthentication decision |
| Sessions/cookies/crypto | Actual format and keys lifecycle; separate namespaces or proved interoperability; safe rollback |
| Data | Same engine/product/version, decimals, unsigned IDs, nullability, timestamp/collation, constraints/triggers |
| Migration history | Registered Go migration names and actual ledger; never fabricate PHP/Go ledger equivalence |
| Jobs and scheduled work | Serialization, retry/drain/fencing, after-commit visibility, duplicate prevention |
| PHP packages | Retain bounded PHP service or reviewed Go alternative; no invented equivalents |
| UI and storage | Preserve Blade/Livewire/Filament as needed; Inertia reuse only after protocol/props verification; file key/ACL parity |
| Concurrency | Context cancellation, service lifetime, transaction scope, deterministic race tests |

## Differential verification sequence

```mermaid
sequenceDiagram
  participant T as Contract test harness
  participant P as PHP isolated instance
  participant G as Go isolated instance
  participant PD as Same-engine fixture A
  participant GD as Same-engine fixture B
  T->>P: Synthetic request
  P->>PD: Approved logical-state operation
  P-->>T: Source outcome
  T->>G: Equivalent request
  G->>GD: Approved logical-state operation
  G-->>T: Target outcome
  T->>PD: Inspect invariant
  T->>GD: Inspect invariant
  Note over T,GD: Compare approved contracts and declared normalization only
```

Seed equivalent synthetic state independently on the exact same product/version, not two apps mutating one test DB. Normalize only approved nondeterminism such as generated IDs; never normalize away authorization failures, currency precision or data loss. Test wrong-target denial before boot, real engine and active identity, two overlapping runs and ownership cleanup. For SQLite, use file-backed tests when proving retained file and cross-process behavior; default Go in-memory helper is a different topology. For server engines, guard all derived numbered helper DBs on a dedicated disposable cluster. Verify worker visibility on committed state, not only test transactions. See [Go test reference](../skills/laravel-go-stack/references/go-testing-concurrency.md).
