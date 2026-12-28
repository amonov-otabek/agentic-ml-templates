# Feature 01 — Project Setup

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `pretrain`

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the project: environment with PyTorch for the target CUDA, config system, MLflow tracking, the CLI, a CPU smoke run, and the test harness.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `uv sync --locked` installs from the committed lockfile; `pyproject.toml` declares the build backend, so `uv run python -m pretrain.cli --help` works in a fresh clone; PyTorch comes from the index for the recorded CUDA version (an explicit uv index plus `[tool.uv.sources]`); ruff, mypy (strict) and pytest are configured in `pyproject.toml`.
- [ ] `.env.example` lists `HF_TOKEN`, `MLFLOW_TRACKING_URI` and the storage settings, without real values; `.gitignore` excludes `/data/`, `/outputs/`, `/mlruns/`, `/mlflow.db` (anchored), `.env` and the weight-file patterns, and `git check-ignore` shows `src/pretrain/data/` and `test/data/` are **not** ignored.
- [ ] `configs.py` loads YAML (`yaml.safe_load`) into Pydantic models; an unknown key or a wrong type fails with the key's name.
- [ ] `tracking/` sets the MLflow tracking URI explicitly and opens a run recording config, git commit and dirty flag, data + tokenizer hashes, library versions, seed and hardware; training code cannot run outside it.
- [ ] The tracked-run context refuses a non-smoke run without `--approved-by`, stores the value as an MLflow tag, and enforces `max_steps`, `max_run_minutes` and the free-disk check (`context/architecture.md` → Smoke path and go-ahead, rules 4–5) — proven by tests with a fake training function.
- [ ] `python -m pretrain.cli smoke` runs the stages that exist after this feature — config → tracked run → a few optimiser steps on a tiny module — on CPU in ≤ 2 minutes; its guards are tested: a config above the parameter or step limit is refused, the device is CPU, the hub is offline, and the time limit ends the run with a non-zero exit.
- [ ] The `test/` harness exists per Test structure (`__init__.py`, `setup.py`, `helpers.py`, `main_spec.py`, `app_spec.py`, the pytest settings of rule 8); `uv run pytest --ignore=test/e2e` collects more than zero tests and passes offline on CPU.
- [ ] `ruff check`, `ruff format --check`, `mypy`, the CPU smoke run, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md` and `context/data.md`.

## Notes

- The smoke command starts small and grows: every later feature adds its own stage and tiny config
  to it in the same change (corpus in FEAT-02, tokenizer and shards in FEAT-03, the micro model in
  FEAT-04, the real loop in FEAT-05 — 20 steps on the micro model —, eval in FEAT-06, the
  instruction stage in FEAT-07, the export stub in FEAT-08). Do not build stand-ins for those
  stages here.
- Nothing in this feature downloads a dataset; no GPU is needed.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
