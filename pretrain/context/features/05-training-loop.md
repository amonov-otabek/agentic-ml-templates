# Feature 05 — Pretraining Loop

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-04
- App: `pretrain`

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

The core: a readable, resumable training loop that scales from CPU micro runs to multi-GPU.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `train` runs next-token prediction over the shards with AdamW (weight decay on matrices only), warmup + cosine learning-rate schedule, gradient clipping and gradient accumulation — all from config.
- [ ] Mixed precision and `torch.compile` are config switches; multi-GPU runs through `accelerate launch` with the same code.
- [ ] Checkpoints (model, optimiser, scheduler, step, RNG state) are saved on an interval; `--resume` continues exactly; an interrupted run loses at most one interval.
- [ ] Training loss, validation loss, learning rate, tokens/second and gradient norm are logged per interval; NaN or divergence stops the run with a clear message.
- [ ] Before starting, the run prints total steps, tokens, expected duration and the VRAM estimate, and stops if it exceeds the configured budget.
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
