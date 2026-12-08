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

- [ ] `export` saves safetensors + config + tokenizer in Hugging Face format and reloads them to verify identical logits on a test batch.
- [ ] It converts to GGUF with llama.cpp and quantises per config; the GGUF model's sample outputs are compared with the PyTorch model's.
- [ ] It writes an Ollama `Modelfile` (chat template, stop tokens, default parameters) and registers the model with `ollama create`.
- [ ] A model card is generated: preset, parameter count, tokenizer, corpus manifest hash and licences, training config, eval results, limits.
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
