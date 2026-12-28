# AI Rules — training

How this project trains, evaluates and exports models. Agents read it before any training
work; the evals gate enforces it. (The file keeps the name `ai-rules.md` so the shared skills
and `kit_check` find it.)

## Reproducibility (HARD)

- Every run is defined by one config file in `configs/` (YAML → a validated Pydantic model).
  No hyperparameters hard-coded in training code; no values changed by editing code between runs.
- Every run logs to MLflow: the full resolved config, git commit and whether the tree was dirty,
  dataset manifest hash, library versions (from the locked environment), seed, hardware, metrics
  per step, and the final artifacts' hashes.
- Seeds are set for Python, NumPy, PyTorch (CPU and CUDA) and data-loader workers from the one
  `seed` in the config; a run can resume from its last checkpoint and reach the same result
  within tolerance. Bit-exact results are expected on CPU only.
- Anything that assigns data (splits, sampling, shuffling) uses a stable hash (SHA-256) or a
  seeded generator — never Python's built-in `hash()`, which changes between processes.
- Dependencies are pinned by the committed `uv.lock`; the training image in `Dockerfile` starts
  from a base image pinned by tag and digest.
- The base model is pinned by Hugging Face repo **and revision** (commit hash), with its licence recorded: base LLM = TBD (set at /setup), base embedding model = TBD (set at /setup), base reranker = TBD (set at /setup). A config without a revision or a licence is rejected before anything is downloaded.

## Compute cost (HARD)

- Training costs GPU time and money. **The build never starts a full training run by itself.**
  It may run the CPU smoke run (a tiny random model / tiny fixtures, ≤ 2 minutes) freely; anything
  on a GPU, anything that downloads a base model or a dataset, or anything longer than that is
  started by the developer or with their explicit go-ahead, after the build states the command,
  config, hardware, expected duration and expected disk use.
- The rule is enforced in code, not only here: `context/architecture.md` → **Smoke path and
  go-ahead** (smoke guards, `--approved-by` on real runs, step / time / disk limits).
- Hardware assumptions are config: target GPU = TBD, max run time = TBD. Both are required keys
  of a real training config; the run stops at the limit and keeps its last checkpoint.
- Mixed precision, gradient accumulation and checkpoint interval are config values; a run that
  will not fit in VRAM fails fast with the estimate, not after an hour.
- 4-bit (QLoRA) loading needs a CUDA GPU. It is never part of the smoke run or the tests; tests
  cover only the mapping from config to the quantisation settings, and the first real 4-bit load
  is checked in a developer-approved run.

## Data

- Only datasets recorded in `context/data.md` (source, licence/consent, manifest hash).
- The test split is never used for training, early stopping, or choosing checkpoints or
  hyperparameters — those use the validation split.
- No dataset files, checkpoints or weights in git: `/data/`, `/outputs/`, `/mlruns/`,
  `/mlflow.db`, `*.safetensors`, `*.gguf`, `*.pt`, `*.pth`, `*.bin`, `*.ckpt` are gitignored (the
  folder patterns anchored — see `context/architecture.md` → Folder structure).
- Dataset rows and model outputs never reach git through a side door: eval reports with
  per-example rows, sample generations and MLflow artifacts stay in `outputs/` and the artifact
  store; `evals/` in git holds thresholds, prompts written for the project, and aggregate numbers.

## Evals (gate 8)

- Every fine-tuned model is compared with **its base model** on the same held-out test split, plus a fixed set of regression prompts (things the base model did well must not get worse).
- **Same conditions for both sides.** Base and tuned models go through the same eval code at the
  same commit, the same examples in the same order, the same prompt rendering (the base model's
  chat template), the same decoding settings (greedy by default, fixed `max_new_tokens`, fixed
  seed), the same precision and the same metric code. A cached base result is reused only when
  base revision, data hash, eval config hash and eval code commit all match; otherwise the base
  is measured again. A number taken from a model card or a leaderboard is never the baseline.
- **Retrieval metrics need a fixed corpus.** nDCG / MRR / recall are computed against one
  candidate corpus defined in `context/data.md` → Splits, identical for base and tuned models and
  recorded in the report by hash.
- Thresholds (HARD once filled): LLM: task metric ≥ TBD and ≥ base + TBD, format-valid rate ≥ TBD, regression-set pass rate ≥ TBD; embeddings: nDCG@10 ≥ base + TBD, recall@10 ≥ TBD; reranker: MRR@10 ≥ base + TBD; tolerance TBD.
- The code reads the thresholds from `evals/thresholds.yaml`, which must say the same as the line
  above. **A missing or `TBD` threshold fails the gate** — it never counts as passed.
- Thresholds, the regression set and the accepted baselines are the developer's. An agent never
  lowers a threshold, edits or drops a regression prompt, or re-records a baseline to make a run
  pass; it reports the failing numbers and asks.
- The test split is for the final check of a chosen model. Every full eval is logged with its
  run id; picking among runs by their test scores is model selection on the test split and is
  not allowed — compare candidates on validation, then run the full eval on the one chosen.
- The smoke suite on the smoke run proves the eval code path only; its numbers are never a
  quality claim and are never compared with thresholds.
- A model is exported only when its eval report meets the thresholds; the report is stored
  with the model card.
- LLM-graded metrics (if used) call Claude through the official `anthropic` SDK with the judge
  model (TBD (set at /setup)) and prompt versioned in `evals/`; they cost money and send test
  examples to an external API — ask before any graded run, never run one in a gate or in CI, and
  only on data whose consent in `context/data.md` allows it. A graded score supports a decision;
  it is not one of the HARD thresholds unless the developer adds it.

## Export

- LLM export path: merge the LoRA adapter into the base model → convert to GGUF with llama.cpp → quantise (default `Q4_K_M`: TBD) → write an Ollama `Modelfile` (the base model's chat template, parameters, system prompt) → `ollama create` → run the eval smoke set against the Ollama model. The quantised model is evaluated too — quantisation can change quality.
- The adapter is merged into the base model loaded in full precision (the pinned revision),
  never into the 4-bit model used for training.
- An Ollama `Modelfile` `TEMPLATE` is a Go template, not the Jinja chat template from the
  tokenizer: never paste the Jinja text. Reuse the template and stop parameters Ollama publishes
  for the same base model when they exist, otherwise write the Go template by hand. Either way
  the check after `ollama create` is the proof: the smoke set through Ollama must stay within the
  tolerance of the unquantised tuned model on the same examples, or the export fails.
- Export needs real weights, tens of GB of free disk and the external tools in
  `context/architecture.md`; it is an "ask first" command. Publishing (`--push`) is a separate
  go-ahead: weights tuned on the project's data leave the machine only to the private store named
  in the export config.
- Every exported model has a model card: base model and licence, data manifest hash, config,
  eval results vs. the baseline, intended use, known limits. A card never quotes dataset rows.
- Secrets (Hugging Face token, MLflow credentials, the judge API key) only via env; never in
  configs, logs, MLflow params or cards.
