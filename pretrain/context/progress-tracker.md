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
| FEAT-01 | Project Setup | todo | 0/6 | 0 | 2026-12-08 |
| FEAT-02 | Corpus Pipeline | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-03 | Tokenizer | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-04 | Model Definition | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-05 | Pretraining Loop | todo | 0/6 | 0 | 2026-12-08 |
| FEAT-06 | Evaluation | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-07 | Instruction Tuning Stage | todo | 0/4 | 0 | 2026-12-08 |
| FEAT-08 | Export to Ollama | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-09 | Tracking & Reproducibility | todo | 0/4 | 0 | 2026-12-08 |
| FEAT-10 | Testing | todo | 0/6 | 0 | 2026-12-08 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-08: template created; every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
