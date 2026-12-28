# Feature 06 — Evaluation vs Base Model

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-03, FEAT-04, FEAT-05
- App: `finetune`

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Prove the tuned model is better than its base, and not worse where the base was good.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `eval` runs base and tuned models on the same test split and writes one report: task metrics (exact match / F1 / format-valid rate per config), per-example diffs, cost and speed.
- [ ] Both sides are measured under the same conditions (`context/ai-rules.md` → Evals): same code and commit, examples, prompt rendering, decoding settings, seed and precision; the report records them, and a cached base result is reused only when base revision, data hash, eval config hash and code commit match.
- [ ] A regression prompt set (`evals/regression/`) checks general behaviour the base handled well; its pass rate is in the report.
- [ ] Embedding and reranker runs report nDCG@10, MRR@10, recall@10 against their base models, over the fixed candidate corpus.
- [ ] Optional Claude-graded rubric scoring (official `anthropic` SDK, judge prompt versioned) runs only with the developer's go-ahead, never in a gate or CI; its tests use a fake client.
- [ ] The run fails the gate when thresholds in `evals/thresholds.yaml` (the same values as `context/ai-rules.md`) are not met, and when a threshold is missing or `TBD`; accepted reports are saved as baselines in `evals/` as aggregate metrics and hashes only — per-example rows stay in `outputs/` and MLflow.
- [ ] `--suite smoke` runs the same code on a small fixed subset and never compares with thresholds; `--suite full` is the only reader of the test split.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- `eval` on a real run loads real weights and `--suite full` reads the test split: both need the
  developer's go-ahead. Capabilities are ticked from the smoke stage and tests with tiny models.
- An agent never edits `evals/thresholds.yaml`, the regression set or an accepted baseline to make
  a run pass (`context/ai-rules.md` → Evals).
- This feature registers the eval stage in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
