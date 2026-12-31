# BloodBrowser architecture

## Layers

1. **Domain (`workflow.blood`)** — pure, capability-free functions and records.
   - `Tab { id, url, pinned }`, `Request { tabs, selected, limit }`.
   - `Response` with the original four fields (`ok`, `error`, `active`, `suspended`) followed by derived metrics: `active_count`, `suspended_count`, `pinned_count`, `capacity_pct`, `evicted_any`, `evicted_count`, `active_ids`, `suspended_ids`.
   - `valid_url(url) -> bool` — non-blank with `http://` or `https://` prefix.
   - `capacity_pct(active_count, limit) -> u64` — floor percentage, `0` when `limit = 0`.
   - `plan(req) -> Response` — two-pass algorithm:
     1. Validate every tab (`workspace limit` on bounds, `invalid tab` on id 0 / duplicate id / bad URL) while collecting `seen`, `pinned_count` and reserving `active` for the selected tab and all pinned tabs in input order.
     2. Require `selected` to be in `seen` (`selected tab not found`), require the reserved set to fit (`bloodworks.fits(0, active.len(), limit)` → `required tabs exceed limit`), then promote remaining tabs in input order while `active.len() < limit` and suspend the rest.
   - Error responses are produced by `bad(message)` with zeroed lists and metrics.
   - Benchmarks: `bench_workflow` (JSON path), `bench_pinned_capacity` (reservation path).

2. **Kernel (`engine.blood`)** — `tab_admission(open, pending, requested, limit) -> bool` built on `bloodworks.fits`, preserving the legacy numeric contract; `bench_kernel`.

3. **CLI (`main.blood`)** — reads at most 1 MiB from stdin. Text starting with `{` is decoded as a `Request` and answered with `process_json`; otherwise four space-separated unsigned decimals use `tab_admission` and print `accept` / `reject`. Exit codes: `0` success, `1` I/O error, `2` malformed/overflow/JSON failure.

4. **Desktop (`desktop/`)** — `desktop/workflow.blood` mirrors the domain in namespace `browser_desktop`; `desktop/engine.blood` mirrors the kernel; `desktop/main.blood` holds `State`, `Summary`, `Msg { Edit, Analyze, LoadSample, Clear }`, `analyze_summary`, `analyze`, `reset_state`, `apply_summary`, `draw`, `on`, `main` and `bench_desktop_action`.
   - `analyze_summary` decodes the input as `Request` (to display `selected`), runs `process_json`, then maps the `Response` into summary lines. Domain errors become the status line; malformed input reports `Invalid JSON`; oversized input reports `Input exceeds 1 MiB`.
   - The UI is a single column: header text, description, JSON field, action row, and a summary panel with active/suspended/pinned/capacity/selected/status labels.

5. **Evals (`evals/`)** — `eval.blood` defines `EvalCase { id, input, expected }`, `EvalReport { total, passed, failed, pass_rate_bps, failed_ids }`, `score_bps` (nearest basis point), `threshold_ok` (>= 9000), `responses_equal` (all 12 fields), `eval_main` (reads the cases path from `std.os.args()[0]` or `evals/cases.json`) and a `blood_browser.eval_app.main` wrapper used as the build entry. `run.py` builds the binary, runs it on held-out cases and asserts the threshold.

## Data flow

```
stdin JSON -> Request --plan--> Response -> std.json.encode -> stdout
                 |                  ^
                 +-- valid_url -----+-- capacity_pct / bloodworks.fits
```

Desktop reuses the same pipeline in-process; evals score `process_json` output against golden `Response` values.

## Capacity model

Active capacity is `limit`. Reserved tabs (selected + pinned) are placed first and are never demoted; if they alone exceed `limit` the request fails. Every other tab is admitted in input order while capacity remains, otherwise suspended. `capacity_pct` is the floor of `active_count * 100 / limit`.

## Determinism

Input order is the only ordering input. No hashing, time, randomness or environment reads influence `plan`.
