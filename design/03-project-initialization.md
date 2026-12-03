# Fresh project initialization and existing Go adoption

Follow the installed lifecycle skill's gates. Do not create another governance framework. The phases below are a design mapping, not extra approval grants. The first response should ask unanswered consequential questions; if an existing repo is present, stop and resolve scope before any scaffold.

## Discovery interview

| Decision group | Ask only what is unresolved |
|---|---|
| Product | User roles, workflows, MVP, non-goals, acceptance outcomes |
| Data | Single-tenant/multi-tenant, invariants, retention, money/time semantics |
| UI/API | Existing designs, Inertia needs, mobile/external API, accessibility/locales |
| Stack | Explicit Go preference and beta risk, engine, optional services, compatibility |
| Deployment | Host/container architecture, scale, budget, secrets, RPO/RTO |
| Governance | Repository owner/visibility/plan, CI capacity, remote authority, review gates |

Confirm decision IDs, source, owner, status and approval scope; separate blocking from deferred. Offer a recommendation if the owner requests it, not a fabricated decision. Do not infer beta acceptance from framework name. Use Elysia as the Kit recommendation unless an approved alternative is chosen.

## Phase G0 — read-only discovery

Check workspace identity and freshness, Git status, capacity and Docker availability with approved harmless commands. Inspect only relevant files. Research exact upstream release and module/toolchain compatibility, supported database and platform. Avoid `go env` full dumps, module downloads or application execution before permission. Propose the engineering contract and beta-risk decision. Gate: approved discovery scope and broad stack.

## Phase G1 — product and architecture

Produce an approved PRD with stable requirement IDs, acceptance criteria, roles/tenancy, critical workflow semantics and non-goals. Define UI journeys and responsive/error/empty/loading states; no unnecessary fixed UI component architecture. Create system context, ERD, sequence, deployment diagram, threat and operational assumptions, decisions and prioritized issues. Draw current versus proposed separately. Keep docs canonical, not duplicative. Gate: PRD/design, exact foundation and implementation authorization.

### Illustrative request sequence (not an implemented API)

```mermaid
sequenceDiagram
  actor U as User
  participant B as Browser / Inertia
  participant H as Go handler
  participant P as Policy / domain action
  participant D as Approved DB
  U->>B: Submit approved form
  B->>H: HTTP request with identity
  H->>P: Validate and authorize
  alt Denied or invalid
    P-->>H: Typed failure
    H-->>B: Approved error contract
  else Authorized
    P->>D: Transactional domain operation
    D-->>P: Commit result
    P-->>H: Outcome
    H-->>B: Response or redirect
  end
```

### Illustrative minimal ERD

```mermaid
erDiagram
  ACCOUNT ||--o{ USER : contains
  ACCOUNT ||--o{ ITEM : owns
  ACCOUNT {
    bigint id PK
  }
  USER {
    bigint id PK
    bigint account_id FK
  }
  ITEM {
    bigint id PK
    bigint account_id FK
    string name
  }
```

This ERD is a fictional teaching example, not a mandatory tenancy model. Use actual approved product entities and framework-managed tables. Verify migration names, constraints, indexes, deletion behavior and authorization tests.

## Phase G2 — approved engineering foundation

Inspect the approved installer and scaffold source first. Create only in named persistent isolated workspace. Pin Go, Node and service images; avoid host changes. Retain native AGENTS.md and skills. Establish test guard before first app boot/test/migration. Create Docker development and verification environments, locked dependencies, minimal approved vertical slice, actual checks and GitHub drafts. No remote creation, push or deployment without separate approval. Do not generate extra services just because the framework offers them.

Illustrative additions to the actual native skeleton:

```text
.github/workflows/ci.yml
.github/ISSUE_TEMPLATE/
.github/pull_request_template.md
docs/product/PRD.md
docs/product/ui-ux.md
docs/architecture/system-design.md
docs/architecture/erd.md
docs/architecture/sequences.md
docs/architecture/deployment.md
docs/decisions.md
docs/engineering/contract.md
docs/engineering/foundation-report.md
scripts/                 # adapt native commands
Dockerfile
compose.yaml
compose.verify.yaml
```

Do not force these exact names over existing canonical docs. Prefer one clear entrypoint each for dev/check/test/verify. No duplicate generic scaffolding framework. Existing Go adoption uses read-only inventory, safe baseline and approved slices; keep working controls and native directory structure.

## Phase G3 — verification and handoff

Use [verification](05-testing-and-ci-cd.md), [acceptance](06-acceptance-and-handoff.md), and the [engineering contract](../skills/laravel-go-stack/templates/engineering-contract.md). Deliver exact approved source revision, actual commands, passing/failing/blocked checks, Docker/image and migration evidence, issue drafts/PRs where authorized, open decisions, risks and next task. Distinguish local and GitHub checks and protections. Exit into issue-driven development once minimum foundation is verified; release readiness is a separate gate.
