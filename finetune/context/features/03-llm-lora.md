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

- [ ] `llm train` loads the pinned base model (repo + revision) through the one model loader, optionally in 4-bit (QLoRA), attaches LoRA adapters per config (rank, alpha, dropout, target modules) and trains with `SFTTrainer` — proven on the tiny random model in the smoke stage; the 4-bit option is covered by a test of the config → quantisation-settings mapping only (it needs a CUDA GPU).
- [ ] Examples are rendered with the **base model's own chat template** (`tokenizer.apply_chat_template`); loss is computed on assistant turns only — a test on the tiny tokenizer checks that every label outside an assistant turn is masked, and a template that cannot mark assistant tokens stops the run with a clear error instead of training on all tokens.
- [ ] Before loading weights, the run prints a VRAM estimate and stops if it exceeds the configured GPU.
- [ ] Checkpoints are saved on an interval and rotated (`save_total_limit`); `--resume` continues from the last one; validation loss is logged; early stopping uses the validation split only; `max_steps` and `max_run_minutes` end the run with a final checkpoint.
- [ ] The run logs config, data hash, metrics and the adapter (safetensors) to MLflow.
- [ ] `llm infer` generates from base, or base + adapter, for a prompt file with the decoding settings of the eval config — used by evals.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- A real `llm train` or `llm infer` downloads the base model and needs a GPU: ask first
  (`context/architecture.md` → Smoke path and go-ahead). Every capability here is ticked from the
  smoke stage and the tests; the first real run is the developer's.
- This feature registers the LLM training stage in the smoke run.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
