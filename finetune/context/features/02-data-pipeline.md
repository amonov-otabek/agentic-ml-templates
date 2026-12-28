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
- [ ] The data config's `source`, `licence`, `consent`, `contains_personal_data` and `allowed_use` keys are required; an empty or `TBD` value stops the pipeline before a record is read, and the values are copied into the manifest.
- [ ] Exact and near duplicates are removed over the whole dataset before splitting, by the method in `context/data.md` → Quality rules; counts are reported.
- [ ] PII handling follows `context/data.md` (redact or exclude); redactions are counted per pattern in the manifest; a source flagged as personal data without consent is excluded as a whole.
- [ ] Splits are assigned by SHA-256 of the split salt and the group key (`context/data.md` → Splits), so one conversation never crosses splits; ratios and salt come from config; split labels in the input are ignored. Tests prove that no group key appears in two splits and that a second process gives the same assignment.
- [ ] For `retrieval` data the fixed candidate corpus (every distinct passage of all splits) is written with the dataset and listed in the manifest with its hash.
- [ ] The output is an Arrow dataset plus `manifest.json` (counts, source, licence, filters, salt, content hash); the same input and config produce the same hash.
- [ ] The `data/` loader is the only way to read a dataset: it verifies the manifest hash, returns only the split asked for, and gives the `test` split only to the eval path — a training call that asks for `test` fails.
- [ ] Dataset statistics (token length distribution with the tokenizer named in the config, label balance) are logged to MLflow; the smoke stage uses the fixture tokenizer.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- `data prepare` reads local files only. Fetching the base model's tokenizer for the statistics is
  a download: ask first, and pin its revision.
- This feature registers the data-prepare stage (on `configs/smoke/fixtures/`) in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
