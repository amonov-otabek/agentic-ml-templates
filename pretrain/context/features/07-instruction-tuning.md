# Feature 07 — Instruction Tuning Stage

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-06
- App: `pretrain`

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Teach the pretrained model to follow chat turns, so it can be used through a chat API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `sft` continues training from a pretrained checkpoint on `sft` chat data rendered with the tokenizer's chat template; loss on assistant turns only.
- [ ] It uses a lower learning rate and its own config; the pretraining checkpoint is never overwritten.
- [ ] The format-valid rate (turn structure, stop token produced) and sample chats are reported.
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
