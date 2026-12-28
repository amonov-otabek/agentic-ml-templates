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

- [ ] `export` refuses a run without a passing eval report, a dirty run and a smoke run (explicit override flag recorded in the card); before any work it checks the external tools (llama.cpp at the recorded ref, Ollama) and free disk, and fails naming what is missing.
- [ ] LLM: merge the adapter into the base loaded in full precision, save safetensors, convert to GGUF with llama.cpp, quantise per config, and write a `Modelfile` with the chat template as an Ollama (Go) template, stop tokens and default parameters.
- [ ] `ollama create` registers the model; the eval smoke set runs against the Ollama model, the quantised scores are added to the report, and the export fails when they fall outside the tolerance of the unquantised tuned model.
- [ ] Embedding / reranker models are saved in sentence-transformers format (and GGUF for embeddings when the architecture is supported).
- [ ] A model card is generated (base + licence, data hash and licence, config, eval table, intended use, limits; no dataset rows); `--push` sends artifacts to the configured private store (Hugging Face Hub private repo or object storage) and refuses a public destination.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- A real export needs real weights, the external tools and tens of GB of disk, and `--push` sends
  weights off the machine: each needs the developer's go-ahead. Tests fake the tool calls; the
  smoke stage is an export stub (card + `Modelfile` text for the tiny model, no GGUF, no Ollama).
- This feature registers the export stub in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
