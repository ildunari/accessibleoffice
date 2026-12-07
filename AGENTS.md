# Codex Operating Notes

## Checkpoint Commit/Push Expectation

When finishing a meaningful verified checkpoint in this repo, commit and push the intended changes without waiting for a separate prompt if a remote/upstream is available. Before committing, inspect status/diff, run the smallest meaningful verification, and exclude unrelated, generated, local-only, or ambiguous files; report any exclusions clearly. If verification fails, no remote/upstream exists, or the dirty state is ambiguous, stop and report the blocker instead of forcing a commit.

## Housekeeping

- Delete Python build output (`dist/`, `build/`, `*.egg-info/`) and caches (`.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `htmlcov/`, `.coverage`) once no longer needed.
- For the desktop app, delete `desktop/dist/` and the downloaded binaries and wheel in `desktop/src-tauri/resources/` after a build; in `desktop/src-tauri/target/`, keep only the latest release bundle.
- Delete `artifacts/` diagram exports, `*.bak` files, and `.a11yfix/` backups or finished `~/.a11yfix/batches/<id>/` folders that your own test or smoke runs created; leave the user's resumable batches alone.
- Remove superseded dated reviews and evals in `docs/` and finished plans in `docs/superpowers/plans/`; when CLI behavior, rules, manifest fields, or build steps change, update `README.md`, `desktop/BUILD.md`, `docs/manifest-schema.md`, `docs/rule-catalog.md`, or `docs/officecli-cookbook.md` in the same change.
