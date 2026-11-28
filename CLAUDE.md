# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MBA course repository on prompt engineering, organized into progressive chapters. Each chapter is a self-contained unit with its own virtual environment and dependencies.

## Chapter Structure

| Chapter | Topic | LangChain Version | Package Manager |
|---------|-------|-------------------|-----------------|
| `1-tipos-de-prompts/` | Fundamental techniques (Zero-shot, CoT, ToT, ReAct, etc.) | 0.3.27 | pip |
| `4-prompts-e-workflow-de-agentes/` | Agent-based code analysis workflows | root deps | pip |
| `5-gerenciamento-e-versionamento-de-prompts/` | Prompt versioning with LangSmith | 1.0.0a5 (alpha) | pip |
| `6-prompt-enriquecido/` | Query enrichment and ITER-RETGEN | 1.0.0a5 (alpha) | pip |
| `7-evaluation/` | Evaluation strategies (LangSmith, Langfuse, pairwise, etc.) | 0.3.27 | uv (workspace member) |

## Environment Setup

Each chapter (except ch. 4) has its own `.venv` and `.env`. The root `.env` holds shared API keys.

```bash
# Per-chapter setup (chapters 1, 5, 6)
cd <chapter-folder>
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Add OPENAI_API_KEY and other keys to .env

# Chapter 7 uses uv (workspace member of root)
cd 7-evaluation
uv sync
```

Required env vars: `OPENAI_API_KEY`. Optional: `LANGCHAIN_API_KEY` / `LANGSMITH_API_KEY` (for tracing/remote prompt management), `TAVILY_API_KEY`, `GITHUB_TOKEN`.

## Running Scripts

All chapters run scripts directly — there is no build step.

```bash
# Chapter 1 — one file per technique
python 0-Role-prompting.py
python 3-CoT.py
# ... etc.

# Chapter 5 — agents
python src/agent_code_reviewer.py
python src/agent_pull_request.py
python src/langsmith_push.py   # push prompts to LangSmith

# Chapter 6
python 0-No-expansion.py
python 1-ITER_RETGEN.py
python 2-query-enrichment.py

# Chapter 7 — per sub-example: upload dataset first, then run evaluation
cd 7-evaluation
python 1-basic/upload_dataset.py && python 1-basic/run.py
python 3-pairwise/upload_dataset.py && python 3-pairwise/run.py
```

## Testing

Only chapter 5 has a pytest suite:

```bash
cd 5-gerenciamento-e-versionamento-de-prompts
pytest tests/test_prompts.py -v        # specific file
pytest tests/ -v                       # all tests
pytest -k "test_name" -v               # by name pattern
```

## Architecture: Chapter 5 (Prompt Management)

The most complex chapter. Key components:

- `prompts/registry.yaml` — maps prompt IDs to their versioned directories
- `prompts/<name>/v<x.y.z>/` — versioned YAML prompt files
- `src/prompt_registry.py` — loads prompts from YAML; falls back to LangSmith if remote
- `src/langsmith_client.py` — wraps LangSmith SDK for push/pull operations
- `src/agent_code_reviewer.py` / `src/agent_pull_request.py` — LangGraph agents that consume versioned prompts

Prompt files follow a YAML schema with required fields validated by `tests/test_prompts.py`.

## Architecture: Chapter 7 (Evaluation)

Shared utilities live in `7-evaluation/shared/`. Each numbered sub-folder is an independent evaluation strategy:

1. `1-basic/` — format validators, LLM-as-judge, embedding distance
2. `2-precision/` — Precision/Recall/F1 metrics
3. `3-pairwise/` — LLM pairwise comparison
4. `4-pairwise-doc/` — pairwise with detailed metrics
5. `5-langfuse/` — Langfuse (open-source alternative to LangSmith)

## LangChain Version Divergence

Chapters 1, 4, and 7 pin **LangChain 0.3.27** (stable). Chapters 5 and 6 use **LangChain 1.0.0a5** (alpha). Do not mix dependencies across chapters — always activate the correct venv.

## Key Patterns

- All scripts load env vars via `python-dotenv` (`load_dotenv()` at top of file)
- LLM model is controlled by `LLM_MODEL` env var (default: `gpt-4o-mini`)
- Chapter 1 uses `utils.py:print_llm_result()` with Rich for formatted terminal output
- LangGraph agents (chapters 5, 6) use `langgraph` state graphs, not plain LangChain chains
