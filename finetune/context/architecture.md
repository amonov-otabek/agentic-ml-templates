# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `finetune` template; keep it locked. Training rules are in
`context/ai-rules.md`; the dataset contract is in `context/data.md`.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Python 3.12, CUDA GPU for real runs (CPU for smoke runs and tests) | training |
| Core             | PyTorch, `accelerate`                                              | tensors, device handling |
| LLM fine-tuning  | `transformers` + `peft` (LoRA / QLoRA) + `trl` (`SFTTrainer` / `SFTConfig`), `bitsandbytes` (4-bit; needs a CUDA GPU at run time, so the smoke path never uses it) | adapters on open LLMs |
| Weights          | `safetensors` (the only format loaded or written for weights)       | adapters, merged models |
| Embeddings / reranker | `sentence-transformers` (`SentenceTransformerTrainer`, `CrossEncoderTrainer`) | retrieval models |
| Data             | `datasets` (Arrow), Pydantic schemas, JSONL in / manifests out      | data pipeline |
| Config           | YAML in `configs/` (PyYAML, `yaml.safe_load` only; `types-PyYAML` for mypy) → Pydantic models | every hyperparameter |
| Tracking         | MLflow — tracking URI always set explicitly from `MLFLOW_TRACKING_URI` (a server, or the local default `sqlite:///mlflow.db` with artifacts in `mlruns/`) | runs, metrics, artifacts |
| Evals            | own runner in `src/finetune/evals/` (task metrics, IR metrics via `sentence-transformers` evaluators), optional Claude-graded rubric (`anthropic` SDK, in the optional dependency group `judge`; never part of a gate or CI) | quality gate |
| Export           | llama.cpp (`convert_hf_to_gguf.py`, `llama-quantize`), Ollama `Modelfile` + `ollama create`, `huggingface_hub` (private repos) — llama.cpp and Ollama are **external tools**, see below | serving formats |
| Testing          | pytest with tiny random models and tiny fixtures (CPU, offline)     | tests |
| Quality          | ruff (lint + format) + mypy (strict)                                | lint / types |

Dependency manager: **uv** (`uv.lock`); PyTorch is installed from the index matching the
target CUDA version (recorded in `pyproject.toml`: an `explicit = true` `[[tool.uv.index]]` plus
`[tool.uv.sources]` for `torch`, with a platform marker so machines without CUDA resolve the
default wheel). Do not mix with `requirements*.txt`. Every version is pinned by `uv.lock`; the
lockfile is committed and CI installs with `uv sync --locked`.

- **The project is an installed package.** `pyproject.toml` declares a `[build-system]`
  (default `hatchling`; changeable at /setup) so `uv sync` installs `src/finetune` into the
  environment. Without it uv treats the project as a virtual one and
  `python -m finetune.cli` fails with `No module named 'finetune'`.
- **Typing third-party code.** A library without type information gets its own
  `[[tool.mypy.overrides]]` entry (`ignore_missing_imports = true`), named one by one — never a
  global ignore.
- **External tools (not Python dependencies, not needed by any gate).** llama.cpp is a checkout
  pinned to a tag or commit that the export config records (`llama_cpp_dir`, `llama_cpp_ref`);
  its `convert_hf_to_gguf.py` runs with that checkout's own requirements, and `llama-quantize`
  comes from the same ref. Ollama is installed on the machine that exports. `export` checks that
  the tools exist and match the recorded ref before it does any work, and fails with the missing
  tool's name otherwise. Tests, the smoke run and CI never need them (they stop at the export stub).
- **Env.** Settings come from the process environment; load a local file with
  `uv run --env-file .env …` (no dotenv dependency). `.env.example` lists every variable.

## Commands

