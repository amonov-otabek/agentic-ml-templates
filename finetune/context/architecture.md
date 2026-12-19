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
| LLM fine-tuning  | `transformers` + `peft` (LoRA / QLoRA) + `trl` (`SFTTrainer`), `bitsandbytes` (4-bit) | adapters on open LLMs |
| Embeddings / reranker | `sentence-transformers` (`SentenceTransformerTrainer`, `CrossEncoder` training) | retrieval models |
| Data             | `datasets` (Arrow), Pydantic schemas, JSONL in / manifests out      | data pipeline |
| Config           | YAML in `configs/` → Pydantic models                                | every hyperparameter |
| Tracking         | MLflow (tracking server or local `mlruns/`)                         | runs, metrics, artifacts |
| Evals            | own runner in `src/finetune/evals/` (task metrics, IR metrics via `sentence-transformers` evaluators), optional Claude-graded rubric | quality gate |
| Export           | llama.cpp (`convert_hf_to_gguf.py`, `llama-quantize`), Ollama `Modelfile` + `ollama create`, `huggingface_hub` (private repos) | serving formats |
| Testing          | pytest with tiny random models and tiny fixtures (CPU, offline)     | tests |
| Quality          | ruff (lint + format) + mypy (strict)                                | lint / types |

Dependency manager: **uv** (`uv.lock`); PyTorch is installed from the index matching the
target CUDA version (recorded in `pyproject.toml`). Do not mix with `requirements*.txt`.

## Commands

| Action | Command |
| --- | --- |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck | `uv run mypy src` |
| Tests | `uv run pytest --ignore=test/e2e` |
| CPU smoke run (build gate) | `uv run python -m finetune.cli smoke` |
| Validate + split a dataset | `uv run python -m finetune.cli data prepare --config configs/data/<name>.yaml` |
| Train LLM adapter (GPU — ask first) | `uv run python -m finetune.cli llm train --config configs/llm/<name>.yaml` |
| Train embeddings (GPU — ask first) | `uv run python -m finetune.cli embeddings train --config configs/embeddings/<name>.yaml` |
| Train reranker (GPU — ask first) | `uv run python -m finetune.cli reranker train --config configs/reranker/<name>.yaml` |
| Eval vs base (smoke) | `uv run python -m finetune.cli eval --run <run-id> --suite smoke` |
| Eval vs base (full — ask first) | `uv run python -m finetune.cli eval --run <run-id> --suite full` |
| Export to GGUF + Ollama | `uv run python -m finetune.cli export --run <run-id> --quant Q4_K_M` |
| MLflow UI | `uv run mlflow ui` |
| E2E (tiny model through the whole pipeline) | `uv run pytest test/e2e` |

Build, `/review` and `/solve` run exactly these — keep them accurate. Commands marked
"ask first" cost GPU time or money and are never started by an agent on its own.

## Folder structure

```
configs/                       ← data/, llm/, embeddings/, reranker/, smoke/ — one YAML per run
src/finetune/
├── cli.py                     ← thin command entry points
├── configs.py                 ← Pydantic config models + loader
├── data/                      ← schemas.py, validate.py, dedupe.py, pii.py, split.py, manifest.py
├── llm/                       ← prompts.py (chat template), train.py (LoRA/QLoRA), infer.py
├── embeddings/                ← train.py (losses, hard negatives), infer.py
├── reranker/                  ← train.py, infer.py
├── evals/                     ← runner.py, metrics.py, judge.py (optional), report.py
├── export/                    ← merge.py, gguf.py, modelfile.py, hub.py, card.py
└── tracking/                  ← mlflow.py (run context, lineage), seed.py
evals/                         ← regression prompts, rubrics, accepted baselines (small files only)
notebooks/                     ← exploration only; never imported
data/  outputs/  mlruns/       ← gitignored
test/                          ← mirrors src/finetune/ (see Test structure)
Dockerfile                     ← CUDA runtime image for training jobs
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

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
5. Evals never read the training split; training never reads the test split.
6. Export reads only a finished, evaluated run; it refuses a run without an eval report that meets the thresholds (override only by an explicit developer flag, recorded in the model card).

## Cross-cutting invariants

- **Config validated before anything heavy starts**; unknown keys are errors.
- **Every run is tracked** (config, commit, data hash, seed, metrics, artifacts) — an untracked run does not count.
- **Resume**: any long step can stop and continue from its last checkpoint.
- **CPU smoke path**: every pipeline stage has a tiny config that finishes on CPU in ≤ 2 minutes; it is the build gate.
- **Nothing large in git**: data, checkpoints and weights are gitignored; git holds code, configs, manifests, model cards.

## Decisions log

- **LoRA / QLoRA, not full fine-tuning** — fits one 24 GB GPU for ~8B models; full fine-tuning is a developer decision.
- **`trl` + `peft` + `transformers` directly** — no extra training framework on top.
- **Compare with the base model, always** — a fine-tune that does not beat its base on the test split is not exported.
- **Embedding and reranker fine-tuning are first-class** — for RAG they often help more than tuning the LLM.
- **GGUF → Ollama as the serving path** — matches `python-local-llm-api` and the RAG templates' Ollama provider.
- **MLflow for tracking** — self-hostable; Weights & Biases is a developer decision.
