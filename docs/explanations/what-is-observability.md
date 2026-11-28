# What is Observability?

## Simple Explanation

Observability is the ability to understand what your system is doing by looking at the data it produces. If something goes wrong, observability tells you *where*, *when*, and *why* without needing to reproduce the problem or add new instrumentation.

The three pillars of observability are:
- **Traces:** A record of a request's journey through your system
- **Metrics:** Numerical measurements over time (latency, error rate, throughput)
- **Logs:** Timestamped events with context

---

## Why Observability Matters for AI Systems

For a traditional web API, observability tells you: "The database query took 2 seconds instead of 20ms."

For an AI system like OpsPilot, you need more. You need to know:
- Which LLM call took the longest?
- Did the retrieval find relevant documents?
- Did the agent reach the right node?
- How many tokens did the investigation cost?
- Did the model return a valid structured output or did it fail validation?

Standard observability tools don't capture this. You need **LLM-specific observability** (Langfuse) on top of standard observability (OpenTelemetry).

---

## Traces Explained

A **trace** represents a complete operation from start to finish. In OpsPilot, one incident investigation is one trace.

A trace is made of **spans** — individual steps within the operation:

```
Trace: incident-investigation (22,000ms)
  ├── Span: classify_incident (1,200ms)
  │     └── LLM call: gpt-4o-mini (1,100ms, 850 tokens)
  ├── Span: search_knowledge (280ms)
  │     └── DB query: vector_search (240ms)
  ├── Span: call_tools (1,800ms)
  │     ├── Tool: get_service_health (320ms)
  │     ├── Tool: get_deployment_history (280ms)
  │     └── Tool: get_error_logs (1,200ms)
  ├── Span: analyze_findings (3,400ms)
  │     └── LLM call: gpt-4o-mini (3,200ms, 2,100 tokens)
  └── Span: draft_report (2,800ms)
        └── LLM call: gpt-4o-mini (2,600ms, 1,800 tokens)
```

Langfuse shows you this tree for every investigation, so you can:
- Identify which step is slowest
- See exactly what was sent to the model
- See what the model returned
- Calculate cost per investigation

---

## What to Track in OpsPilot

### Per Investigation
- Total latency (wall clock time)
- Latency per node
- Number of LLM calls
- Total tokens (input + output)
- Estimated cost
- Number of tool calls
- Number of documents retrieved
- Final outcome (RESOLVED, FAILED, AWAITING_APPROVAL)

### Aggregated
- Average cost per investigation
- Average latency per investigation
- Error rate (failed investigations / total)
- Classification accuracy (from evaluation suite)

---

## Observability vs Monitoring

| Monitoring | Observability |
|---|---|
| Alerts when something is wrong | Tells you *why* it's wrong |
| Binary: up or down | Continuous spectrum of health |
| Answers known questions | Answers unknown questions |
| "Is the API responding?" | "Why is this specific investigation taking 3× longer than average?" |

For OpsPilot, both matter. Monitoring catches problems. Observability helps you diagnose them.

---

## The LangChain Market Data

From the State of Agent Engineering survey (1,300+ professionals):
- **89% implement observability** in their agent systems

This is not a nice-to-have. It is what the industry expects. If you can demonstrate that your agent is fully traced and you can explain its behavior from traces, that is a significant differentiator.

For the implementation, see `docs/architecture/observability.md`.
