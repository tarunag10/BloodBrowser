# Evals

Held-out evaluation harness for BloodBrowser.

## Methodology

- **Golden cases**: `evals/cases.json` contains 18 held-out cases, each with an `id`, a raw JSON `input` string (fed to `process_json`) and the exact `expected` `Response` object. Cases are disjoint from `tests/cases.json` and cover pinned/selected reservation order, promotion order, exactly-at-limit, limit 0 rejection, pinned-beyond-capacity, duplicate ids, zero id, blank and scheme-less URLs, uppercase scheme rejection, missing selection, empty tab list, `limit` over 4096, partial capacity percentages and derived counts.
- **Scorer**: `evals/eval.blood` builds into a native binary via `blood build blood_browser.eval_app.main -o evals/eval_app`. It reads the cases path from `std.os.args()[0]` (default `evals/cases.json`), runs `process_json` on each input, decodes the result into `Response` and compares **all twelve fields** with `responses_equal` (order-sensitive id lists are compared element by element). Decode failures count as failures.
- **Report**: prints a single JSON line `{total, passed, failed, pass_rate_bps, failed_ids}` to stdout. `pass_rate_bps` is rounded to the nearest basis point (`score_bps(total, passed)`).
- **Threshold**: exit code 0 iff `pass_rate_bps >= 9000` (90.00%), otherwise 1. Empty input yields 0 bps and fails.
- **Runner**: `python3 evals/run.py [cases.json]` rebuilds the binary, executes it on the held-out cases, prints the summary, asserts the threshold and that `passed + failed == total`.

## Running

```sh
python3 evals/run.py
# eval: 18/18 cases passed, pass_rate_bps=10000, failed_ids=[]
```

Scorer helpers (`score_bps`, `threshold_ok`, `responses_equal`) are unit-tested in `evals/eval_tests.blood` and run as part of `blood test`.
