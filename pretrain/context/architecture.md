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
| Tokenizer        | BPE trained on the corpus, loaded as a `transformers` fast tokenizer with a chat template; the library is TBD — decided at /setup (see **Tokenizer and GGUF** below; recommended: `sentencepiece` BPE with byte fallback) | text ↔ tokens |
| Weights          | `safetensors` for model weights; full training checkpoints (optimiser, scheduler, step, RNG state) are our own `torch.save` files, loaded with `weights_only=True` | checkpoints |
| Data             | `datasets` (streaming) → cleaned, de-duplicated text → binary token shards (NumPy memmap) | corpus pipeline |
| Config           | YAML in `configs/` (PyYAML, `yaml.safe_load` only; `types-PyYAML` for mypy) → Pydantic models | every hyperparameter |
| Tracking         | MLflow — tracking URI always set explicitly from `MLFLOW_TRACKING_URI` (a server, or the local default `sqlite:///mlflow.db` with artifacts in `mlruns/`) | runs, metrics, artifacts |
| Evals            | own runner (loss, perplexity, bits per byte, fixed-prompt samples, small probe tasks) | quality gate |
| Export           | safetensors, llama.cpp GGUF conversion (`convert_hf_to_gguf.py`) + quantisation (`llama-quantize`), Ollama `Modelfile` + `ollama create` — llama.cpp and Ollama are **external tools**, see below | serving formats |
| Testing          | pytest with a micro model (2 layers) and a toy corpus (CPU, offline) | tests |
| Quality          | ruff (lint + format) + mypy (strict)                                | lint / types |

Dependency manager: **uv** (`uv.lock`); PyTorch is installed from the index matching the
target CUDA version (recorded in `pyproject.toml`: an `explicit = true` `[[tool.uv.index]]` plus
`[tool.uv.sources]` for `torch`, with a platform marker so machines without CUDA resolve the
default wheel). Do not mix with `requirements*.txt`. Every version is pinned by `uv.lock`; the
lockfile is committed and CI installs with `uv sync --locked`.

- **The project is an installed package.** `pyproject.toml` declares a `[build-system]`
  (default `hatchling`; changeable at /setup) so `uv sync` installs `src/pretrain` into the
  environment. Without it uv treats the project as a virtual one and
  `python -m pretrain.cli` fails with `No module named 'pretrain'`.
- **Typing third-party code.** A library without type information gets its own
  `[[tool.mypy.overrides]]` entry (`ignore_missing_imports = true`), named one by one — never a
  global ignore.
- **External tools (not Python dependencies, not needed by any gate).** llama.cpp is a checkout
  pinned to a tag or commit that the export config records (`llama_cpp_dir`, `llama_cpp_ref`);
  its `convert_hf_to_gguf.py` runs with that checkout's own requirements, and `llama-quantize`
  and `llama-tokenize` come from the same ref. Ollama is installed on the machine that exports.
  `export` and the tokenizer parity check verify that the tools exist and match the recorded ref
  before they do any work, and fail with the missing tool's name otherwise. Tests, the smoke run
  and CI never need them (they stop at the export stub).
- **Env.** Settings come from the process environment; load a local file with
  `uv run --env-file .env …` (no dotenv dependency). `.env.example` lists every variable.

### Tokenizer and GGUF (HARD — settle before any pretraining run)

A model is tied to its tokenizer for life, so the tokenizer must be proven to survive the export
path **before** GPU time is spent on it.

- llama.cpp's converter does not accept an arbitrary tokenizer. For a `LlamaForCausalLM` folder
  it takes a SentencePiece `tokenizer.model` (with its merge scores) directly; a byte-level BPE
  `tokenizer.json` made with the `tokenizers` library is routed to its GPT-2 path, which
  identifies the pre-tokenizer by a hash of the token ids of a fixed test string — a vocabulary
  trained here is never in that list, and the conversion stops with "BPE pre-tokenizer was not
  recognized".
