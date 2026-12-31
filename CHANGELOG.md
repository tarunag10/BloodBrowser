# Changelog

## v1.0.0 — 2026-12-31

### Domain
- Raised workspace bounds to 4096 tabs and `limit <= 4096` (previously 1024); the `workspace limit` error string is unchanged.
- Added URL validation: non-blank, `http://` or `https://` prefix (case-sensitive). Violations reuse `invalid tab`.
- Added derived response fields: `active_count`, `suspended_count`, `pinned_count`, `capacity_pct`, `evicted_any`, `evicted_count`, `active_ids`, `suspended_ids`.
- Added `valid_url` and `capacity_pct` helpers; `plan` semantics for existing cases are unchanged.
- Added `bench_pinned_capacity`.

### Tests
- `workflow_tests.blood`: 3 → 15 tests.
- `tests/cases.json`: 3 → 12 fixtures using the full response shape; `tests/integration.py` unchanged and still exact-matches JSON.
- `evals/`: new held-out evaluation harness (18 cases, native scorer, `run.py`, 4 scorer tests).

### Desktop
- Expanded `desktop/main.blood` with `LoadSample`, summary panel (active/suspended/pinned/capacity/selected/status), `analyze_summary`, `ids_text`, and reset helpers.
- Mirrored the new domain in `desktop/workflow.blood`.
- `desktop/desktop_tests.blood`: 3 → 8 tests.

### Docs
- Rewrote `README.md`, added `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE`, `docs/ARCHITECTURE.md`, `examples/valid.json`, `examples/invalid.json`, `evals/README.md`.

## v0.2.0
- JSON CLI with structured response (`ok`, `error`, `active`, `suspended`) alongside the legacy numeric contract.

## v0.1.0
- Initial `tab_admission` kernel and CLI.
