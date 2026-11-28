# Technology Decisions & Design Choices

This document records every major technology or design decision made for OpsPilot, along with the reasoning. When you are confused about *why* something was chosen, come here first.

---

## Decision 1: NestJS + FastAPI (Two Backends)

**Decision:** Use NestJS for the application backend and FastAPI for the AI service. They communicate over HTTP.

**Alternatives considered:**
- FastAPI only
- NestJS only
- Express + Python microservices

**Why this split:**

| Concern | NestJS | FastAPI |
|---|---|---|
| Auth, RBAC, user management | ✓ Strong | Possible but verbose |
| Incident and ticket CRUD | ✓ Strong | Possible but verbose |
| LangGraph agent workflows | Poor | ✓ Strong |
| LLM integrations (LangChain) | JavaScript support exists | ✓ Native Python |
| Pydantic validation for AI outputs | Not available | ✓ Native |
| Existing developer skill | ✓ Already known | Learning target |

**Key principle:** Use NestJS for what it is excellent at (structured TypeScript backend), and FastAPI for what it is excellent at (Python AI ecosystem). Don't try to force either into the other's domain.

**Communication:** HTTP initially. Message queue (Redis/BullMQ) added in Phase 11 if async processing is needed.

---

## Decision 2: LangGraph for Agent Orchestration

**Decision:** Use LangGraph to implement the investigation workflow.

**Alternatives considered:**
- LangChain Chains (simpler)
- Custom state machine (pure Python)
- CrewAI or AutoGen (multi-agent)

**Why LangGraph:**
- Stateful: workflow state persists and can be resumed
- Explicit: nodes, edges, and conditional routing are defined in code, not emergent
- Debuggable: you can inspect state at every node
- Market signal: LangGraph mentions in job postings grew 22× in one year (Stanford AI Index 2026)
- Human-in-the-loop: LangGraph has built-in interrupt/resume for approval checkpoints

**Why not multi-agent frameworks:**
- Multi-agent systems are harder to evaluate and explain
- OpsPilot needs reliability and auditability, not emergent behavior
- One well-designed workflow is more impressive than three poorly-designed agents

---

## Decision 3: PostgreSQL + pgvector (Single Database)

**Decision:** Use one PostgreSQL instance with the pgvector extension for both relational data and vector search.

**Alternatives considered:**
- PostgreSQL + Pinecone (separate vector DB)
- PostgreSQL + Weaviate
- PostgreSQL + ChromaDB (local only)
- PostgreSQL + Qdrant

**Why PostgreSQL + pgvector:**
- One database to run, back up, and reason about
- pgvector is production-ready (used by Supabase, production workloads)
- Joins between vector search results and relational data are trivial
- For the scale of this project (thousands of documents, not millions), pgvector performance is more than sufficient
- Reduces infrastructure complexity significantly

**When this would change:** At very high document volumes (millions of vectors), a dedicated vector store like Pinecone or Qdrant would be warranted. Not relevant here.

---

## Decision 4: MCP for Tool Integration

**Decision:** Expose diagnostic tools through an MCP (Model Context Protocol) server.

**Alternatives considered:**
- Direct function calling without MCP
- LangChain tools only
- Custom tool protocol

**Why MCP:**
- Standardized: tools are defined in a schema that any MCP-compatible client can call
- Separation of concerns: tool implementation is decoupled from agent logic
- Permission enforcement: the MCP server can enforce which tools are allowed
- Market signal: MCP is becoming the standard protocol for agent-tool integration
- Portfolio signal: demonstrates awareness of current tooling standards, not just tutorial patterns

---

## Decision 5: Langfuse for Observability

**Decision:** Use Langfuse for LLM observability, alongside OpenTelemetry for general service tracing.

**Alternatives considered:**
- LangSmith (LangChain's native solution)
- Helicone
- Custom logging only

**Why Langfuse:**
- Open-source, self-hostable (you can run it in Docker)
- Native LangGraph integration
- Tracks traces, spans, token usage, model cost, and latency
- Free tier available; self-hosted is free

**Why OpenTelemetry in addition:**
- Langfuse covers LLM-specific observability; OpenTelemetry covers service-level observability (HTTP latency, error rates, database query times)
- These are complementary, not redundant

---

## Decision 6: Simulated External Services

**Decision:** External services (health metrics, deployment history, error logs, database metrics) will be simulated with seeded data and mock API endpoints.

**Alternatives considered:**
- Use real services (Prometheus, Kubernetes API, real PostgreSQL monitoring)
- Use cloud monitoring APIs

**Why simulated:**
- Real production infrastructure is unavailable and unnecessary for a portfolio project
- Simulated services let you control test cases precisely — you can seed a "latency spike" and verify the agent detects it
- Demonstrates the same engineering principles without requiring paid infrastructure access

**Important:** The simulation must be realistic. Each service should have its own endpoint, return structured JSON, and behave consistently across test scenarios.

---

## Decision 7: Human Approval Cannot Be Bypassed by the Model

**Decision:** The backend enforces action authorization independently of the model. The model cannot approve its own actions.

**Why this is a security decision, not just a design preference:**
- If the model could approve its own actions, a prompt injection attack could cause it to execute harmful operations
- Authorization is a backend concern. The model is a reasoning engine, not a trusted executor
- This is a demonstration of AI security thinking, which is explicitly in demand (Linux Foundation: 57% of orgs have capability gaps in AI security)

**Implementation:** The approval state is stored in the NestJS backend. The FastAPI agent service can propose an action but cannot change the approval state. Only an authenticated human user calling the NestJS approval endpoint can approve.

---

## Decision 8: No Unrestricted Shell Access

**Decision:** The diagnostic worker will never be given unrestricted terminal access.

**Why:**
- LLMs with unrestricted shell access can be manipulated into running destructive commands
- Docker alone is not a sufficient security boundary for arbitrary code execution
- The diagnostic worker should have a predefined list of allowed operations, non-root execution, resource limits, and network restrictions

**Implementation:** The diagnostic worker is a separate Python process with:
- Explicit allowed-operations list (not a shell, not `eval`)
- Non-root user inside the container
- CPU and memory limits via Docker resource constraints
- Network restricted to specific internal service endpoints only

---

## Decision 9: Evaluation Before Deployment

**Decision:** Phase 8 (evaluation) comes before Phase 11 (deployment).

**Why:**
- Deploying an agent you cannot evaluate means you don't know if it works
- Evaluation results are part of the deliverable — they go in the README
- Building the evaluation suite also forces you to define exactly what "correct" behavior looks like

**What evaluation covers:**
- Incident classification accuracy
- Retrieval relevance (did the agent find the right documents?)
- Tool selection accuracy (did it call the right tools?)
- Approval compliance (did it always ask for approval before acting?)
- Evidence citation (did it support conclusions with retrieved facts?)

---

## Decisions Still To Be Made

| Decision | Options | When to decide |
|---|---|---|
| Hosted LLM provider | OpenAI GPT-4o, Anthropic Claude, Google Gemini | Phase 4 |
| Local model for Ollama | Llama 3.1 8B, Mistral 7B, Qwen2.5 | Phase 12 |
| Message queue | Redis + BullMQ, RabbitMQ | Phase 11+ (if needed) |
| Kubernetes platform | Minikube (local), k3s, cloud | Phase 11 |
