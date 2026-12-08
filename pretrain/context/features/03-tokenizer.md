# Feature 03 — Tokenizer

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `pretrain`

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Train the tokenizer the model will live with: byte-level BPE with special tokens and a chat template.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `tokenizer train` trains byte-level BPE on the training split only, with vocabulary size and special tokens (`<|bos|>`, `<|eos|>`, `<|pad|>`, chat role markers) from config.
- [ ] The tokenizer is saved as a `PreTrainedTokenizerFast` with a chat template; its hash is recorded.
- [ ] Round-trip is lossless on a multilingual test set (decode(encode(x)) == x); compression (bytes per token) is reported per language.
- [ ] `data tokenize` writes binary token shards (memmap) with an index and adds shard hashes and the tokenizer hash to the manifest.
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
