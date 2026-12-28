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

## Write the smallest complete change

Adapted from Ponytail by DietrichGebert (MIT) — https://github.com/DietrichGebert/ponytail.

Before writing, list every place the change must reach (callers, tests, fixtures, config,
exports). Then take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for — and name
   what you skipped in one line.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. The standard library or a platform feature? Use it — unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works — no wrapper, abstraction, config or "for later"
   code nobody asked for. Deleting beats adding.

Be lazy about the solution, never about the change itself. **Never cut:** validation at trust
boundaries, error handling that prevents data loss, security, accessibility, tests for
non-trivial logic, anything the developer asked for.

A known limit taken on purpose gets one comment where it lives:
`shortcut: <the limit>, <when to upgrade>` (e.g. `// shortcut: no rate limit, add before public
launch`). `kit_check.py --debt` lists them all.

## Python

- Python 3.12, full type hints, `mypy --strict` clean on `src/`; tensor shapes documented in
  docstrings (`(batch, seq, hidden)`).
- A `src/` layout package; entry points are thin CLI commands (`python -m <pkg>.cli …`), all
  logic in importable functions so tests can call them.
- Config: YAML files in `configs/` read with `yaml.safe_load` and validated by Pydantic models;
  unknown keys are an error.
- No notebooks in the pipeline. Exploration notebooks live in `notebooks/`, are never imported,
  and never hold the only copy of logic.
- Device and dtype are explicit; code runs on CPU for smoke runs and tests.
- Errors: fail fast with a clear message (missing dataset, licence not recorded, VRAM estimate
  too high); no bare `except:`.

## Experiments

- One run = one config + one seed + one data manifest → one MLflow run. Compare runs in MLflow,
  not in ad-hoc printouts.
- Checkpoints go to `outputs/<run-id>/` (gitignored) and, when kept, to the artifact store.
  Only the newest `save_total_limit` checkpoints are kept on disk; a run checks free disk before
  it starts and never fills the volume.
- Real runs (GPU, a downloaded model or dataset, a full eval, an export) start only with the
  developer's go-ahead — `context/architecture.md` → Smoke path and go-ahead.

## Security and licences

- Secrets only via env. Base models and datasets are used only within their licences; the
  licence is recorded before first use.
- Loading weights: `safetensors` only; never unpickle checkpoints from untrusted sources
  (`torch.load(..., weights_only=True)` for our own).
- Models, tokenizers and datasets are loaded at a pinned revision with `trust_remote_code` off;
  code shipped inside a model or dataset repository is never executed without the developer's
  approval.
- Tokens are least-privilege: the Hugging Face token used for training is read-only; the write
  token is used only by the publish step.
- Dataset rows and model outputs do not go into logs, commit messages, bug reports or the
  context files — quote a record id and the manifest hash instead.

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
