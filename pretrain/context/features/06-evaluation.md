# Feature 06 — Evaluation

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-05
- App: `pretrain`

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Know what the model learned: held-out loss and perplexity, fixed-prompt samples, and small probes.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `eval` reports validation and test loss and perplexity for a checkpoint.
- [ ] A fixed prompt set generates samples with fixed seeds and decoding settings; samples are saved to the report and MLflow, with checks for empty or looping output.
- [ ] Small probe tasks (e.g. next-word cloze on held-out text) give a number comparable across runs.
- [ ] The report compares the run with the previous accepted run of the same preset; thresholds from `context/ai-rules.md` decide pass or fail.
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
