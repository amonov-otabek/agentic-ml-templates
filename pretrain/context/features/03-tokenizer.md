# Feature 03 — Tokenizer

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `pretrain`

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Train the tokenizer the model will live with: BPE with special tokens and a chat template, proven to survive the GGUF export.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `tokenizer train` trains the BPE tokenizer chosen in `context/architecture.md` → Tokenizer and GGUF on the training split only, with vocabulary size and special tokens (`<|bos|>`, `<|eos|>`, `<|pad|>`, chat role markers) from config.
- [ ] The tokenizer is saved as a `transformers` fast tokenizer with a chat template (plus the training library's own model file when it has one); its hash is recorded.
- [ ] Round-trip is lossless on a multilingual test set that includes leading, trailing and repeated spaces and newlines (decode(encode(x)) == x); the saved `transformers` tokenizer gives the same ids as the training library on that set; compression (bytes per token) is reported per language.
- [ ] `tokenizer parity` converts the micro model with this tokenizer to GGUF and compares `llama-tokenize` ids with the `transformers` ids on the same set, special tokens included; the result is stored with the tokenizer hash. It needs the external llama.cpp tools and is not part of the gates — ticked from a run on the developer's machine.
- [ ] `data tokenize` writes binary token shards (memmap) per split with an index, the dtype chosen from the vocabulary size, and adds shard hashes, dtype and the tokenizer hash to the manifest; shards are written to a temp name and renamed when complete.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- The tokenizer library is a /setup decision (`context/architecture.md` → Tokenizer and GGUF). Do
  not start this feature while it says TBD.
- `tokenizer parity` must pass before any pretraining run is approved: the tokenizer cannot be
  changed after the model is trained.
- `tokenizer train` and `data tokenize` on the real corpus need the go-ahead; capabilities are
  ticked on the toy corpus. This feature registers the tokenizer and shard stages in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
