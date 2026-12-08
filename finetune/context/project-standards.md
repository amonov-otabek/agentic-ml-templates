# Project Standards

Implementation rules for all code in `finetune`. Training rules are in `context/ai-rules.md`;
the dataset contract is in `context/data.md`. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file, `context/ai-rules.md` and `context/data.md` before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — tests for code, evals for model quality.
4. **Clean over clever** — a training script someone can read in one sitting beats a framework.
5. **One thing at a time** — never mix a refactor with a change that affects results.
6. **Failures are expected** — out-of-memory, NaN loss and interrupted runs are handled paths (fail fast, resume).
7. **Fix root causes** — a bad metric is investigated in the data first, then the config, then the code.

## Python

- Python 3.12, full type hints, `mypy --strict` clean on `src/`; tensor shapes documented in
  docstrings (`(batch, seq, hidden)`).
- A `src/` layout package; entry points are thin CLI commands (`python -m <pkg>.cli …`), all
  logic in importable functions so tests can call them.
- Config: YAML files in `configs/` validated by Pydantic models; unknown keys are an error.
- No notebooks in the pipeline. Exploration notebooks live in `notebooks/`, are never imported,
  and never hold the only copy of logic.
- Device and dtype are explicit; code runs on CPU for smoke runs and tests.
- Errors: fail fast with a clear message (missing dataset, licence not recorded, VRAM estimate
  too high); no bare `except:`.

## Experiments

- One run = one config + one seed + one data manifest → one MLflow run. Compare runs in MLflow,
  not in ad-hoc printouts.
- Checkpoints go to `outputs/<run-id>/` (gitignored) and, when kept, to the artifact store.

## Security and licences

- Secrets only via env. Base models and datasets are used only within their licences; the
  licence is recorded before first use.
- Loading weights: `safetensors` only; never unpickle checkpoints from untrusted sources
  (`torch.load(..., weights_only=True)` for our own).

## Testing

- **Where tests live (HARD):** every test file is under `test/` (`main`, `app`, `setup`, `helpers`,
  `e2e/`), at the path that mirrors its source file — see `context/architecture.md` → **Test structure**.
- Tests run on CPU in seconds with tiny models and tiny fixtures; no network, no GPU, no downloads.
  New behaviour ships with a happy-path test plus at least one error case.
- Pre-existing tests stay green; a change that breaks them is not done.

## Comments, TODOs, dependencies

- Comments explain *why*. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using a library API (transformers, peft, trl, sentence-transformers, tokenizers,
  accelerate), check the installed version's docs or source — these APIs change often.
