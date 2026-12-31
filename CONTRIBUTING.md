# Contributing

Requires Blood `0.0.28`, Clang 16+ and Git.

## Before sending a change

```sh
blood pkg lock
blood check
blood lint                 # must report 0 findings
blood test
blood test --engine native
blood build blood_browser.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
cd desktop && blood pkg lock && blood check && blood test
```

## Conventions

- Keep the domain pure and capability-free in `workflow.blood`; side effects belong in `main.blood` or `evals/eval.blood`.
- `desktop/workflow.blood` is an exact mirror of the domain (minus benchmarks). Update both together.
- Preserve the existing error strings: `workspace limit`, `invalid tab`, `selected tab not found`, `required tabs exceed limit`.
- Response field order and names are part of the contract; add fields at the end and update `tests/cases.json` and `evals/cases.json`.
- Use `//` comments only, one statement per line, and no trailing semicolons.
- Every new domain rule needs a test in `workflow_tests.blood` and an end-to-end fixture when it changes triage behaviour.
- Do not add network access, file writes or FFI to the root package; capabilities stay `[.Stdio, .Fs, .Env]` (the `.Fs`/`.Env` grants are used only by `evals/eval.blood`).
