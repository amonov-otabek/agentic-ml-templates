# Feature 09 — Testing

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-01 … FEAT-08
- App: `finetune`

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

A fast, offline test suite with tiny models, plus an e2e test of the whole pipeline.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Unit tests use tiny randomly initialised models and tiny fixtures: no downloads, no GPU, seconds to run.
- [ ] Data tests cover schema rejects, duplicates, PII handling and split leakage (a group never crosses splits).
- [ ] E2E runs the smoke config through prepare → train → eval → export stub on CPU.
- [ ] CI (`.github/workflows/ci.yml`) runs lint, format check, types, tests and the smoke run on CPU with `uv sync --locked`; it has no GPU step, no model or dataset download, no judge call and no secrets.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
