## Scope

<!-- Link the existing issue when applicable. Note the affected modes and what is out of scope. -->

## Verification

<!-- Record commands, results and revision. Mark unrun or inapplicable checks explicitly. -->

| Evidence | Result |
|---|---|
| Static docs-package validation (`npm run check:docs`) | |
| Installed ZCode invocation and packaged resources | |
| Framework execution (Go build, `go test`, Laravel CLI) | |
| Same-engine migration parity and rollback | |

## Review

- [ ] Reviewed affected mode boundaries, approvals, database assumptions and the `app` module identity; static validation does not establish migration safety.
- [ ] Checked framework claims against the pinned revision, and marked anything unverifiable as UNKNOWN rather than inferred.
- [ ] Checked for credentials and private data; examples and fixtures are sanitized and their execution status is clear.
- [ ] Updated the Unreleased changelog when the user-facing contract changed.
