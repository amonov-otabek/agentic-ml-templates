# Feature 04 — Model Definition

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-03
- App: `pretrain`

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Define the transformer from a size preset, with its size and memory known before training.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `model/presets.py` defines `tiny`, `small` and `base` presets (layers, heads, hidden size, context length) as `LlamaConfig` values; vocabulary size comes from the tokenizer.
- [ ] `model/build.py` builds a randomly initialised `LlamaForCausalLM` from a preset with a fixed seed; weight tying and initialisation follow config.
- [ ] `model info` prints the parameter count and a VRAM estimate for a batch size and context length; the count matches the preset's documented size within 1%.
- [ ] Forward and loss work on CPU for a micro preset; output shapes are tested.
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
