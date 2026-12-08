# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `pretrain` template; keep it locked. Training rules are in
`context/ai-rules.md`; the dataset contract is in `context/data.md`.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Python 3.12, CUDA GPU(s) for real runs (CPU for smoke runs and tests) | training |
| Core             | PyTorch (AMP mixed precision, `torch.compile`), `accelerate` (multi-GPU, gradient accumulation) | training loop |
| Model            | `transformers` `LlamaConfig` / `LlamaForCausalLM`, **randomly initialised** from a size preset | decoder-only transformer |
| Tokenizer        | `tokenizers` (byte-level BPE), wrapped as `PreTrainedTokenizerFast` with a chat template | text ↔ tokens |
| Data             | `datasets` (streaming) → cleaned, de-duplicated text → binary token shards (NumPy memmap) | corpus pipeline |
| Config           | YAML in `configs/` → Pydantic models                                | every hyperparameter |
| Tracking         | MLflow                                                              | runs, metrics, artifacts |
| Evals            | own runner (loss, perplexity, fixed-prompt samples, small probe tasks) | quality gate |
| Export           | safetensors, llama.cpp GGUF conversion + quantisation, Ollama `Modelfile` | serving formats |
| Testing          | pytest with a micro model (2 layers) and a toy corpus (CPU, offline) | tests |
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
| CPU smoke run (build gate) | `uv run python -m pretrain.cli smoke` |
| Prepare corpus | `uv run python -m pretrain.cli data prepare --config configs/data/<name>.yaml` |
| Train tokenizer | `uv run python -m pretrain.cli tokenizer train --config configs/tokenizer/<name>.yaml` |
| Tokenise to shards | `uv run python -m pretrain.cli data tokenize --config configs/data/<name>.yaml` |
| Count parameters / VRAM estimate | `uv run python -m pretrain.cli model info --config configs/model/<preset>.yaml` |
| Pretrain (GPU — ask first) | `uv run accelerate launch -m pretrain.cli train --config configs/train/<name>.yaml` |
| Instruction-tune (GPU — ask first) | `uv run accelerate launch -m pretrain.cli sft --config configs/sft/<name>.yaml` |
| Eval a checkpoint | `uv run python -m pretrain.cli eval --run <run-id>` |
| Export to GGUF + Ollama | `uv run python -m pretrain.cli export --run <run-id> --quant Q4_K_M` |
| MLflow UI | `uv run mlflow ui` |
| E2E (micro model through the whole pipeline) | `uv run pytest test/e2e` |

Build, `/review` and `/solve` run exactly these — keep them accurate. Commands marked
"ask first" cost GPU time or money and are never started by an agent on its own.

## Folder structure

```
configs/                       ← data/, tokenizer/, model/ (presets), train/, sft/, smoke/
src/pretrain/
├── cli.py                     ← thin command entry points
├── configs.py                 ← Pydantic config models + loader
├── data/                      ← sources.py, clean.py, dedupe.py, split.py, shards.py, manifest.py, loader.py
├── tokenizer/                 ← train.py (BPE), special.py (special tokens + chat template), load.py
├── model/                     ← presets.py, build.py (LlamaConfig → model), info.py (params, VRAM estimate)
├── train/                     ← loop.py, optim.py (AdamW groups), schedule.py (warmup + cosine), checkpoint.py, sft.py
├── evals/                     ← perplexity.py, samples.py, probes.py, report.py
├── export/                    ← hf.py, gguf.py, modelfile.py, card.py
└── tracking/                  ← mlflow.py, seed.py
evals/                         ← fixed prompts, probe tasks, accepted baselines (small files only)
notebooks/                     ← exploration only; never imported
data/  outputs/  mlruns/       ← gitignored
test/                          ← mirrors src/pretrain/ (see Test structure)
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
├── data/  tokenizer/  model/  train/  evals/  export/  tracking/   ← mirror src/pretrain/
└── e2e/                       ← pipeline_e2e_spec.py (smoke config end to end)
```

Source → spec mapping:

```
src/pretrain/cli.py                  → test/main_spec.py (CLI entry + config load)
src/pretrain/tokenizer/train.py      → test/tokenizer/train_spec.py
src/pretrain/model/build.py          → test/model/build_spec.py
src/pretrain/train/loop.py           → test/train/loop_spec.py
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
2. The training loop reads tokens only through `data/loader.py`, which checks the manifest and tokenizer hashes — a model is never trained on shards made with a different tokenizer.
3. The model is built only by `model/build.py` from a preset; no ad-hoc layer changes in the training loop.
4. All hyperparameters come from the validated config object.
5. MLflow is touched only through `tracking/`; training cannot run outside a tracked run context.
6. Evals never read training shards; the held-out split is never used for training or checkpoint selection beyond the validation split.

## Cross-cutting invariants

- **Config validated before anything heavy starts**; unknown keys are errors.
- **Every run is tracked** (config, commit, data hash, seed, metrics, artifacts) — an untracked run does not count.
- **Resume**: any long step can stop and continue from its last checkpoint.
- **CPU smoke path**: every pipeline stage has a tiny config that finishes on CPU in ≤ 2 minutes; it is the build gate.
- **Nothing large in git**: data, checkpoints and weights are gitignored; git holds code, configs, manifests, model cards.

## Decisions log

- **Small models, honestly scoped** — presets from ~10M to ~125M parameters; this will not match ready models, and the docs say so. Larger sizes are a developer decision with a compute budget.
- **`LlamaForCausalLM` from `transformers`, randomly initialised** — a custom architecture cannot be converted to GGUF; using a llama.cpp-supported one keeps the Ollama path open.
- **Own training loop on `accelerate`** — the loop is the point of this template; no high-level trainer.
- **Byte-level BPE tokenizer trained on the corpus** — vocabulary size is a config value.
- **Two stages** — pretraining on text, then an optional instruction-tuning stage so the model can chat.
- **Token shards on disk (memmap)** — simple, fast, restartable; no data server.
