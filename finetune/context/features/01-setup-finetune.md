# Feature 01 — Project Setup

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `finetune`

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the project: environment with PyTorch for the target CUDA, config system, MLflow tracking, the CLI, a CPU smoke run, and the test harness.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `uv sync` installs from the lockfile; PyTorch comes from the index for the recorded CUDA version; `.env.example` lists `HF_TOKEN`, `MLFLOW_TRACKING_URI`, storage settings; `.gitignore` excludes data, outputs, `mlruns/` and weight files.
- [ ] `configs.py` loads YAML into Pydantic models; an unknown key or a wrong type fails with the key's name.
- [ ] `tracking/` opens an MLflow run that records config, git commit, data manifest hash, library versions, seed and hardware; training code cannot run outside it.
- [ ] `python -m finetune.cli smoke` runs data prepare → 2 training steps on a tiny random model → eval → export stub on CPU in ≤ 2 minutes.
- [ ] `test/` harness exists per Test structure and passes offline on CPU.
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
