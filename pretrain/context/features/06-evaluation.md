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

- [ ] `eval` reports validation loss, perplexity and bits per byte for a checkpoint; `--split test` does the same on the test split for the final, chosen checkpoint only.
- [ ] A fixed prompt set generates samples with fixed seeds and decoding settings; samples are saved to the report and MLflow (never to git), with checks for empty or looping output.
- [ ] Small probe tasks (e.g. next-word cloze on held-out text) give a number comparable across runs.
- [ ] The report compares the run with the previous accepted run of the same preset only when tokenizer hash, eval data hash, context length and eval code commit match (otherwise on bits per byte only, and it says so); thresholds from `evals/thresholds.yaml` (the same values as `context/ai-rules.md`) decide pass or fail, and a missing or `TBD` threshold fails.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- `eval` on a real run needs the GPU and `--split test` reads the test split: both need the
  developer's go-ahead. Capabilities are ticked on the micro model.
- An agent never edits `evals/thresholds.yaml`, the fixed prompts, the probes or an accepted
  baseline to make a run pass (`context/ai-rules.md` → Evals).
- This feature registers the eval stage in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
