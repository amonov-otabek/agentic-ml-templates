# Feature 04 — Embedding Fine-Tuning

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-02
- App: `finetune`

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Make search understand your vocabulary: fine-tune the embedding model on query / positive / hard-negative data.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `embeddings train` fine-tunes the pinned base embedding model with `SentenceTransformerTrainer` on `retrieval` data (MultipleNegativesRankingLoss by default; loss is config).
- [ ] Hard negatives from the dataset are used; optional mining of extra hard negatives with the base model is a config switch.
- [ ] An IR evaluator reports nDCG@10, MRR@10 and recall@10 on the validation split during training.
- [ ] The output keeps the base model's dimension and normalisation unless the config says otherwise; the model card states both.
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
