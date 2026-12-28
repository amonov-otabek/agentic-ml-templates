# AI Rules — training

How this project trains, evaluates and exports models. Agents read it before any training
work; the evals gate enforces it. (The file keeps the name `ai-rules.md` so the shared skills
and `kit_check` find it.)

## Reproducibility (HARD)

- Every run is defined by one config file in `configs/` (YAML → a validated Pydantic model).
  No hyperparameters hard-coded in training code; no values changed by editing code between runs.
- Every run logs to MLflow: the full resolved config, git commit and whether the tree was dirty,
  dataset manifest hash, tokenizer hash, library versions (from the locked environment), seed,
  hardware, metrics per step, and the final artifacts' hashes.
- Seeds are set for Python, NumPy, PyTorch (CPU and CUDA) and the batch sampler from the one
  `seed` in the config (each process of a multi-GPU run derives its own from seed + rank); a run
  can resume from its last checkpoint and reach the same result within tolerance. Bit-exact
  resume is expected on CPU only.
- Anything that assigns data (splits, sampling, shuffling) uses a stable hash (SHA-256) or a
  seeded generator — never Python's built-in `hash()`, which changes between processes.
- Dependencies are pinned by the committed `uv.lock`; the training image in `Dockerfile` starts
  from a base image pinned by tag and digest. Datasets from a hub are pinned by revision.
- There is no base model: weights start random. The architecture preset, tokenizer version and vocabulary size are pinned in the config and logged: preset = TBD (`tiny` ~10M, `small` ~50M, `base` ~125M parameters), vocabulary = TBD.
- The preset sizes above are rough labels: the real parameter count depends on the vocabulary
  size and is whatever `model info` computes for the config.

## Compute cost (HARD)

- Training costs GPU time and money. **The build never starts a full training run by itself.**
  It may run the CPU smoke run (the micro model on the toy corpus, ≤ 2 minutes) freely; anything
  on a GPU, anything that downloads a dataset, anything on the real corpus, or anything longer
  than that is started by the developer or with their explicit go-ahead, after the build states
  the command, config, hardware, expected duration, and expected download and disk size.
- The rule is enforced in code, not only here: `context/architecture.md` → **Smoke path and
  go-ahead** (smoke guards, `--approved-by` on real runs, step / time / download / disk limits).
- Hardware assumptions are config: target GPU = TBD, max run time = TBD. Both are required keys
  of a real training config; the run stops at the limit and keeps its last checkpoint.
- Mixed precision, gradient accumulation and checkpoint interval are config values; a run that
  will not fit in VRAM fails fast with the estimate, not after an hour.
- No pretraining run gets a go-ahead before the tokenizer parity check has passed
  (`context/architecture.md` → Tokenizer and GGUF): a tokenizer that cannot be exported makes
  every GPU hour spent on it worthless for the Ollama path.

## Data

- Only datasets recorded in `context/data.md` (source, licence/consent, manifest hash).
- The test split is never used for training, early stopping, or choosing checkpoints or
  hyperparameters — those use the validation split.
- No dataset files, shards, checkpoints or weights in git: `/data/`, `/outputs/`, `/mlruns/`,
  `/mlflow.db`, `*.safetensors`, `*.gguf`, `*.pt`, `*.pth`, `*.bin`, `*.ckpt` are gitignored (the
  folder patterns anchored — see `context/architecture.md` → Folder structure).
- Corpus text and model samples never reach git through a side door: sample generations and
  per-example outputs stay in `outputs/` and the artifact store; `evals/` in git holds
  thresholds, prompts and probes written for the project, and aggregate numbers.

## Evals (gate 8)

- Every checkpoint kept is evaluated on the held-out split (loss, perplexity) and on a fixed prompt set for sample generations; runs are compared with the previous accepted run of the same preset.
- "Held-out" for kept checkpoints means the `validation` split. The `test` split is read once,
  for the checkpoint chosen on validation, with the developer's go-ahead; choosing among
  checkpoints or runs by their test numbers is not allowed.
- **Only like is compared with like.** Per-token loss and perplexity depend on the tokenizer, so
  two runs are compared on them only when tokenizer hash, eval data hash, context length and eval
  code commit are the same. Every report also gives **bits per byte** of the evaluated text,
  which stays comparable when the tokenizer changes; a comparison across tokenizers uses that and
  nothing else. The report records all four values, and a mismatch is an error, not a footnote.
- Probe tasks are built from held-out text only (the `validation` split for per-checkpoint
  numbers), never from `train`; samples use fixed seeds and decoding settings.
- Thresholds (HARD once filled): validation perplexity ≤ TBD for the chosen preset, no NaN / divergence, sample-set checks (non-empty, non-repeating) pass; for the instruction stage: format-valid rate ≥ TBD; tolerance TBD.
- The code reads the thresholds from `evals/thresholds.yaml`, which must say the same as the line
  above. **A missing or `TBD` threshold fails the gate** — it never counts as passed.
- Thresholds, the fixed prompts, the probes and the accepted baselines are the developer's. An
  agent never loosens a threshold, edits a prompt or probe, or re-records a baseline to make a run
  pass; it reports the failing numbers and asks.
- The smoke run's eval proves the code path only; its numbers are never a quality claim and are
  never compared with thresholds.
- A model is exported only when its eval report meets the thresholds; the report is stored
  with the model card.
- This template has no LLM-graded metric. Adding one (a judge model called through an API) is a
  developer decision and a new feature: it costs money and sends text to an external service.

## Export

- The model is defined with a llama.cpp-supported architecture (`transformers` `LlamaConfig` / `LlamaForCausalLM`, randomly initialised) so it can be exported: save safetensors + tokenizer → convert to GGUF → quantise → write an Ollama `Modelfile` (chat template from the tokenizer, stop tokens) → `ollama create` → run the sample set against the Ollama model.
- A supported architecture is not enough: the tokenizer must pass the parity check in
  `context/architecture.md` → Tokenizer and GGUF, and the exported model's token ids are checked
  again at export.
- An Ollama `Modelfile` `TEMPLATE` is a Go template, not the Jinja chat template stored with the
  tokenizer: the Go template is written by hand for this project's chat format and kept next to
  the Jinja one. The check after `ollama create` is the proof: for the fixed prompts, greedy
  output through Ollama (unquantised GGUF) must match the PyTorch model's, and the quantised
  model must stay within the tolerance. A model that skipped the instruction stage is exported
  with a plain completion template.
- Every exported model has a model card: preset and parameter count, tokenizer and its hash,
  corpus manifest hash with every source's licence and required attribution, config, eval results
  vs. the previous accepted run, intended use, known limits. A card never quotes corpus text.
- Secrets (Hugging Face token, MLflow credentials) only via env; never in configs, logs, MLflow
  params or cards.
