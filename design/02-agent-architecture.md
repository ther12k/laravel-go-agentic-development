# Agent architecture and instruction ownership

```mermaid
flowchart TD
  K[Agentic Development Kit lifecycle] --> I[initialize-project]
  K --> A[adopt-project]
  I --> S{Explicit stack decision}
  S --> E[Elysia recommended]
  S --> R[Laravel Rust optional]
  S --> G[Laravel Go optional]
  A --> P{Existing stack and intent}
  P -->|Ordinary PHP| H[Keep PHP]
  P -->|Existing Go| G
  P -->|Explicit PHP to Go A0| G
  G --> N[Project native Go skills and module docs]
  E --> W[Normal issue-driven development]
  R --> W
  H --> W
  N --> W
```

`work-on-issue` is a roadmap idea unless the inspected Kit actually includes it. Do not implement it as part of this stack profile. The profile supplies stack choices, Go-specific safety and migration guardrails. The lifecycle skills own PRD, planning, approvals, governance, issue and evidence workflows. Native framework instructions own Go APIs and idioms. Project instructions own actual business invariants, commands and module boundaries. Owner approval is scope-specific and never expands runtime permissions by itself.

## Native framework guidance

The Go skeleton includes seven `.agents/skills` entries: writing-laravel-go-apps, database-and-models, validation-and-input, auth-and-authorization, queues-and-workflows, testing-laravel-go-apps, inertia-frontend. Load only relevant skills from the actual project. Several names overlap with Laravel Rust's native guidance; do not resolve ambiguous global names by guesswork. Keep upstream AGENTS.md, append governance and record any conflict resolution. Locate version-matched documentation from the installed module via the native guide/helper after inspecting it; no unapproved helper execution or global cache searches.

ZCode profile resources are explicit relative reads from the directory of the selected installed SKILL.md. Do not assume `.agents/skills`, marketplace namespaces, Boost adapters or multi-selection behave identically across versions; record actual discovery. Expected standalone identity `laravel-go-stack`; future bundled `agentic-development:laravel-go-stack`. A failed reference is a blocker, not a reason to fabricate guidance.

## Operating contract

Use absolute validated task workspaces, preserve original dirty trees, check ancestry and permissions before writing/pushing, budget resources and use owned cleanup. A worktree is not a security boundary. Track approval, execution phase, evidence and next action in a durable [checkpoint](../skills/laravel-go-stack/templates/task-checkpoint.md). Read it on resume, validate current state, do not repeat completed tasks. Restrict repeated unsuccessful attempts against the same cause to two unless new evidence justifies a scoped attempt; never bypass limits/approvals.

Use observed/suspected/reproduced/proposed/unknown finding labels. A design recommendation is not execution approval. Keep pre-run records immutable and corrections append-only. Never claim plan output, green static checks, or unchanged final hashes prove all prohibited operations were prevented. Report configured, local, remote and enforced controls separately. End adoption when minimum safe engineering foundation and backlog handoff are achieved, not when every debt item disappears.
