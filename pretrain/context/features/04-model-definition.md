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

- [ ] `model/presets.py` defines the `micro` (smoke and tests), `tiny`, `small` and `base` presets (layers, heads, hidden size, context length) as `LlamaConfig` values; vocabulary size and the `bos` / `eos` / `pad` token ids come from the tokenizer.
- [ ] `model/build.py` builds a randomly initialised `LlamaForCausalLM` from a preset with a fixed seed; weight tying and initialisation follow config.
- [ ] `model info` prints the parameter count and a VRAM estimate for a batch size and context length; a test checks the printed count equals the built model's real parameter count for every preset at the configured vocabulary size.
- [ ] Forward and loss work on CPU for the `micro` preset; output shapes are tested.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- `tiny` / `small` / `base` are size labels (~10M / ~50M / ~125M). The real count depends on the
  vocabulary size, so the number shown to the developer is always the one `model info` computes.
- This feature switches the smoke run's model to the `micro` preset.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
