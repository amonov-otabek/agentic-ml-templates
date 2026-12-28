# Progress Tracker

Single source of truth for build state. Every stage that changes state updates this file
before finishing. Sessions resume from this file, not from chat history.

---

## Next

> The single next action. Every stage updates this line as its last step.

- Run `/setup`, then `build FEAT-01`.

---

## Features

Statuses: `todo` · `in-progress` · `done` (derived from the capability checkboxes and open bugs).

| Feature | Title | Status | Capabilities ([x]/total) | Open bugs | Updated |
| ------- | ----- | ------ | ------------------------ | --------- | ------- |
| FEAT-01 | Project Setup | todo | 0/8 | 0 | 2026-12-28 |
| FEAT-02 | Corpus Pipeline | todo | 0/6 | 0 | 2026-12-28 |
| FEAT-03 | Tokenizer | todo | 0/6 | 0 | 2026-12-28 |
| FEAT-04 | Model Definition | todo | 0/5 | 0 | 2026-12-28 |
| FEAT-05 | Pretraining Loop | todo | 0/6 | 0 | 2026-12-28 |
| FEAT-06 | Evaluation | todo | 0/5 | 0 | 2026-12-28 |
| FEAT-07 | Instruction Tuning Stage | todo | 0/5 | 0 | 2026-12-28 |
| FEAT-08 | Export to Ollama | todo | 0/6 | 0 | 2026-12-28 |
| FEAT-09 | Tracking & Reproducibility | todo | 0/4 | 0 | 2026-12-28 |
| FEAT-10 | Testing | todo | 0/7 | 0 | 2026-12-28 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-28: template review fixes — capability lists changed in FEAT-01 (6 → 8), FEAT-02 (5 → 6), FEAT-03 (5 → 6), FEAT-07 (4 → 5), FEAT-08 (5 → 6), FEAT-10 (6 → 7); FEAT-06 reworded (still 5); FEAT-09 now depends on FEAT-08; tokenizer library reopened as a /setup decision (the planned byte-level BPE cannot pass the stock llama.cpp converter); smoke path, go-ahead guard, split and eval rules tightened. Nothing built; every capability stays `[ ]`.
- 2026-12-08: template created; every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
