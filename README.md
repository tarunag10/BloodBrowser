# BloodBrowser

Status: **complete v1.0.0**. Native Blood JSON CLI browser-workspace shell kernel that enforces a combined active/pending-tab capacity. It is **not a browser renderer**: it never opens network connections, renders pages, or executes external applications.

BloodBrowser consumes BloodWorks `0.1.1` at immutable revision
`1530f09bf38057655e7bdf5b6d4a698cc35c6191`
([BloodWorks](https://github.com/tarunag10/BloodWorks)).

## Capabilities

- Deterministic workspace planning over `Request { tabs, selected, limit }`.
- Selected and pinned tabs are reserved first, in supplied input order; remaining tabs are promoted into active capacity in input order until `limit` is reached, then suspended in input order.
- Pinned tabs are never suspended; if selected + pinned tabs exceed `limit` the request is rejected (`required tabs exceed limit`).
- Derived metrics: `active_count`, `suspended_count`, `pinned_count`, `capacity_pct`, `evicted_any`, `evicted_count`, plus deterministic `active_ids` / `suspended_ids` lists mirroring `active` / `suspended`.
- Validation: at most 4096 tabs and `limit <= 4096` (`workspace limit`), unique non-zero tab ids, non-blank `http://` or `https://` URLs (`invalid tab`), and `selected` must match an existing tab id (`selected tab not found`).
- Legacy numeric admission contract `tab_admission(open, pending, requested, limit) -> bool` is preserved on the CLI for `"open pending requested limit"` text input.

## JSON contract

stdin (one JSON object):

```json
{
  "tabs": [
    { "id": 1, "url": "https://example.com", "pinned": false },
    { "id": 2, "url": "https://example.org", "pinned": true },
    { "id": 3, "url": "https://example.net", "pinned": false }
  ],
  "selected": 1,
  "limit": 2
}
```

stdout (exit 0):

```json
{
  "ok": true,
  "error": "",
  "active": [1, 2],
  "suspended": [3],
  "active_count": 2,
  "suspended_count": 1,
  "pinned_count": 1,
  "capacity_pct": 100,
  "evicted_any": true,
  "evicted_count": 1,
  "active_ids": [1, 2],
  "suspended_ids": [3]
}
```

Domain rejection returns `ok: false` with the exact error string and zeroed derived fields:

```json
{
  "ok": false,
  "error": "required tabs exceed limit",
  "active": [],
  "suspended": [],
  "active_count": 0,
  "suspended_count": 0,
  "pinned_count": 0,
  "capacity_pct": 0,
  "evicted_any": false,
  "evicted_count": 0,
  "active_ids": [],
  "suspended_ids": []
}
```

Error strings (unchanged from v0.2): `workspace limit`, `invalid tab`, `selected tab not found`, `required tabs exceed limit`.

### Rules and limits

| Rule | Behaviour |
| --- | --- |
| `tabs.len()` | `0..=4096`; `> 4096` → `workspace limit` |
| `limit` | `0..=4096`; `> 4096` → `workspace limit`. `limit = 0` is accepted by validation but any selected or pinned tab then fails with `required tabs exceed limit` |
| `tab.id` | non-zero and unique within the request; otherwise `invalid tab` |
| `tab.url` | non-blank and prefixed with `http://` or `https://` (case-sensitive); otherwise `invalid tab` |
| `selected` | must equal the id of one of the tabs; `0` is **not** a wildcard and returns `selected tab not found` |
| ordering | active begins with `selected` then pinned tabs in input order, followed by promoted tabs in input order; suspended keeps input order |
| `capacity_pct` | `floor(active_count * 100 / limit)`; `0` when `limit = 0` |
| `evicted_any` / `evicted_count` | `suspended_count > 0` / `suspended_count` |
| stdin size | maximum 1 MiB |

Exit codes: `0` valid JSON (even when `ok: false`), `1` I/O failure or input too large, `2` malformed JSON or unparsable legacy input.

## Commands

Requires Blood `0.0.28`, Clang 16+ and Git.

```sh
blood pkg lock
blood pkg fetch
blood check
blood lint          # 0 findings
blood test
blood test --engine native
blood build blood_browser.main -o app
python3 tests/integration.py
blood bench
```

Run the CLI directly:

```sh
./app < tests/example.json
./app < examples/valid.json
./app < examples/invalid.json
printf '1 2 1 4\n' | ./app    # legacy contract: accept
```

## Tests

- `workflow_tests.blood` — 15 domain tests (JSON happy paths, pinned beyond capacity, exactly at limit, limit 0, 4096 accepted, 4097 rejected, duplicate ids, URL rules, invalid selected, determinism, derived counts and percentages).
- `engine_tests.blood` — 3 tests for `tab_admission`.
- `tests/cases.json` — 12 end-to-end fixtures with the full response shape; `tests/integration.py` runs `./app` on each and asserts exact JSON equality and exit code 2 for malformed input.
- `evals/eval_tests.blood` — 4 scorer tests.

## Evals

`evals/` holds 18 held-out cases scored by a native Blood binary against `process_json`:

```sh
python3 evals/run.py
# eval: 18/18 cases passed, pass_rate_bps=10000, failed_ids=[]
```

The harness exits 0 only when `pass_rate_bps >= 9000`. See `evals/README.md` for methodology.

## Benchmarks

```sh
blood bench
```

- `bench_workflow` — end-to-end `process_json` on the contract sample.
- `bench_pinned_capacity` — pinned-only workspace reservation path.
- `bench_kernel` — `tab_admission` kernel.
- `desktop:bench_desktop_action` — desktop `analyze` path.

## Desktop app

`desktop/` is a native UI shell that mirrors the domain (`desktop/workflow.blood`, exact source mirror) and renders a header, description, editable JSON input, **Analyze / Load sample / Clear** buttons, and a summary panel with active/suspended id lists, pinned count, capacity percentage, selected tab and a status line.

```sh
cd desktop
blood pkg lock
blood check
blood test
blood bench
```

## Architecture

1. `workflow.blood` — pure domain (`plan`, `process_json`, `valid_url`, `capacity_pct`) and benchmarks.
2. `engine.blood` — `tab_admission` kernel built on `bloodworks.fits`.
3. `main.blood` — JSON/legacy CLI front end, exit codes 0/1/2.
4. `desktop/` — UI app mirroring the domain and consuming BloodWorks and `ui`.
5. `evals/` — held-out evaluation binary and Python runner.

See `docs/ARCHITECTURE.md` for details.

## Honest limitations

- Not a browser engine: no rendering, navigation, networking, persistence or sandboxing.
- Single-pass, in-memory planning; no streaming, concurrency or state retained between invocations.
- URL validation is prefix-only (`http://` / `https://`); it does not parse or resolve URLs.
- `active_ids` / `suspended_ids` duplicate `active` / `suspended` for consumers that prefer explicitly named ordering lists.
- Desktop app is a thin shell around the same pure domain; no file pickers, theming options or history.
- Evals cover the deterministic planner surface only; no fuzzing or property testing yet.

## Blood fleet

Part of the [BloodWorks](https://github.com/tarunag10/BloodWorks) Blood fleet — hub README, [catalog](https://github.com/tarunag10/BloodWorks/blob/main/catalog.json) and the generated [verification ledger](https://github.com/tarunag10/BloodWorks/blob/main/docs/FLEET_VERIFICATION.md).

<details>
<summary>All 30 Blood repositories</summary>

- [BloodWorks](https://github.com/tarunag10/BloodWorks) — hub: catalog, ledger, shared packages
- [Blood-AI-Switchboard](https://github.com/tarunag10/Blood-AI-Switchboard)
- [BloodAPI](https://github.com/tarunag10/BloodAPI)
- [BloodAgentOS](https://github.com/tarunag10/BloodAgentOS)
- [BloodBenchmark](https://github.com/tarunag10/BloodBenchmark)
- [BloodBrowser](https://github.com/tarunag10/BloodBrowser)
- [BloodBuild](https://github.com/tarunag10/BloodBuild)
- [BloodCache](https://github.com/tarunag10/BloodCache)
- [BloodCode](https://github.com/tarunag10/BloodCode)
- [BloodContextForge](https://github.com/tarunag10/BloodContextForge)
- [BloodContract](https://github.com/tarunag10/BloodContract)
- [BloodDB](https://github.com/tarunag10/BloodDB)
- [BloodDeploy](https://github.com/tarunag10/BloodDeploy)
- [BloodDocument](https://github.com/tarunag10/BloodDocument)
- [BloodDrive](https://github.com/tarunag10/BloodDrive)
- [BloodEvidence](https://github.com/tarunag10/BloodEvidence)
- [BloodFlow](https://github.com/tarunag10/BloodFlow)
- [BloodGit](https://github.com/tarunag10/BloodGit)
- [BloodInference](https://github.com/tarunag10/BloodInference)
- [BloodLegalLint](https://github.com/tarunag10/BloodLegalLint)
- [BloodObserve](https://github.com/tarunag10/BloodObserve)
- [BloodQueue](https://github.com/tarunag10/BloodQueue)
- [BloodReason](https://github.com/tarunag10/BloodReason)
- [BloodRegulatory](https://github.com/tarunag10/BloodRegulatory)
- [BloodResearch](https://github.com/tarunag10/BloodResearch)
- [BloodStudio](https://github.com/tarunag10/BloodStudio)
- [BloodTerminal](https://github.com/tarunag10/BloodTerminal)
- [BloodTest](https://github.com/tarunag10/BloodTest)
- [BloodTransaction](https://github.com/tarunag10/BloodTransaction)
- [BloodVector](https://github.com/tarunag10/BloodVector)

</details>
