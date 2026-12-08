# AI Rules — training

How this project trains, evaluates and exports models. Agents read it before any training
work; the evals gate enforces it. (The file keeps the name `ai-rules.md` so the shared skills
and `kit_check` find it.)

## Reproducibility (HARD)

- Every run is defined by one config file in `configs/` (YAML → a validated Pydantic model).
  No hyperparameters hard-coded in training code; no values changed by editing code between runs.
- Every run logs to MLflow: the full resolved config, git commit, dataset manifest hash,
  library versions, seed, hardware, metrics per step, and the final artifacts' hashes.
- Seeds are set for Python, NumPy and PyTorch; a run can resume from its last checkpoint and
  reach the same result within tolerance.
- The base model is pinned by Hugging Face repo **and revision** (commit hash), with its licence recorded: base LLM = TBD, base embedding model = TBD, base reranker = TBD.

## Compute cost (HARD)

- Training costs GPU time and money. **The build never starts a full training run by itself.**
  It may run the CPU smoke run (a tiny model / tiny subset, ≤ 2 minutes) freely; anything on a
  GPU or longer than that is started by the developer or with their explicit go-ahead, after
  the build states the expected duration and hardware.
- Hardware assumptions are config: target GPU = TBD, max run time = TBD.
- Mixed precision, gradient accumulation and checkpoint interval are config values; a run that
  will not fit in VRAM fails fast with the estimate, not after an hour.

## Data

- Only datasets recorded in `context/data.md` (source, licence/consent, manifest hash).
- The test split is never used for training or model selection.
- No dataset files, checkpoints or weights in git: `data/`, `outputs/`, `mlruns/`, `*.safetensors`,
  `*.gguf`, `*.pt`, `*.bin` are gitignored.

## Evals (gate 8)

- Every fine-tuned model is compared with **its base model** on the same held-out test split, plus a fixed set of regression prompts (things the base model did well must not get worse).
- Thresholds (HARD once filled): LLM: task metric ≥ TBD and ≥ base + TBD, format-valid rate ≥ TBD, regression-set pass rate ≥ TBD; embeddings: nDCG@10 ≥ base + TBD, recall@10 ≥ TBD; reranker: MRR@10 ≥ base + TBD; tolerance TBD.
- A model is exported only when its eval report meets the thresholds; the report is stored
  with the model card.
- LLM-graded metrics (if used) call Claude through the official `anthropic` SDK with the judge
  model and prompt versioned in `evals/`; they cost money — ask before a full graded run.

## Export

- LLM export path: merge the LoRA adapter into the base model → convert to GGUF with llama.cpp → quantise (default `Q4_K_M`: TBD) → write an Ollama `Modelfile` (the base model's chat template, parameters, system prompt) → `ollama create` → run the eval smoke set against the Ollama model. The quantised model is evaluated too — quantisation can change quality.
- Every exported model has a model card: base model and licence, data manifest hash, config,
  eval results vs. the baseline, intended use, known limits.
- Secrets (Hugging Face token, MLflow credentials) only via env; never in configs, logs or cards.
