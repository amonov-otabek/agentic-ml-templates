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

- [ ] `embeddings train` fine-tunes the pinned base embedding model with `SentenceTransformerTrainer` on `retrieval` data (MultipleNegativesRankingLoss by default; loss is config) — proven on a tiny random encoder in the smoke stage.
- [ ] Hard negatives from the dataset are used; optional mining of extra hard negatives is a config switch that mines for the `train` split only, from the fixed candidate corpus, with the base model.
- [ ] An IR evaluator reports nDCG@10, MRR@10 and recall@10 on the validation split during training, against the fixed candidate corpus of the dataset version.
- [ ] The output keeps the base model's dimension and normalisation unless the config says otherwise; the model card states both.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- A real `embeddings train` downloads the base model and needs a GPU: ask first. This feature
  registers the embedding training stage in the smoke run.
- A tuned embedding model changes every stored vector: the RAG app must re-embed its corpus
  before it serves with the new model. The model card says so.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