| Action | Command |
| --- | --- |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck | `uv run mypy src` |
| Tests | `uv run pytest --ignore=test/e2e` |
| CPU smoke run (build gate) | `uv run python -m finetune.cli smoke` |
| Validate + split a dataset (CPU; reads local files only) | `uv run python -m finetune.cli data prepare --config configs/data/<name>.yaml` |
| Train LLM adapter (GPU — ask first) | `uv run python -m finetune.cli llm train --config configs/llm/<name>.yaml` |
| Train embeddings (GPU — ask first) | `uv run python -m finetune.cli embeddings train --config configs/embeddings/<name>.yaml` |
| Train reranker (GPU — ask first) | `uv run python -m finetune.cli reranker train --config configs/reranker/<name>.yaml` |
| Eval vs base, smoke suite (free on a smoke run; a real run loads real weights — ask first) | `uv run python -m finetune.cli eval --run <run-id> --suite smoke` |
| Eval vs base (full — ask first) | `uv run python -m finetune.cli eval --run <run-id> --suite full` |
| Reproduce a run (real run: GPU — ask first) | `uv run python -m finetune.cli reproduce --run <run-id>` |
| Export to GGUF + Ollama (real weights, tens of GB of disk, external tools — ask first) | `uv run python -m finetune.cli export --run <run-id>` (quantisation from the export config, default `Q4_K_M`; `--quant` overrides it and is recorded in the model card) |
| Publish artifacts to the private store (leaves the machine — ask first) | `uv run python -m finetune.cli export --run <run-id> --push` |
| MLflow UI | `uv run mlflow ui --backend-store-uri "$MLFLOW_TRACKING_URI"` |
| E2E (tiny model through the whole pipeline) | `uv run pytest test/e2e` |

Build, `/review` and `/solve` run exactly these — keep them accurate. Commands marked
"ask first" cost GPU time, money or disk, or send data off the machine, and are never started by
an agent on its own.

What an agent may run without asking: lint, format check, typecheck, tests, the CPU smoke run,
the e2e test, and `data prepare` / `eval --suite smoke` on the smoke fixtures or a smoke run.
Everything else — any command given a non-smoke config or a real run id (`train`, `infer`,
`eval`, `reproduce`, `export`), any download of a base model or dataset, any paid judge call —
needs the developer's go-ahead first (see **Smoke path and go-ahead** below).

## Smoke path and go-ahead (HARD)

The smoke path proves the pipeline works; it says nothing about model quality.

1. **What it is.** `configs/smoke/*.yaml` plus the tracked fixtures in `configs/smoke/fixtures/`
   (synthetic records in the `context/data.md` formats, at most 200 records, no personal data).
   The model is built in code from a tiny config with random weights (at most 5M parameters) and
   its tokenizer is built from the fixtures — nothing is downloaded. `src/finetune/smoke.py` owns
   the builders; `test/helpers.py` reuses them.
2. **Its guards live in code, not in the config.** `smoke` forces the CPU device, sets
   `HF_HUB_OFFLINE=1`, turns 4-bit loading off, refuses a model above the parameter limit or more
   than 50 optimiser steps, writes only under a temp directory and a local MLflow store, tags its
   run `smoke=true`, and stops itself with a non-zero exit after 120 seconds. A smoke config can
   therefore never become a real run.
3. **It grows with the features.** `smoke` runs the registered stages in order. FEAT-01 delivers
   the command with the stages that exist then (config → tracked run → a few optimiser steps on
   the tiny model); each later feature registers its own stage with a tiny config (data prepare,
   LLM / embedding / reranker training, eval, export stub) in the same change. "The CPU smoke run
   passes" in a feature means: including that feature's stage.
4. **Real runs carry the go-ahead.** `train`, `reproduce`, `eval --suite full`, `export` and
   anything run on a non-smoke config refuse to start without `--approved-by "<name>"`; the value
   is stored as an MLflow tag. An agent passes it only after the developer said "go" to a stated
   plan (command, config, hardware, expected duration, expected disk) in the current session, and
   records that in the tracker's Session notes. Smoke-tagged runs are refused by `export --push`
   and by `ollama create`.
