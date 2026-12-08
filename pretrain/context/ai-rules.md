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
- There is no base model: weights start random. The architecture preset, tokenizer version and vocabulary size are pinned in the config and logged: preset = TBD (`tiny` ~10M, `small` ~50M, `base` ~125M parameters), vocabulary = TBD.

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

- Every checkpoint kept is evaluated on the held-out split (loss, perplexity) and on a fixed prompt set for sample generations; runs are compared with the previous accepted run of the same preset.
- Thresholds (HARD once filled): validation perplexity ≤ TBD for the chosen preset, no NaN / divergence, sample-set checks (non-empty, non-repeating) pass; for the instruction stage: format-valid rate ≥ TBD; tolerance TBD.
- A model is exported only when its eval report meets the thresholds; the report is stored
  with the model card.
- LLM-graded metrics (if used) call Claude through the official `anthropic` SDK with the judge
  model and prompt versioned in `evals/`; they cost money — ask before a full graded run.

## Export

- The model is defined with a llama.cpp-supported architecture (`transformers` `LlamaConfig` / `LlamaForCausalLM`, randomly initialised) so it can be exported: save safetensors + tokenizer → convert to GGUF → quantise → write an Ollama `Modelfile` (chat template from the tokenizer, stop tokens) → `ollama create` → run the sample set against the Ollama model.
- Every exported model has a model card: base model and licence, data manifest hash, config,
  eval results vs. the baseline, intended use, known limits.
- Secrets (Hugging Face token, MLflow credentials) only via env; never in configs, logs or cards.
