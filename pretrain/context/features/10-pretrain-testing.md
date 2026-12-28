# Feature 10 — Testing

- Feature ID: FEAT-10
- Status: todo
- Depends on: FEAT-01 … FEAT-09
- App: `pretrain`

> Build it with "build FEAT-10"; `/review 10` records what works.

## Goal

A fast, offline test suite with a micro model and a toy corpus, plus an e2e test of the whole pipeline.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Unit tests use a 2-layer micro model and a toy corpus: no downloads, no GPU, seconds to run.
- [ ] The loop has tests for: loss decreases on a memorisable batch, resume reproduces the next step exactly, the schedule matches its formula, weight decay groups are correct.
- [ ] Data tests cover split leakage (a document never crosses splits, the tokenizer sees the train split only) and the loader refusing shards made with another tokenizer.
- [ ] E2E runs the smoke config through corpus → tokenizer → shards → train → eval → export stub on CPU.
- [ ] CI (`.github/workflows/ci.yml`) runs lint, format check, types, tests and the smoke run on CPU with `uv sync --locked`; it has no GPU step, no dataset download and no secrets.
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