5. **Budgets are enforced.** Every real training config must set `max_steps`, `max_run_minutes`,
   the checkpoint interval and `save_total_limit`; the run checkpoints and stops when a limit is
   reached. Before training or export the command checks free disk against its estimate and stops
   if it does not fit. One real run at a time per GPU.

## Folder structure

```
pyproject.toml  uv.lock  .python-version   ← project, pinned dependencies, tool config (ruff, mypy, pytest)
.env.example  .gitignore  README.md
.github/workflows/ci.yml       ← lint, format check, typecheck, tests, smoke run (CPU only)
configs/                       ← data/, llm/, embeddings/, reranker/, evals/, export/, smoke/ — one YAML per run
configs/smoke/fixtures/        ← tiny synthetic datasets for the smoke path (tracked)
src/finetune/
├── cli.py                     ← thin command entry points
├── configs.py                 ← Pydantic config models + loader
├── smoke.py                   ← smoke pipeline: stage registry, tiny random model + tokenizer builders, CPU / offline / time guards
├── data/                      ← schemas.py, validate.py, dedupe.py, pii.py, split.py, manifest.py
├── llm/                       ← prompts.py (chat template), train.py (LoRA/QLoRA), infer.py
├── embeddings/                ← train.py (losses, hard negatives), infer.py
├── reranker/                  ← train.py, infer.py
├── evals/                     ← runner.py, metrics.py, judge.py (optional), report.py
├── export/                    ← merge.py, gguf.py, modelfile.py, hub.py, card.py
└── tracking/                  ← mlflow.py (run context, lineage), seed.py
evals/                         ← thresholds.yaml, regression prompts, rubrics, accepted baselines (aggregate metrics and hashes only — never dataset rows or model outputs)
notebooks/                     ← exploration only; never imported
data/  outputs/  mlruns/  mlflow.db   ← gitignored (anchored: `/data/`, `/outputs/`, `/mlruns/`, `/mlflow.db`)
test/                          ← mirrors src/finetune/ (see Test structure)
Dockerfile                     ← CUDA runtime image for training jobs
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

`.gitignore` patterns for the root data folders are **anchored with a leading slash**. An
unanchored `data/` also matches `src/finetune/data/` and `test/data/`, and git then silently
leaves the data module and its specs out of every commit. `.gitignore` also lists `*.safetensors`,
`*.gguf`, `*.pt`, `*.pth`, `*.bin`, `*.ckpt`, `*.onnx`, `.env` and `.venv/`.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── __init__.py                ← every test folder has one (no module-name clashes)
├── main_spec.py               ← CLI entry: config load, command wiring, tracked-run context
├── app_spec.py                ← pipeline wiring: the smoke config runs stage to stage on CPU
├── setup.py                   ← offline + CPU env, temp dirs, fixed seeds, global fixtures (pytest plugin)
├── helpers.py                 ← factories, builders, mocks (no assertions)
├── data/  llm/  embeddings/  reranker/  evals/  export/  tracking/   ← mirror src/finetune/
└── e2e/                       ← pipeline_e2e_spec.py (smoke config end to end)
```

Source → spec mapping:

