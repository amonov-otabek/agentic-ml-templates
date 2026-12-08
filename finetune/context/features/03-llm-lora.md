# Feature 03 — LLM Fine-Tuning (LoRA / QLoRA)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `finetune`

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Train an adapter on an open LLM for your task, tone and format, from one config file, resumable and tracked.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `llm train` loads the pinned base model (repo + revision), optionally in 4-bit (QLoRA), attaches LoRA adapters per config (rank, alpha, dropout, target modules) and trains with `SFTTrainer`.
- [ ] Examples are rendered with the **base model's own chat template** (`tokenizer.apply_chat_template`); loss is computed on assistant turns only.
- [ ] Before loading weights, the run prints a VRAM estimate and stops if it exceeds the configured GPU.
- [ ] Checkpoints are saved on an interval; `--resume` continues from the last one; validation loss is logged; early stopping uses the validation split only.
- [ ] The run logs config, data hash, metrics and the adapter (safetensors) to MLflow.
- [ ] `llm infer` generates from base, or base + adapter, for a prompt file — used by evals.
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
