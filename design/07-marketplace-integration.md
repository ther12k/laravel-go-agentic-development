# Canonical source, pinned distribution and ZCode integration

## Ownership model

Canonical repository: `https://github.com/ther12k/laravel-go-agentic-development.git`. It did not exist when checked on 2026-12-03 and was created on 2026-12-04 by explicit owner instruction, which covered creation and the initial push only; this design grants no further remote action. Canonical skill: `skills/laravel-go-stack/`. The general Kit consumes a generated, byte-identical copy. Retain the existing Rust canonical repo, pin and profile unchanged. Elysia remains default. Do not create overlapping lifecycle skills or another fixed starter.

```mermaid
flowchart TD
  G[Canonical Go skill repository] --> P[Approved licensed Go commit]
  R[Existing canonical Rust profile] --> K[Agentic Development Kit]
  P --> I[Deterministic generated Go copy and lock]
  I --> K
  K --> Z[ZCode marketplace]
```

Proposed names: standalone `laravel-go-stack`; bundled `agentic-development:laravel-go-stack`. Verify actual supported client version, plugin namespace and directory layout. No automatic Boost or native discovery claim. Resources must stay inside the whole copied directory; read relative to actual returned skill base. Avoid symlinks/submodules/install hooks. Standalone user needs lifecycle skills separately. Preserve native `.agents/skills/` in generated applications; Go and Rust share some native skill names, so ensure project-language scoping.

## Import preflight and version

Read the actual Kit repository, current manifests, existing Rust importer and regression tests, open issues/PRs and release allocation. Last reported Kit 4.3.0 distribution is `93e5876949506922193c064fe1c331f6fe005882`; its later evidence record is `61cd2ec54cbd33f7d72895365efeb7746166e8c7`. Those are historical project baselines, not a verified current main. The importer is not generic: `scripts/import_laravel_rust.py` hard-codes the Rust lock path, the `LARAVEL-RUST-LICENSE` file, both literal skill paths and the canonical repository regex, and `scripts/validate.py` asserts the plugin root contains exactly `.zcode-plugin`, `skills` and `LARAVEL-RUST-LICENSE`. Reuse means parameterizing those points and adding the Go profile to the existing checks, not writing a second importer. Propose 4.4.0 only if available and consistent with approved version strategy. Do not overwrite existing feature plans. Never invent a standalone release or source SHA. A validated published standalone revision must precede redistribution.

## Generated-copy contract

| Field | Proposed value |
|---|---|
| Source repository | Approved standalone Go repository exact HTTPS URL |
| Source commit | Full approved licensed Git commit, not known yet |
| Source subtree | `skills/laravel-go-stack/` |
| Destination | `plugins/agentic-development/skills/laravel-go-stack/` |
| License | Source LICENSE and required notices in distributed plugin, e.g. `LARAVEL-GO-LICENSE`, outside copied subtree |
| Lock | `vendor/laravel-go-stack.lock.json`, schema-versioned deterministic JSON |
| Importer | Reuse proven importer logic where possible; avoid duplicating path/security implementation |

Record canonical URL, exact commit, source/destination paths, Kit version, sorted relative regular file inventory, byte lengths, lowercase SHA-256, license/notices metadata. Serialize deterministically with no machine paths or timestamps. Copy exact Git blob bytes without newline normalization. Keep lock and importer outside shipped plugin. No manually edited generated copy; updates are deliberate pin-change PRs. Verify source commit exists and its content/licensing has been approved. The lock's declared pin is not itself approval of a new revision.

## Generation and containment

Fetch exact commit into isolated temporary Git repository without checkout/executing upstream code, using a reviewed Git configuration and bounded subprocesses; avoid inherited repo overrides, external helpers, arbitrary repository redirects or credentials. Reject wrong repository, invalid commit, symlinks, submodules, executable/nonregular entries, disallowed paths/types, duplicates, path/case collisions on supported filesystems and escaping entries. Validate existing ancestor components, final path types and containment before any read/deletion/write, including license and lock. Reject symlinked roots/parents, linked or unexpected files as appropriate; do not follow links. The path used in each check must be **Kit-relative**, not profile-relative. Preflight all planned paths before deleting anything. Prefer staging validated content in a run-owned temporary sibling directory and a recoverable replace strategy; avoid a partially published generated tree on failure. Recheck containment before writes. Treat concurrent mutation as unsupported unless robustly handled; do not claim a general sandbox from path checks. Lock writes must be bounded to intended file and not clobber user changes.

## Verification and CI

Two distinct checks:

- Offline copy vs lock: validate source/destination schema, canonical repository, approved path types, full actual inventory and bytes including license. Reject missing/extra/modified entries. Prefer verifying committed Git blobs when checking candidate content, with explicit worktree integrity checks for local generation; detect line ending or mode changes instead of rewriting upstream bytes.
- Upstream authenticity: reconstruct inventory from exact pinned upstream Git objects; require complete agreement with lock and actual copy. Reject coordinated edits to copy and lock, unreachable pin and unexpected entries independently. A successful local manual probe is not hosted enforcement. Add a required bounded authenticity step in `validate-package` for Go; preserve Rust authenticity and all existing checks. No moving-main fallback or ignored errors; upstream reachability is a disclosed dependency.

Use the existing Kit validator and test structure. Regression tests must exercise successful default full-CLI generation when destination/license absent, byte-identical regeneration, `--write-lock` then generation, verify and authenticate. Negative cases cover parent symlink to sibling test directory (unchanged sentinel), symlinked lock/license and generated file, unsafe paths/modes, unexpected/missing/modified files, coordinated changes and unavailable pin. Local synthetic Git sources only for fixture tests, no code execution. Test failures before mutation and positive generation after containment changes. See [package-validation specification](11-package-validation-and-governance.md).

## Lifecycle dispatch and release

Add only concise opt-in references in initialize/adopt. Fresh Go discovery requires beta/stack decision. Existing official Go stays Go; ordinary PHP stays PHP; explicit Go migration needs A0. Do not alter Rust selection, shared native skill ownership or Elysia default. Update catalog, manifest, documentation and acceptance, retaining current behavior. Green CI is static package evidence. A merged main-backed marketplace can distribute immediately even without tags/releases; distinguish that from a versioned release. Installation is separate authorization. See [install prompt](../prompts/install-smoke-test.md). Keep canonical source, tested Kit distribution and subsequent evidence-document commit separate.
