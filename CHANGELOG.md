# Changelog

## Unreleased

- Established the standalone repository for the experimental `laravel-go-stack` skill: fresh Laravel Go initialization, existing Laravel Go adoption, and explicitly authorized PHP Laravel-to-Go migration assessment.
- Pinned the framework research snapshot to skeleton `37f23314e35af2cbd8ee928cb2bb922aaa2207ce` (`go.laravel.com` `v0.1.1`) and citations to framework tag `v0.1.1`, replacing citations of the moving `0.x` documentation head.
- Corrected the framework facts: module is always `app`, `NoTransaction` migrations re-run from the first statement after failure, test database copies are documented for PostgreSQL and MySQL only, `DB_CONNECTION` does not select the test database, auto-increment IDs survive rollback, and `SERVER_SHUTDOWN_TIMEOUT`, `queue:restart` and `schedule:interrupt` govern release behaviour.
- Removed stale Rust terminology from the compatibility matrix.
- Added MIT licensing, the contribution and security policies, MIT-licensed static `docs-package` validation with negative fixtures, and a pinned GitHub Actions workflow.
- Added the synthetic, unexecuted read-only migration assessment and the acceptance references, all `NOT_RUN`.

The initial public design is a research snapshot, not a marketplace version or a runtime acceptance result. No tag or release is implied.
