# Migration execution, cutover and recovery

Use [cutover reference](../skills/laravel-go-stack/references/migration-cutover.md), [runbook](../skills/laravel-go-stack/templates/migration-cutover.md) and [evidence](../skills/laravel-go-stack/templates/migration-evidence.md). No live operation is authorized by this document.

## Implementation

After A2 only, create an independent persistent Go target. Preserve PHP source, lockfiles, image and rollback route. Port one approved capability with actual behavioral characterization, issue acceptance and independently seeded same-engine fixtures. Keep PHP and Go CI and provenance separate. No unreviewed real data export, application boot against original DB or direct migration history edits. Verify Go's forward-only runner, explicit registered migrations and schema/ledger behavior. A database lock documented for Go does not fence PHP runner or business writers. Do not assume `down` migration support. MySQL/MariaDB DDL may leave partial changes; rehearse actual failure and forward recovery. Test runtime artifacts, assets and worker behavior independently.

## Release plan

```mermaid
flowchart TD
  A[Verified PHP and Go artifacts] --> B[Approved isolated rehearsal]
  B --> C{Separate production authorization}
  C -->|No| H[Retain PHP ownership]
  C -->|Yes| D[Compatible schema and writer fencing]
  D --> E[Limited approved traffic]
  E --> F{Business metrics and reconciliation OK}
  F -->|Yes| W[Observe rollback window]
  F -->|No| R[Stop affected writes and reconcile]
  R --> J{PHP can consume new state}
  J -->|Yes| K[Restore PHP ownership and route]
  J -->|No| L[Approved forward repair or reconciliation]
  W --> M{Separate A5 retirement approval}
  M -->|Yes| N[Retire named legacy resources]
  M -->|No| H
```

Before a cutover, agree on RPO/RTO, maximum transition duration, thresholds, rollback owner and operational stop conditions. Verify backup and actual restore. Fence HTTP writes, jobs, schedulers, imports and callbacks, drain/park in-flight work and reconcile before ownership changes. Use compatible expand/transition/contract schema phases; contract only after retirement approval. Check auth, storage, API, business invariants, error rate, latency and queued/external side effects. A read-only route-back only demonstrates that limited recovery path. A write-capable slice must prove new records and effects survive a failed cutover. Do not restore a stale pre-cutover snapshot automatically. No automatic data or schema rollback from traffic reversal. Keep old artifacts and access during agreed window; retire only named approved resources. Merge and green CI never authorize production.
