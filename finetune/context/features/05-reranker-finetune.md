# Feature 05 — Reranker Fine-Tuning

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-02
- App: `finetune`

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Improve the second-stage ranking: fine-tune a cross-encoder on your query / passage pairs.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `reranker train` fine-tunes the pinned base cross-encoder on pairs built from `retrieval` data (positive vs hard negatives).
- [ ] MRR@10 and nDCG@10 are reported on the validation split during training.
- [ ] `reranker infer` scores query / passage lists for evals and for use by the RAG app.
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
