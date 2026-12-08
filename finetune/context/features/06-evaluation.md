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
- [ ] A regression prompt set (`evals/regression/`) checks general behaviour the base handled well; its pass rate is in the report.
- [ ] Embedding and reranker runs report nDCG@10, MRR@10, recall@10 against their base models.
- [ ] Optional Claude-graded rubric scoring (official `anthropic` SDK, judge prompt versioned) runs only with the developer's go-ahead.
- [ ] The run fails the gate when thresholds in `context/ai-rules.md` are not met; accepted reports are saved as baselines.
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
