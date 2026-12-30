# BloodBrowser

**Experimental v0.2 JSON CLI; not a finished desktop application.** Original browser workspace shell; this kernel enforces a combined active/pending-tab capacity. It is not a browser renderer.

Consumes BloodWorks 0.1.1 at immutable revision `1530f09bf38057655e7bdf5b6d4a698cc35c6191`. [BloodWorks](https://github.com/tarunag10/BloodWorks).

## Run native CLI

Requires Blood 0.0.26, Clang 16+ and Git. Run `blood pkg lock`, `blood pkg fetch`, `blood check`, `blood lint`, `blood test --engine native`, `blood build blood_browser.main -o app`, then `printf '1 2 1 4\n' | ./app`. The legacy command accepts four unsigned decimal fields separated by spaces. The v0.2 command accepts a JSON object on stdin, returning a structured JSON result. Malformed input exits 2. Domain rejection returns an object with ok=false. This command is a small deterministic kernel interface, not a GUI.

## Structured workflow

Workspace session planner: validates tab identifiers, reserves the selected and pinned tabs, and deterministically partitions active and suspended tabs under a capacity limit. The supplied tab ordering is priority order.

```sh
./app < tests/example.json
```

Input and expected response examples are in `tests/cases.json`. The CLI is read-only and does not execute external applications. The maximum input size is 1 MiB. Verify the full JSON output and malformed input handling with `python3 tests/integration.py` after building.

## Contract

`tab_admission(open: u64, pending: u64, requested: u64, limit: u64) -> bool`

## Benchmarks

Run `blood bench` on the same pinned toolchain and hardware for repeated results. No measured results have been claimed before CI verification.

## Remaining work

CEF adapter, navigation, tab/session persistence, split view, annotations, search and MCP; Chromium security updates and sandbox tests.

The compiler is pre-alpha. Use reviewed mature external components for security-sensitive networking, credentials and native sandboxing.
