# Architecture: Observability

## What Observability Means

Observability is the ability to understand what your system is doing, why it is doing it, and what went wrong when things fail — using the data the system itself produces.

For an AI system like OpsPilot, observability covers:
- **LLM traces:** Every LLM call, its input, output, latency, and token count
- **Agent workflow traces:** Which nodes ran, how long each took, what state was at each step
- **Service metrics:** API latency, error rates, database query times
- **Structured logs:** Events that happened, with context

---

## Observability Stack

| Layer | Tool | What it captures |
|---|---|---|
| LLM & agent traces | Langfuse | LLM calls, tokens, cost, agent node runs |
| Service tracing | OpenTelemetry | HTTP spans, DB queries, service latency |
| Structured logging | Python `structlog` / NestJS `winston` | Events with context |
| Metrics dashboard | Langfuse built-in | Per-run latency, cost, error rate |

---

## Langfuse Integration

Langfuse is an open-source LLM observability platform. Run it locally with Docker:

```yaml
# docker-compose.yml addition
langfuse:
  image: langfuse/langfuse:latest
  ports:
    - "3001:3000"
  environment:
    DATABASE_URL: postgresql://langfuse:langfuse@postgres:5432/langfuse_db
    NEXTAUTH_SECRET: changeme
```

### Tracing Agent Runs

```python
from langfuse import Langfuse
from langfuse.callback import CallbackHandler

langfuse = Langfuse()

async def run_workflow(graph, request, workflow_id):
    # Create a trace for this investigation
    trace = langfuse.trace(
        name="incident-investigation",
        input={"incident_id": request.incident_id},
        metadata={"workflow_id": workflow_id},
    )
    
    # Pass Langfuse callback to LangGraph
    langfuse_handler = CallbackHandler(trace_id=trace.id)
    
    result = await graph.ainvoke(
        initial_state,
        config={
            "configurable": {"thread_id": workflow_id},
            "callbacks": [langfuse_handler],
        }
    )
    
    # Update trace with final metrics
    trace.update(
        output={"status": result.get("status")},
        metadata={
            "token_cost": result.get("token_cost"),
            "latency_ms": result.get("latency_ms"),
        }
    )
```

### What You See in Langfuse

For each investigation, Langfuse shows:
- Timeline of all LLM calls with timing
- Input/output for each LLM call
- Token usage per call and total
- Estimated cost
- Which nodes ran and their duration

---

## OpenTelemetry for FastAPI

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.asyncpg import AsyncPGInstrumentor

# Auto-instrument FastAPI (HTTP spans)
FastAPIInstrumentor.instrument_app(app)

# Auto-instrument asyncpg (database spans)
AsyncPGInstrumentor().instrument()
```

---

## Key Metrics to Track Per Investigation

```
investigation_latency_ms     Total wall-clock time
llm_calls_count              Number of LLM API calls
total_tokens_used            Input + output tokens
estimated_cost_usd           Rough cost calculation
tool_calls_count             Number of MCP tool calls
retrieval_chunks_count       Number of document chunks retrieved
error_count                  Errors during the workflow
outcome                      RESOLVED | FAILED | AWAITING_APPROVAL
```

These should be:
1. Stored in the `agent_runs` table in PostgreSQL
2. Visible in Langfuse
3. Summarized in the README evaluation section

---

## Structured Logging

All services should emit structured JSON logs (not plain text strings):

```python
# FastAPI (Python)
import structlog

log = structlog.get_logger()

async def classify_incident(state: AgentState) -> dict:
    log.info("node_started", 
             node="classify_incident", 
             incident_id=state.incident_id)
    
    result = await call_llm(...)
    
    log.info("node_completed",
             node="classify_incident",
             incident_id=state.incident_id,
             severity=result.severity,
             confidence=result.confidence)
    
    return {"classification": result}
```

```typescript
// NestJS (TypeScript)
this.logger.log({
  event: 'approval_decided',
  approval_id: approvalId,
  incident_id: approval.incidentId,
  decision: dto.decision,
  reviewed_by: userId,
});
```

Structured logs can be searched, filtered, and aggregated. Plain text logs cannot.
