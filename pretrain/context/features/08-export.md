# Feature 08 — Export to Ollama

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-06
- App: `pretrain`

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Make the model usable outside the project: Hugging Face format, GGUF, and an Ollama model.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `export` refuses a run without a passing eval report, a dirty run, a smoke run and a tokenizer without a passed parity check (explicit override flag recorded in the card); before any work it checks the external tools (llama.cpp at the recorded ref, Ollama) and free disk, and fails naming what is missing.
- [ ] `export` saves safetensors + config + tokenizer in Hugging Face format and reloads them to verify identical logits on a test batch.
- [ ] It converts to GGUF with llama.cpp and quantises per config; token ids from the GGUF match the `transformers` tokenizer's, and for the fixed prompts the unquantised GGUF's greedy output matches the PyTorch model's while the quantised one stays within the tolerance.
- [ ] It writes an Ollama `Modelfile` (the chat format as an Ollama Go template — a plain completion template when the instruction stage was skipped —, stop tokens, default parameters) and registers the model with `ollama create`.
- [ ] A model card is generated: preset, parameter count, tokenizer, corpus manifest hash, licences and attribution, training config, eval results, limits; no corpus text.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- A real export needs the external tools and the developer's go-ahead. Tests fake the tool
  calls; the smoke stage is an export stub (Hugging Face save + reload check, card and `Modelfile`
  text for the micro model — no GGUF, no Ollama).
- This feature registers the export stub in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
