# Phase 9: Observability

**Duration:** Weeks 19–20 (10 working days)  
**GitHub Milestone:** `Phase 9 — Observability`  
**Release Tag on Completion:** `v0.9.0-alpha` (or wait until Phase 10 for `v0.9.0`)  
**Label:** `phase-09`  
**Goal:** Instrument every layer of OpsPilot so you can trace any investigation end-to-end — LangGraph node timings, LLM prompts/responses/tokens/cost in Langfuse, HTTP/DB spans via OpenTelemetry, and structured JSON logs across NestJS and FastAPI.

---

## Scope & Boundaries

**In this phase:**
- Self-hosted Langfuse service running locally via Docker Compose (`:3001`)
- Langfuse tracing on LangGraph workflows (`CallbackHandler`) and direct LLM client calls
- OpenTelemetry instrumentation for FastAPI HTTP requests and `asyncpg` database queries
- Structured JSON logging with `structlog` (Python) and `winston` or `nestjs-pino` (NestJS), eliminating raw `print()` / `console.log()` calls
- Persisting per-run telemetry (`token_cost`, `latency_ms`, `model_used`) into PostgreSQL `agent_runs`

**Explicitly NOT in this phase:**
- No custom React metrics charts yet (Langfuse UI serves as the trace/cost dashboard)
- No security hardening changes yet (that is Phase 10)

---

## Read Before Writing Code

1. Langfuse Docs: *Self-Hosting (Docker Compose)* and *LangGraph / Python SDK Integration* (`langfuse.com/docs`)
2. OpenTelemetry Python Docs: *Getting Started*, *FastAPI Instrumentation*, *AsyncPG Instrumentation* (`opentelemetry.io/docs/languages/python`)
3. `structlog` Docs: *Getting Started* & JSON renderer (`structlog.org`)
4. `docs/explanations/what-is-observability.md` & `docs/architecture/observability.md` & `docs/features/observability-dashboard.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 19 (Sprint 18): Langfuse & OpenTelemetry Instrumentation
1. **Issue #1 — Add Langfuse Service to Docker Compose** (`feature/phase-09-langfuse-docker`)
   - Configure Langfuse container + separate Postgres database (or schema) + env keys (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`) in `.env.example`.
2. **Issue #2 — Instrument LangGraph & LLM Calls with Langfuse** (`feature/phase-09-langfuse-tracing`)
   - Attach Langfuse trace/callback handler to every `graph.ainvoke()` run (including linking resume traces back to the original investigation trace ID!).
3. **Issue #3 — Instrument FastAPI & Postgres with OpenTelemetry** (`feature/phase-09-opentelemetry`)
   - Configure `TracerProvider` and instrument FastAPI + `asyncpg` spans (exporting to console or OTLP collector cleanly).

### Week 20 (Sprint 19): Structured Logging & DB Telemetry
4. **Issue #4 — Structured Logging in FastAPI (`structlog`) & NestJS** (`feature/phase-09-structured-logging`)
   - Configure JSON log formatting with correlation/request ID (`incident_id`, `workflow_id`). Remove all bare `print()` statements in `src/` and `mcp-server/`.
5. **Issue #5 — Persist Per-Run Telemetry in `agent_runs`** (`feature/phase-09-agent-run-metrics`)
   - Measure wall-clock `latency_ms`, `token_cost`, and `model_used` on completion/failure and store in `agent_runs` table; surface summary on `GET /incidents/:id`.
6. **Issue #6 — Verify Sensitive Data Redaction in Logs & Traces** (`test/phase-09-log-redaction`)
   - Add tests/checks verifying JWT tokens, `password_hash`, `OPENAI_API_KEY`, and `X-Internal-Secret` never appear in structured logs.

---

## Engineering Specifications (Write the Code Yourself)

### Telemetry Design Rules
1. **Trace Continuity Across HITL Interrupts:** When a workflow pauses at `propose_action` and resumes minutes later via `/agent/resume/{workflow_id}`, pass the same `trace_id` (stored in `agent_runs` or `AgentState`) to Langfuse so investigation + execution appear in **one unified trace** rather than two disconnected traces.
2. **Never Let Telemetry Crash the Investigation:** If Langfuse is temporarily unreachable, catch/log telemetry exceptions cleanly — observability must degrade gracefully without breaking incident response.
3. **Log Context Discipline:** Every log event in `ai-service` and `backend` must include `event`, `timestamp`, `level`, and relevant IDs (`incident_id`, `workflow_id`, `user_id`). Never log raw credentials, full Authorization headers, or secrets.

---

## Manual Verification & Debugging Playbook

1. Run `docker compose up` and open `http://localhost:3001` (Langfuse UI).
2. Submit an incident ticket via NestJS, let the agent investigate, approve it, and let it verify recovery.
3. Open the trace in Langfuse and inspect:
   - Total duration
   - Every node span (`classify_incident`, `search_knowledge`, `call_tools`, `analyze_findings`, `draft_report`, `execute_action`, `verify_outcome`)
   - Exact prompt, response, token count, and cost per LLM call
4. Run `docker compose logs ai-service --tail=30` and `docker compose logs backend --tail=30` → confirm output is valid single-line JSON objects with `incident_id` fields.

**Common Manual-Coding Pitfalls:**
- **Forgetting `langfuse.flush()` in short-lived CLI scripts (`evaluate.py`):** Langfuse buffers events asynchronously; CLI scripts exit before flushing unless you explicitly call `langfuse.flush()`.
- **Logging secrets via request dumps:** Ensure middleware/interceptors strip `Authorization` and `X-Internal-Secret` headers before logging HTTP metadata.

---

## End-of-Phase Definition of Done

- [ ] All 6 Phase 9 issues closed and merged via PRs
- [ ] Langfuse traces show full investigation + resumed execution end-to-end
- [ ] OpenTelemetry captures FastAPI HTTP and Postgres DB spans
- [ ] Structured JSON logs replace all `print()` calls in production paths
- [ ] `agent_runs` stores accurate latency, tokens, and model metadata
- [ ] Sensitive credentials/tokens verified absent from logs
