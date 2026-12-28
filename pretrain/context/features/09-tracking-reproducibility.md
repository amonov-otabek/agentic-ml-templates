# Feature 09 — Tracking & Reproducibility

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-08
- App: `pretrain`

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

Any checkpoint can be traced to exactly what produced it, and reproduced.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Every checkpoint links to its MLflow run, config, git commit, corpus manifest hash and tokenizer hash.
- [ ] `reproduce --run <id>` re-runs the first N steps from the logged config and seed and reports the loss difference — proven on a smoke run; on a real run it needs the GPU and the go-ahead.
- [ ] Runs with uncommitted code changes are marked dirty and cannot be exported.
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
