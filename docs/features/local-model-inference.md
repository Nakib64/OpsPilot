# Feature: Local Model Inference

See `docs/explanations/why-fastapi-and-nestjs.md` for context on the Python ecosystem.

## Summary

Local model inference allows OpsPilot to run investigations using a locally hosted LLM (via Ollama) instead of a cloud-hosted model API. This is a Phase 12 feature for experimentation and comparison.

## Why This Matters

1. **Cost:** Local models have zero per-token cost (only compute cost)
2. **Privacy:** No data leaves your machine
3. **Learning:** Understanding capability differences between model sizes
4. **Portfolio:** Shows you understand the full model deployment landscape

## Setup

```bash
# Install Ollama (Windows/Mac/Linux)
# Download from https://ollama.ai

# Pull a model
ollama pull llama3.1:8b

# Verify it works
ollama run llama3.1:8b "What is a database connection pool?"
```

## FastAPI Integration

The LLM client checks an environment variable to decide which provider to use:

```python
# .env
LLM_PROVIDER=ollama       # or: openai, anthropic
LLM_MODEL=llama3.1:8b     # or: gpt-4o-mini, claude-3-5-haiku
```

Both providers use the OpenAI-compatible API (Ollama exposes an OpenAI-compatible API).

## Expected Capability Differences

Smaller local models (7B-8B parameters) generally:
- Are less capable at structured output extraction
- Need simpler prompts
- Are slower per token but free
- Have more limited context windows

The evaluation suite will reveal exactly where the gaps are. Document and publish those gaps — that is more valuable than claiming the local model "works fine".

## Phase

Built in Phase 12.
