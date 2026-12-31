# BloodBrowser native desktop app

Native Blood UI shell for the BloodBrowser tab capacity planner. It invokes the same pure domain as the CLI, mirrored verbatim in `desktop/workflow.blood` (excluding benchmarks), and depends on BloodWorks `0.1.1` (`1530f09bf38057655e7bdf5b6d4a698cc35c6191`) plus the `ui` package with FFI/callback grants for the window host.

## What it shows

- Header and description.
- Editable JSON input prefilled with the contract sample; **Edit** resets the summary.
- Buttons: **Analyze**, **Load sample**, **Clear** (`Msg { Edit, Analyze, LoadSample, Clear }`).
- Summary panel: active tab count with ids, suspended tab count with ids, pinned count, capacity percentage, selected tab id, and a status line (`Ready`, `Sample loaded`, `Invalid JSON`, `Input exceeds 1 MiB`, the domain error string, or `Plan complete: N active / M suspended`).

## Commands

```sh
cd desktop
blood pkg lock
blood check
blood test
blood bench
blood build browser_desktop.main -o desktop-app
```

`desktop/desktop_tests.blood` covers initial state, edit, analyze-via-click on the sample, malformed input, domain errors (invalid tab, capacity exceeded, missing selection), partial capacity percentage, clear and load-sample.