```
src/finetune/cli.py                  → test/main_spec.py (CLI entry + config load)
src/finetune/configs.py              → test/main_spec.py (config loading is part of the CLI entry)
src/finetune/smoke.py                → test/app_spec.py (pipeline wiring)
src/finetune/data/validate.py        → test/data/validate_spec.py
src/finetune/llm/train.py            → test/llm/train_spec.py
src/finetune/export/gguf.py          → test/export/gguf_spec.py
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main_spec.py` covers the CLI entry only: config loading, command wiring, and that training cannot start outside a tracked run. `app_spec.py` covers pipeline wiring only: the smoke config runs each stage into the next on CPU. `setup.py` makes the suite self-contained: offline mode (`HF_HUB_OFFLINE=1`), CPU device, temp output dirs, a local MLflow store and fixed seeds, set before the package is imported. It is loaded as a pytest plugin (`-p test.setup`), so no `conftest.py` and no developer `.env` file are needed. `helpers.py` holds tiny-model and tiny-dataset builders — no assertions, no fixtures. Besides these four (and `__init__.py`), the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `_spec.py` suffix (`validate.py` → `validate_spec.py`; `test_*.py` is not used).
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/` , named `<area>_e2e_spec.py`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (tiny configs, fixtures).
8. **pytest discovery is configured, not assumed.** `pyproject.toml` `[tool.pytest.ini_options]` must contain `testpaths = ["test"]`, `python_files = ["*_spec.py"]`, `pythonpath = [".", "src"]` and `addopts = "-p test.setup"`. Without `python_files`, pytest silently collects **zero** specs — a green run with 0 tests is a gate failure, not a pass. Inside a spec, test functions still start with `test_` and classes with `Test` (pytest defaults).
9. **Runner config follows the folder.** Unit run: `uv run pytest --ignore=test/e2e`; e2e: `uv run pytest test/e2e`. Coverage measures `src/`. If the config disagrees with this section, fix the config in the same change.
10. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. A change to this rule is applied to every template at once.
11. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder or `*.test.ts` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. `cli.py` only parses arguments and calls functions; no logic in the CLI layer.
2. Training code reads data only through `data/` loaders that check the manifest hash; it never reads raw files directly.
3. All hyperparameters come from the validated config object; training functions take the config, not loose keyword arguments.
4. MLflow is touched only through `tracking/`; a training function cannot run outside a tracked run context.
5. Evals never read the training split; training never reads the test split. Training, early stopping, checkpoint and hyperparameter selection use `train` and `validation` only; `test` is read only by `eval --suite full`.
6. Export reads only a finished, evaluated run; it refuses a run without an eval report that meets the thresholds, a run marked dirty and a smoke run (override only by an explicit developer flag, recorded in the model card; an agent never passes that flag without the developer's go-ahead).
7. Base models and tokenizers are loaded only through one loader that requires a pinned revision and a recorded licence and never sets `trust_remote_code=True` (a model that needs it is a developer decision, recorded in the Decisions log).
8. Only `export/hub.py` talks to a remote store, and only to a destination named in the export config; it creates private repositories and refuses a public one.

## Cross-cutting invariants

- **Config validated before anything heavy starts**; unknown keys are errors.
- **Every run is tracked** (config, commit and dirty flag, data hash, seed, metrics, artifacts) — an untracked run does not count. MLflow's tracking URI is always set explicitly: MLflow 3 defaults to `sqlite:///mlflow.db` in the working directory, not to `mlruns/`.
- **Resume**: any long step can stop and continue from its last checkpoint.
- **CPU smoke path**: every pipeline stage has a tiny config; the whole smoke run finishes on CPU in ≤ 2 minutes; it is the build gate (see **Smoke path and go-ahead**).
- **Resource safety**: real runs have step, time and disk limits (Smoke path and go-ahead, rule 5); checkpoints are rotated (`save_total_limit`); merged weights and GGUF files are written under `outputs/<run-id>/` and are never logged twice into MLflow.
- **Nothing large or private in git**: data, checkpoints, weights, per-example eval outputs and the MLflow store are gitignored; git holds code, configs, the smoke fixtures, manifests, thresholds, aggregate baselines and model cards.

## Decisions log

- **LoRA / QLoRA, not full fine-tuning** — fits one 24 GB GPU for ~8B models; full fine-tuning is a developer decision.
- **`trl` + `peft` + `transformers` directly** — no extra training framework on top.
- **Compare with the base model, always** — a fine-tune that does not beat its base on the test split is not exported.
- **Embedding and reranker fine-tuning are first-class** — for RAG they often help more than tuning the LLM.
- **GGUF → Ollama as the serving path** — matches `python-local-llm-api` and the RAG templates' Ollama provider.
- **MLflow for tracking** — self-hostable; Weights & Biases is a developer decision.
