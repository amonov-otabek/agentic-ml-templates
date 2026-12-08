# Feature 07 — Export & Serving

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-06
- App: `finetune`

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Ship the model: merged weights, GGUF, an Ollama model, a model card, and a private registry copy.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `export` refuses a run without a passing eval report (explicit override flag recorded in the card).
- [ ] LLM: merge the adapter into the base, save safetensors, convert to GGUF with llama.cpp, quantise per config, and write a `Modelfile` with the base model's chat template, stop tokens and default parameters.
- [ ] `ollama create` registers the model; the eval smoke set runs against the Ollama model, and the quantised scores are added to the report.
- [ ] Embedding / reranker models are saved in sentence-transformers format (and GGUF for embeddings when the architecture is supported).
- [ ] A model card is generated (base + licence, data hash, config, eval table, intended use, limits); artifacts are pushed to the configured private store (Hugging Face Hub private repo or object storage).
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
