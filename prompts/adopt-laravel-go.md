# Prompt — adopt an existing Laravel Go application

Use `adopt-project` and the installed `laravel-go-stack` profile. Preserve the existing official Laravel Go application, actual database engine/version, native guidance, public contracts, business behavior, working changes and deployment. If inspection shows a different stack, report that fact and keep it; no implicit migration.

Start with read-only inventory of repository, module/toolchain/lockfiles, architecture/docs, native handlers/models/services, configuration, test bootstrap and all DB targets, Docker, CI/governance and deployment. Inspect relevant source before running any scripts or tests. Identify existing controls to keep, improvements, suspected defects, reproduced failures (only if actually run), and open decisions. Assess Go concurrency, context cancellation, module and dependency security, migration registration/history, runtime assets and worker/scheduler lifecycle where relevant.

Propose safe isolated baseline and phased adoption issues. Use persistent task workspaces, explicit test configuration, isolated same-engine targets and owned cleanup. Do not re-scaffold, rewrite architecture or force PostgreSQL. Do not confuse green test claims with actual execution. Keep outstanding debt in existing tracker; end adoption at agreed minimum foundation and handoff. Use [framework](../skills/laravel-go-stack/references/framework.md) and [delivery](../skills/laravel-go-stack/references/delivery.md).

No source changes, test execution, installs, migrations, production access, remote writes or deployments until separately approved. Ask unresolved consequential decisions and stop at Gate 1.
