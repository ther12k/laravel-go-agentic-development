# Validation record

This file records what was actually executed for this repository and what was not. It is not an acceptance record for any application. Read the evidence classes separately: a green static check proves package structure, nothing more.

## Executed, 2026-12-03

Environment: Linux, Node `v22.14.0`, npm `11.4.1`, from a local working tree on branch `main` before any remote was configured.

| Command | Result |
|---|---|
| `npm ci --ignore-scripts` | exit 0; pinned dependencies installed with lifecycle scripts disabled; `found 0 vulnerabilities` |
| `npm run check:docs` | exit 0; `20` Node tests passed, `0` failed; package scan reported `48` Markdown files and `15` Mermaid diagrams |

The `check:docs` script runs `node --test tests/docs-package.test.mjs` followed by `node scripts/check-docs.mjs`. The test file passes 20 cases, including frontmatter rejection, missing required resources, package link escapes, broken anchors, unclosed fences, invalid Mermaid, redacted credential reporting, symlink and hard-link refusal, and refusal of a symlinked ancestor above the package.

## Hosted run, 2026-12-03T22:33Z

The first run of the committed workflow, triggered by the initial push to the canonical remote.

| Field | Observed value |
|---|---|
| Workflow | `Docs package validation` (`.github/workflows/docs-package.yml`) |
| Run / job | `47218666873` / `144654778473` |
| Event / branch / attempt | `push` / `main` / `1` |
| Head commit | `bf535094fdacd3478a36acf544e47a9e5195c6e3` |
| Conclusion | `success`; every step `success` |
| Runtime | job 15 s, run 18 s (22:33:49Z to 22:34:07Z) |
| Toolchain in the run | Node `v22.23.5` from the runner cache; `npm ci --ignore-scripts` added 192 packages |
| Check output | `# pass 20`, `# fail 0`; `Docs package validated: 48 Markdown files, 15 Mermaid diagrams` |

Run URL: <https://github.com/ther12k/laravel-go-agentic-development/actions/runs/47218666873>.

This is static package evidence at exactly that commit. It does not show that the skill is installed or invoked, that a Go application builds, or that any migration works. No branch protection, required check or label configuration exists; the run succeeded on `main` but nothing requires it to. The commit that adds this section triggers its own run, which is deliberately not recorded here, because a record cannot contain the result of the run that publishes it.

## Upstream facts re-verified during this work

Read through the GitHub API against the exact revisions, not from memory:

- Skeleton `37f23314e35af2cbd8ee928cb2bb922aaa2207ce`, dated 2026-12-03T01:44Z, commit message `Require go.laravel.com v0.1.1`; `go.mod` declares `module app`, `go 1.27`, `require go.laravel.com v0.1.1`.
- Framework tag `v0.1.1` resolves to commit `f4620ed7a36346886f0d6c09e8a3aaf1cf951538`, 2026-12-03T00:11Z. The `0.x` documentation head is two commits ahead and every `docs/*.md` blob differs, which is why this repository cites the tag.
- Go module proxy lists `v0.1.0` and `v0.1.1` only; `v0.1.1` is latest.
- Skeleton contains seven native skills, `AGENTS.md`, `CLAUDE.md`, `bootstrap/app.go` wiring `Drivers`, `Migrations` and `Schema: schema.Dumps`.

## Corrected from the supplied design package

These were defects in the reviewed archive, fixed here and recorded so they are not reintroduced:

- The archive claimed the skeleton declared `go.laravel.com v0.1.0`; that same commit declares `v0.1.1`.
- The archive cited root-level documentation at `75a68687…`, which is not the released `v0.1.1` content. Citations now target the tag.
- The archive's compatibility matrix still referred to "crates" and "crate equivalents", Rust vocabulary in a Go profile.
- The archive never stated that the Go module is fixed as `app`.
- Forward-only recovery omitted `NoTransaction` semantics: each statement commits, and a failed run re-executes the whole migration, so it must be safe to run twice.
- Test-database guidance implied numbered copies for all server engines; the docs state PostgreSQL and MySQL only, so MariaDB derivation is now marked BLOCKED pending proof.
- Release guidance omitted `SERVER_SHUTDOWN_TIMEOUT`, `queue:restart` and `schedule:interrupt`.

## Not executed

- No Go toolchain invocation: no `go build`, `go test`, `go vet`, `gofmt`, `go mod`, race detector or `govulncheck`.
- No Laravel CLI installation, `laravel new`, `laravel dev` or application scaffold.
- No Docker build, Compose run, database service, migration, seed, cutover or data movement.
- No ZCode installation or invocation of the skill; the bundled skill has never been loaded by an agent in this work.
- No pull-request-triggered run, and no verification of required checks or branch protection; only the single `push` run recorded above has executed.
- No framework compatibility conclusion. Mermaid diagrams were parsed for syntax only, never rendered.

## Open owner decisions

Enable labels and branch protection, pin a Kit import, install and smoke-test the bundled skill, and select any pilot application. Each is a separate authorization. The design and this validation record do not grant them. The repository itself was created and published on 2026-12-04 by explicit owner instruction; that instruction covered only creation and the initial push.
