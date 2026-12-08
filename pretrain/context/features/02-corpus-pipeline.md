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

- [ ] `data prepare` loads the sources listed in the config (local files or `datasets`, streaming for large ones); a source without a licence entry in `context/data.md` stops the run.
- [ ] Cleaning is explicit and configurable (Unicode normalisation, control characters, minimum length, language filter); every filter reports how much it removed.
- [ ] Exact and near duplicates are removed; documents are split train / validation / test by document id hash.
- [ ] The output is cleaned JSONL shards plus `manifest.json` (counts, bytes, per-source totals, content hash); the same input and config give the same hash.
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
