# System Architecture Overview

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER BROWSER                             │
│                   Next.js Frontend (TypeScript)                 │
│          Incidents │ Approvals │ Reports │ Audit Log            │
└─────────────────────────┬───────────────────────────────────────┘
                          │ HTTPS
┌─────────────────────────▼───────────────────────────────────────┐
│                  NestJS Application Backend                      │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │    Auth &   │  │   Incidents  │  │  Approval Workflow    │  │
│  │    RBAC     │  │   & Tickets  │  │  & Action Records     │  │
│  └─────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 PostgreSQL Database                      │   │
│  │   users │ roles │ incidents │ approvals │ audit_log     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────────┘
                          │ Internal HTTP
┌─────────────────────────▼───────────────────────────────────────┐
│                   FastAPI AI Service                             │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                LangGraph Agent Engine                   │   │
│  │                                                         │   │
│  │  classify → search_knowledge → call_tools → analyze    │   │
│  │       → draft_report → [APPROVAL CHECKPOINT]           │   │
│  │       → execute_action → verify → update_incident      │   │
│  │                                                         │   │
│  └───────────┬──────────────┬──────────────────────────────┘   │
│              │              │                                   │
│  ┌───────────▼──┐  ┌────────▼──────────────┐                  │
│  │  RAG System  │  │   MCP Tool Client      │                  │
│  │              │  │                        │                  │
│  │  Embeddings  │  │  → health_check        │                  │
│  │  pgvector    │  │  → deployment_history  │                  │
│  │  Retrieval   │  │  → error_logs          │                  │
│  └──────────────┘  │  → db_metrics          │                  │
│                    │  → incident_history    │                  │
│                    └────────────────────────┘                  │
│                                │                               │
│  ┌─────────────────────────────▼──────────────────────────┐   │
│  │              LLM Provider (Hosted or Local)             │   │
│  │   GPT-4o / Claude / Gemini  ←→  Ollama (local)        │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                  MCP Diagnostic Server                           │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Simulated  │  │  Deployment  │  │   Error Log          │  │
│  │  Service    │  │  History API │  │   & DB Metrics API   │  │
│  │  Health API │  │              │  │                      │  │
│  └─────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │       Restricted Diagnostic Worker (sandboxed)          │   │
│  │   non-root │ resource limits │ network restricted       │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘

════════════════════ OBSERVABILITY LAYER ═══════════════════════════
│  Langfuse (LLM traces)  │  OpenTelemetry (service spans)        │
│  Structured Logging     │  Metrics Dashboard                    │
════════════════════════════════════════════════════════════════════
```

---

## Service Inventory

| Service | Technology | Port | Purpose |
|---|---|---|---|
| Frontend | Next.js / TypeScript | 3000 | User interface |
| App Backend | NestJS / TypeScript | 4000 | Auth, CRUD, approvals |
| AI Service | FastAPI / Python | 8000 | Agent, RAG, LLM |
| MCP Server | Python | 8001 | Diagnostic tools |
| PostgreSQL | PostgreSQL 16 | 5432 | All relational + vector data |
| Langfuse | Docker image | 3001 | LLM observability |
| Ollama | Docker image | 11434 | Local model inference |

---

## Data Flow: Incident Investigation

```
1. User submits ticket → NestJS creates incident record (status: NEW)

2. NestJS calls FastAPI → POST /agent/investigate {incident_id}

3. FastAPI starts LangGraph workflow:
   a. classify_incident   → LLM call → structured classification
   b. search_knowledge    → pgvector query → top-5 relevant docs
   c. call_tools          → MCP tool calls → diagnostic data
   d. analyze_findings    → LLM call → hypothesis formation
   e. draft_report        → LLM call → structured report
   f. propose_action      → structured action proposal
   g. INTERRUPT           → workflow pauses, writes pending approval
                           → notifies NestJS via webhook

4. NestJS receives webhook → creates approval record → notifies frontend

5. User sees approval UI → clicks Approve

6. NestJS marks approval → calls FastAPI → POST /agent/resume {workflow_id}

7. FastAPI resumes LangGraph:
   h. execute_action      → calls restricted diagnostic worker
   i. verify_outcome      → polls service health
   j. update_incident     → writes final status and outcome

8. NestJS receives completion webhook → updates incident status
   → writes audit log entry
```

---

## Security Boundaries

```
┌──────────────────────────────────────────────────────────┐
│                    TRUST BOUNDARIES                      │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │               TRUSTED ZONE                         │ │
│  │  NestJS Backend controls:                          │ │
│  │  - Authentication (who the user is)                │ │
│  │  - Authorization (what the user can do)            │ │
│  │  - Approval state (only humans can approve)        │ │
│  │  - Audit log (agent cannot modify)                 │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │               SEMI-TRUSTED ZONE                    │ │
│  │  FastAPI AI Service:                               │ │
│  │  - Can call LLM and interpret results              │ │
│  │  - Can call MCP tools (within permitted scope)     │ │
│  │  - Can propose actions (cannot approve them)       │ │
│  │  - Cannot write to audit log directly              │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │               SANDBOXED ZONE                       │ │
│  │  Diagnostic Worker:                                │ │
│  │  - Non-root user                                   │ │
│  │  - CPU + memory limits                             │ │
│  │  - Network restricted to known service endpoints   │ │
│  │  - Explicit allowed-operations list                │ │
│  │  - No shell access                                 │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

## Why Two Backends?

See `docs/planning/decisions.md` — Decision 1 for the full reasoning.

Short answer:
- **NestJS** handles everything that conventional application backends handle: auth, CRUD, business logic, approval workflows.
- **FastAPI** handles everything in the Python/AI ecosystem: LangGraph, LLM calls, RAG, MCP.

They communicate over HTTP. The NestJS backend is the **authority** on who is allowed to do what. The FastAPI service is the **intelligence** that reasons about the problem.

---

## Component Responsibilities

### Next.js Frontend
- Display incident list and detail views
- Ticket submission form
- Investigation report rendering (structured, not just text)
- Approval interface (Approve / Reject with reason)
- Audit log view

### NestJS Backend
- JWT authentication (login, refresh, logout)
- Role-based access control (admin, engineer, viewer)
- Incident and ticket lifecycle management
- Approval workflow state machine
- Webhook receiver from FastAPI
- Audit log writer
- API gateway for frontend

### FastAPI AI Service
- LangGraph agent lifecycle management
- Document ingestion and embedding pipeline
- Vector search endpoint
- LLM call orchestration
- MCP client integration
- Workflow state persistence
- Webhook sender to NestJS

### MCP Diagnostic Server
- Tool definitions (schema, permissions)
- Simulated service data responses
- Tool execution logging
- Permission enforcement per tool

### PostgreSQL + pgvector
- All relational data (users, incidents, approvals, audit)
- Document chunks and embeddings (vector search)
- LangGraph checkpoint storage
- Incident test cases for evaluation
