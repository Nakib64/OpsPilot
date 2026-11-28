# Feature: Observability Dashboard

See `docs/architecture/observability.md` for the full implementation design.

## Summary

The observability dashboard provides visibility into agent behavior, performance, and cost. It is not a custom-built dashboard — it uses Langfuse's built-in UI plus structured logs.

## What You Can See

### In Langfuse (http://localhost:3001)

- **Traces:** Every incident investigation as a complete trace
- **Spans:** Each node in the LangGraph workflow with timing
- **LLM calls:** Input prompt, output, model, latency, tokens
- **Token usage:** Per call and per investigation
- **Cost:** Estimated USD cost per investigation
- **Error rate:** Failed investigations vs successful

### In Application Logs

- Structured JSON logs from both services
- Searchable in Docker logs: `docker compose logs ai-service -f`

### In the Incidents UI

- Investigation status (which node is currently running)
- Completion time
- Model used

## Why This Matters

Observability lets you:
1. **Debug failures** — See exactly which node failed and what the state was
2. **Optimize cost** — Identify expensive LLM calls and reduce them
3. **Catch quality issues** — Low-relevance retrievals, high-latency nodes
4. **Demonstrate engineering maturity** — 89% of agent teams implement observability (LangChain survey)

## Phase

Built in Phase 9.
