# PHP Laravel to Go — feasibility and strategy

Use the authoritative [migration lifecycle](../skills/laravel-go-stack/references/migration.md), not a line-by-line translation instruction. Explicit A0 read-only scope is required; ordinary PHP adoption remains PHP. Go beta and technical compatibility need separate evidence. The valid outcome may be STAY_PHP.

## Compare the business options

| Option | Suitable when | Key proof |
|---|---|---|
| Stay on PHP | Existing app meets needs; migration benefit uncertain | Measured baseline and optimization alternatives |
| Extract a bounded Go capability | Clear service boundary and measurable benefit | API, identity, ownership, failure recovery |
| Incremental migration | Complete capabilities can transition without shared writes | Routing, parity, schema and operational handoff |
| Single cutover | Small application, bounded scope, rehearsable downtime | Full approved parity, backup/restore, new-write recovery |

Keep the same database engine/version and business schema by default. Preserve IDs, data, URLs, auth, permissions, API/UI contracts and integrations. Do not combine engine conversion, frontend rewrite, major dependency upgrade and language port. Quantify the desired latency, reliability or operational benefit using representative workload; no vendor benchmark becomes proof of application speedup.

## Approvals

| Gate | Authorizes only |
|---|---|
| A0 | Named read-only inventory and feasibility questions |
| A1 | Design, compatibility matrix and bounded slice plan |
| A2 | Named target workspace, implementation slice, synthetic fixtures and checks |
| A3 | Named existing-data export/copy/import/backfill, with recovery and data-class scope |
| A4 | Separately scoped rehearsal and separately scoped production transition |
| A5 | Named legacy retirement after accepted recovery window |

```mermaid
flowchart TD
  A[Approved A0 assessment] --> D{Recommendation}
  D -->|STAY_PHP or DEFER or NO_GO| P[Handoff with reasons]
  D -->|GO_TO_DESIGN| G{Owner A1 approval}
  G -->|Yes| S[Bounded design]
  G -->|No| P
  S --> I{Explicit A2 approval}
  I -->|Yes| T[Isolated synthetic slice]
  I -->|No| P
  T --> C[Separate data and cutover gates if needed]
```

A recommendation is not an approval. A0 does not authorize running PHP/Composer/Artisan, tests, DB probes, installers or production access. Capture schema/versions/ledger from permitted evidence or mark UNKNOWN. A1 does not authorize scaffolding. A2 synthetic fixture generation does not authorize copying even sanitized real records; that requires A3. Production routing/cutover and retirement remain separate.

## Assessment deliverables

Use the [assessment](../skills/laravel-go-stack/templates/migration-assessment.md), [compatibility matrix](../skills/laravel-go-stack/templates/migration-compatibility-matrix.md) and [ownership register](../skills/laravel-go-stack/templates/migration-ownership.md). Inventory exact source versions, route actors, policies, Eloquent semantics, schema/ledger, packages and extensions, crypto/sessions, UI, queues, external effects, operational contracts and baseline gaps. Distinguish facts from hypotheses. Identify blocking decisions, risk, alternative retained-PHP boundaries, migration slices, evidence required and first next decision. The [worked order example](../skills/laravel-go-stack/references/worked-migration-assessment.md) is synthetic, DEFER, NOT_RUN, not proof.
