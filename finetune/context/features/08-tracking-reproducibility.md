# Feature 08 — Tracking & Reproducibility

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-07
- App: `finetune`

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Any result can be traced to exactly what produced it, and reproduced.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Every model artifact links to its MLflow run, config, git commit and data manifest hash (lineage shown in the model card).
- [ ] `reproduce --run <id>` re-runs a run from its logged config and data hash and reports the metric difference — proven on a smoke run; on a real run it is a training run and needs the go-ahead.
- [ ] Runs with uncommitted code changes are marked dirty in MLflow and cannot be exported.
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
