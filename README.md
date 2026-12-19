# Agentic ML Templates

Templates for projects that **make or change models** (the build kit: `agentic-features`).
Each folder is a project starting point with `CLAUDE.md`, `AGENTS.md`, `context/` and
`.claude/skills/` (`setup`, `build`, `review`, `solve`).

| Template | What it is | Runs on | Output |
| --- | --- | --- | --- |
| `finetune` | Fine-tune ready open models: LoRA / QLoRA for LLMs (Llama, Qwen, Mistral, Gemma), plus embedding and reranker fine-tuning for better RAG search | 1 GPU (24 GB) for ~8B models | adapter → GGUF → Ollama, model card |
| `pretrain` | Train your own small LLM from zero: corpus, tokenizer, transformer (10M–125M parameters), pretraining, instruction tuning | 1+ GPUs | your model → GGUF → Ollama |

How they connect to `agentic-ai-templates`:

```
rag-*-api (FEAT-11 training data export) → finetune → Ollama → python-local-llm-api / rag-*-api (LLM_PROVIDER=ollama)
```

Rules that differ from the API templates:

- `context/data.md` is the dataset contract (sources, licences, formats, splits).
- `context/ai-rules.md` holds the training rules: reproducibility, compute cost, evals, export.
- The build gate is a **CPU smoke run**. Agents never start a full GPU training run or a full
  eval without the developer's go-ahead.
- Datasets, checkpoints and weights never go in git.

Start: copy a template folder, run `/setup`, then `build FEAT-01`.
Skills are synced from `agentic-features` (`python3 scripts/sync_skills.py`); never edit the copies here.