- Tokenizer library: TBD — decided at /setup. Options: (a) `sentencepiece`, model type BPE with
  byte fallback, `tokenizer.model` kept in the tokenizer folder — **recommended**, the only
  option the stock converter reads; (b) `tokenizers` byte-level BPE — only if the developer
  accepts maintaining a patched converter or writing the GGUF vocabulary themselves; (c) no GGUF /
  Ollama export at all (Hugging Face format only), which removes FEAT-08's GGUF capabilities.
- Whatever is chosen, the **tokenizer parity check** decides: on the round-trip test set
  (including leading, trailing and repeated spaces, newlines, non-Latin text and every special
  token) the token ids from the saved `transformers` tokenizer, from the training library itself,
  and from `llama-tokenize` on a GGUF converted from the micro model must be identical. Prefix-
  space and special-token handling differ between these three by default; settings are adjusted
  until they agree, and they are recorded in the tokenizer config.
- The parity check runs on CPU with the micro model and needs the external tools; it is not part
  of the gates. No pretraining run gets a go-ahead before it has passed for the tokenizer hash in
  the run's config.

## Commands

| Action | Command |
| --- | --- |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck | `uv run mypy src` |
| Tests | `uv run pytest --ignore=test/e2e` |
| CPU smoke run (build gate) | `uv run python -m pretrain.cli smoke` |
| Prepare corpus (real corpus: downloads and disk — ask first) | `uv run python -m pretrain.cli data prepare --config configs/data/<name>.yaml` |
| Train tokenizer (real corpus — ask first) | `uv run python -m pretrain.cli tokenizer train --config configs/tokenizer/<name>.yaml` |
| Tokenizer parity through GGUF (CPU, micro model; needs llama.cpp) | `uv run python -m pretrain.cli tokenizer parity --config configs/tokenizer/<name>.yaml` |
| Tokenise to shards (real corpus: disk — ask first) | `uv run python -m pretrain.cli data tokenize --config configs/data/<name>.yaml` |
| Count parameters / VRAM estimate | `uv run python -m pretrain.cli model info --config configs/model/<preset>.yaml` |
| Pretrain (GPU — ask first) | `uv run accelerate launch -m pretrain.cli train --config configs/train/<name>.yaml` |
| Instruction-tune (GPU — ask first) | `uv run accelerate launch -m pretrain.cli sft --config configs/sft/<name>.yaml` |
| Eval a checkpoint on validation (free on a smoke run; a real run needs the GPU — ask first) | `uv run python -m pretrain.cli eval --run <run-id>` |
| Final eval on the test split (ask first) | `uv run python -m pretrain.cli eval --run <run-id> --split test` |
| Reproduce the first steps of a run (real run: GPU — ask first) | `uv run python -m pretrain.cli reproduce --run <run-id>` |
| Export to GGUF + Ollama (external tools — ask first) | `uv run python -m pretrain.cli export --run <run-id>` (quantisation from the export config, default `Q4_K_M`; `--quant` overrides it and is recorded in the model card) |
| MLflow UI | `uv run mlflow ui --backend-store-uri "$MLFLOW_TRACKING_URI"` |
| E2E (micro model through the whole pipeline) | `uv run pytest test/e2e` |

Build, `/review` and `/solve` run exactly these — keep them accurate. Commands marked
"ask first" cost GPU time, money or disk and are never started by an agent on its own.

What an agent may run without asking: lint, format check, typecheck, tests, the CPU smoke run,
the e2e test, `model info`, and any command on the smoke config and the toy corpus. Everything
else — any command given a non-smoke config or a real run id, and any download of a dataset —
needs the developer's go-ahead first (see **Smoke path and go-ahead** below).

## Smoke path and go-ahead (HARD)

The smoke path proves the pipeline works; it says nothing about model quality.

1. **What it is.** `configs/smoke/*.yaml` plus the tracked toy corpus in
   `configs/smoke/fixtures/` (synthetic or public-domain text written into the repository, at
   most 1 MB, no personal data). The model is the `micro` preset (2 layers, at most 5M
   parameters) with random weights and a tokenizer trained on the toy corpus — nothing is
   downloaded. `src/pretrain/smoke.py` owns the pipeline; `test/helpers.py` reuses its builders.
