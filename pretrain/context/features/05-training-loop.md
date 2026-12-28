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

- [ ] `train` runs next-token prediction over the `train` shards with AdamW (weight decay on matrices only), warmup + cosine learning-rate schedule, gradient clipping and gradient accumulation — all from config.
- [ ] Mixed precision and `torch.compile` are config switches (both off in the smoke config); multi-GPU runs through `accelerate launch` with the same code; each process draws different batches (seed + rank).
- [ ] Checkpoints (model, optimiser, scheduler, step, RNG state) are saved on an interval from the unwrapped, uncompiled model and rotated (`save_total_limit`); `--resume` continues exactly on CPU and within tolerance on GPU; an interrupted run loses at most one interval.
- [ ] Training loss, validation loss, learning rate, tokens/second and gradient norm are logged per interval; NaN or divergence stops the run with a clear message.
- [ ] Before starting, the run prints total steps, tokens, expected duration, the VRAM estimate and the disk needed for checkpoints, and stops if any exceeds the configured budget; `max_steps` and `max_run_minutes` end the run with a final checkpoint.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- A real `train` needs a GPU, the go-ahead (`context/architecture.md` → Smoke path and go-ahead)
  and a passed tokenizer parity check. Every capability here is ticked on the micro model on CPU.
- Checkpoint files are our own `torch.save` output, loaded with `weights_only=True`; RNG state is
  stored as tensors and plain lists so that works.
- This feature registers the training stage (20 steps on the micro model) in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
