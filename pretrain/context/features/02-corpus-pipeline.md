# Feature 02 — Corpus Pipeline

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `pretrain`

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Build the training text: sources with licences, cleaning, de-duplication, splits and a manifest.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `data prepare` loads the sources listed in the config (local files or `datasets` at a pinned revision, streaming for large ones); each source's `licence`, `attribution`, `contains_personal_data` and `allowed_use` keys are required — an empty or `TBD` value stops the run before anything is downloaded.
- [ ] Every source has `max_documents` and `max_bytes` limits and the run checks free disk before writing; a streaming source stops at its limit.
- [ ] Cleaning is explicit and configurable (Unicode normalisation, control characters, minimum length, language filter on the record's `lang` field); every filter reports how much it removed; personal-data handling follows `context/data.md` → Quality rules.
- [ ] Exact and near duplicates are removed over the whole corpus before splitting (method per `context/data.md`); documents are split train / validation / test by SHA-256 of the split salt and the document's group key. Tests prove that no document id appears in two splits and that a second process gives the same assignment.
- [ ] The output is cleaned JSONL shards plus `manifest.json` (counts, bytes, per-source totals and licences, salt, content hash); the same input and config give the same hash.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- `data prepare` on a real corpus downloads data and fills disk: ask first, stating the expected
  download and disk size. Capabilities are ticked on the toy corpus.
- This feature registers the corpus stage in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