2. **Its guards live in code, not in the config.** `smoke` forces the CPU device, sets
   `HF_HUB_OFFLINE=1`, turns mixed precision and `torch.compile` off, refuses a model above the
   parameter limit or more than 50 optimiser steps, writes only under a temp directory and a
   local MLflow store, tags its run `smoke=true`, and stops itself with a non-zero exit after 120
   seconds. A smoke config can therefore never become a real run.
3. **It grows with the features.** `smoke` runs the registered stages in order. FEAT-01 delivers
   the command with the stages that exist then (config → tracked run → a few optimiser steps on a
   tiny module); each later feature registers its own stage with a tiny config (corpus,
   tokenizer, shards, the real loop on the micro model, eval, instruction stage, export stub) in
   the same change. "The CPU smoke run passes" in a feature means: including that feature's stage.
4. **Real runs carry the go-ahead.** `train`, `sft`, `reproduce`, `eval` on a real run, `export`
   and the data commands on a non-smoke config refuse to start without `--approved-by "<name>"`;
   the value is stored as an MLflow tag (for data commands, in the manifest). An agent passes it
   only after the developer said "go" to a stated plan (command, config, hardware, expected
   duration, expected download and disk size) in the current session, and records that in the
   tracker's Session notes. Smoke-tagged runs are refused by `ollama create`.
5. **Budgets are enforced.** Every real training config must set `max_steps`, `max_run_minutes`,
   the checkpoint interval and `save_total_limit`; the run checkpoints and stops when a limit is
   reached. Every real data config must set `max_documents` and `max_bytes` per source; a
   streaming source stops at the limit. Before corpus preparation, tokenisation, training or
   export the command checks free disk against its estimate and stops if it does not fit. One
   real training run at a time per machine.

## Folder structure

```
pyproject.toml  uv.lock  .python-version   ← project, pinned dependencies, tool config (ruff, mypy, pytest)
.env.example  .gitignore  README.md
.github/workflows/ci.yml       ← lint, format check, typecheck, tests, smoke run (CPU only)
configs/                       ← data/, tokenizer/, model/ (presets), train/, sft/, evals/, export/, smoke/
configs/smoke/fixtures/        ← toy corpus and tiny chat set for the smoke path (tracked)
src/pretrain/
├── cli.py                     ← thin command entry points
├── configs.py                 ← Pydantic config models + loader
├── smoke.py                   ← smoke pipeline: stage registry, CPU / offline / size / time guards
├── data/                      ← sources.py, clean.py, dedupe.py, split.py, shards.py, manifest.py, loader.py
├── tokenizer/                 ← train.py (BPE), special.py (special tokens + chat template), load.py, parity.py (ids vs llama.cpp)
├── model/                     ← presets.py, build.py (LlamaConfig → model), info.py (params, VRAM estimate)
├── train/                     ← loop.py, optim.py (AdamW groups), schedule.py (warmup + cosine), checkpoint.py, sft.py
├── evals/                     ← perplexity.py, samples.py, probes.py, report.py
├── export/                    ← hf.py, gguf.py, modelfile.py, card.py
└── tracking/                  ← mlflow.py, seed.py
evals/                         ← thresholds.yaml, fixed prompts, probe tasks, accepted baselines (aggregate metrics and hashes only — never corpus text)
notebooks/                     ← exploration only; never imported
data/  outputs/  mlruns/  mlflow.db   ← gitignored (anchored: `/data/`, `/outputs/`, `/mlruns/`, `/mlflow.db`)
test/                          ← mirrors src/pretrain/ (see Test structure)
Dockerfile                     ← CUDA runtime image for training jobs
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

`.gitignore` patterns for the root data folders are **anchored with a leading slash**. An
unanchored `data/` also matches `src/pretrain/data/` and `test/data/`, and git then silently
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
├── data/  tokenizer/  model/  train/  evals/  export/  tracking/   ← mirror src/pretrain/
└── e2e/                       ← pipeline_e2e_spec.py (smoke config end to end)
```

