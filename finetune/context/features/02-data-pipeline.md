# Feature 02 — Data Pipeline

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `finetune`

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Turn raw JSONL into a trustworthy dataset: validated, de-duplicated, redacted, split without leakage, with a manifest.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `data prepare` reads `sft`, `retrieval` and `preference` JSONL (and the RAG export archive with its `manifest.json`), validates every record against the schemas in `context/data.md`, and reports rejects with reasons.
- [ ] Exact and near duplicates are removed before splitting; counts are reported.
- [ ] PII handling follows `context/data.md` (redact or exclude); a source with no recorded licence/consent stops the pipeline.
- [ ] Splits are assigned by a hash of the group key, so one conversation never crosses splits; ratios come from config.
- [ ] The output is an Arrow dataset plus `manifest.json` (counts, source, filters, content hash); the same input and config produce the same hash.
- [ ] Dataset statistics (token length distribution with the base model's tokenizer, label balance) are logged to MLflow.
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
