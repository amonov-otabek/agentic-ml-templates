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

- [ ] `reranker train` fine-tunes the pinned base cross-encoder with `CrossEncoderTrainer` on pairs built from `retrieval` data (positive vs hard negatives) — proven on a tiny random cross-encoder in the smoke stage.
- [ ] MRR@10 and nDCG@10 are reported on the validation split during training, over the same candidates for every checkpoint.
- [ ] `reranker infer` scores query / passage lists for evals and for use by the RAG app.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- A real `reranker train` or `reranker infer` downloads the base model and needs a GPU: ask
  first. This feature registers the reranker training stage in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