Source → spec mapping:

```
src/pretrain/cli.py                  → test/main_spec.py (CLI entry + config load)
src/pretrain/configs.py              → test/main_spec.py (config loading is part of the CLI entry)
src/pretrain/smoke.py                → test/app_spec.py (pipeline wiring)
src/pretrain/tokenizer/train.py      → test/tokenizer/train_spec.py
src/pretrain/model/build.py          → test/model/build_spec.py
src/pretrain/train/loop.py           → test/train/loop_spec.py
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main_spec.py` covers the CLI entry only: config loading, command wiring, and that training cannot start outside a tracked run. `app_spec.py` covers pipeline wiring only: the smoke config runs each stage into the next on CPU. `setup.py` makes the suite self-contained: offline mode (`HF_HUB_OFFLINE=1`), CPU device, temp output dirs, a local MLflow store and fixed seeds, set before the package is imported. It is loaded as a pytest plugin (`-p test.setup`), so no `conftest.py` and no developer `.env` file are needed. `helpers.py` holds tiny-model and tiny-dataset builders — no assertions, no fixtures. Besides these four (and `__init__.py`), the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `_spec.py` suffix (`clean.py` → `clean_spec.py`; `test_*.py` is not used).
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
6. Evals never read training shards. Training reads `train` only; checkpoint selection, early stopping and hyperparameter choice use `validation`; `test` is read only by the final eval (`eval --split test`), with the developer's go-ahead.
7. The tokenizer is trained on the `train` split only, and the model's `vocab_size` and special-token ids (`bos`, `eos`, `pad`) are read from the tokenizer — never typed into a preset.
8. Export refuses a run without an eval report that meets the thresholds, a run marked dirty, a smoke run, and a tokenizer whose parity check has not passed (override only by an explicit developer flag, recorded in the model card; an agent never passes that flag without the developer's go-ahead).
9. Datasets are loaded at a pinned revision with `trust_remote_code` off; a source whose licence is not in its data config is refused before anything is downloaded.

## Cross-cutting invariants

- **Config validated before anything heavy starts**; unknown keys are errors.
- **Every run is tracked** (config, commit and dirty flag, data and tokenizer hashes, seed, metrics, artifacts) — an untracked run does not count. MLflow's tracking URI is always set explicitly: MLflow 3 defaults to `sqlite:///mlflow.db` in the working directory, not to `mlruns/`.
- **Resume**: any long step can stop and continue from its last checkpoint.
- **CPU smoke path**: every pipeline stage has a tiny config; the whole smoke run finishes on CPU in ≤ 2 minutes; it is the build gate (see **Smoke path and go-ahead**).
- **Resource safety**: real runs have step, time, download and disk limits (Smoke path and go-ahead, rule 5); checkpoints are rotated (`save_total_limit`); shards are written to a temp name and renamed when complete, so an interrupted job leaves no half shard in the manifest.
- **Nothing large or private in git**: data, shards, checkpoints, weights, sample generations and the MLflow store are gitignored; git holds code, configs, the toy corpus, manifests, thresholds, aggregate baselines and model cards.

## Decisions log

- **Small models, honestly scoped** — presets from ~10M to ~125M parameters; this will not match ready models, and the docs say so. Larger sizes are a developer decision with a compute budget.
- **`LlamaForCausalLM` from `transformers`, randomly initialised** — a custom architecture cannot be converted to GGUF; using a llama.cpp-supported one keeps the Ollama path open.
- **Own training loop on `accelerate`** — the loop is the point of this template; no high-level trainer.
- **BPE tokenizer trained on the corpus** — vocabulary size is a config value. The first plan (byte-level BPE with the `tokenizers` library) cannot pass the stock llama.cpp converter, so the library is chosen at /setup under **Tokenizer and GGUF** (2026-12-28).
- **Two stages** — pretraining on text, then an optional instruction-tuning stage so the model can chat.
- **Token shards on disk (memmap)** — simple, fast, restartable; no data server.
