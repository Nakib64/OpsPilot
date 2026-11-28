# Integration Testing Guide

## Purpose

Integration tests verify that components actually work together across boundaries: HTTP controllers → guards → validation pipes → PostgreSQL/pgvector → internal HTTP callbacks between NestJS and FastAPI.

---

## Test Database Isolation Rule

> **Never run integration tests against your development database.**

Always spin up an isolated test database (e.g. `opspilot_test` on a separate Postgres database or test container) that is migrated fresh and wiped between test suites.

---

## 1. NestJS Integration Tests (`backend/test/*.e2e-spec.ts`)

Tooling: **Jest + Supertest + real Test PostgreSQL**.

### Key Scenarios to Test

| Suite | Scenarios |
|---|---|
| **Auth & RBAC** | `POST /auth/login` returns JWT; wrong password returns 401; unauthenticated `GET /incidents` returns 401; `viewer` cannot `POST /incidents` or `POST /incidents/:id/close` (403) |
| **Incidents CRUD** | `POST /incidents` creates incident + initial ticket; `GET /incidents/:id` returns full detail; invalid payload returns 400; invalid status transition returns 400 |
| **Approvals & Security** | `POST /approvals/:id/decide` works for `engineer` (200); fails for `viewer` (403); fails for service-to-service token (403); fails if already decided (400); writes `ACTION_APPROVED` / `ACTION_REJECTED` to `audit_log` |
| **Audit Log Immutability** | Attempting SQL `UPDATE` or `DELETE` on `audit_log` leaves existing rows unchanged |
| **Internal Secret Guard** | `POST /internal/approvals` without `X-Internal-Secret` returns 401/403; with valid secret returns 201 |

### Run Command
```bash
cd backend
npm run test:e2e
```

---

## 2. FastAPI + PostgreSQL Integration Tests (`ai-service/tests/integration/`)

Tooling: **pytest + pytest-asyncio + httpx (`AsyncClient`) + Test PostgreSQL with pgvector**.

### Key Scenarios to Test

| Suite | Scenarios |
|---|---|
| **Health & Startup** | `GET /health` returns 200 `{status: "ok"}` |
| **RAG & pgvector** | Insert known chunks with synthetic/test embeddings → `POST /knowledge/search` returns expected top chunks ordered by cosine similarity and filters below `min_score` |
| **LangGraph Checkpointing** | Start workflow with mocked LLM/tools → inspect PostgreSQL checkpoint tables → rebuild graph instance → verify state resumes from saved `thread_id` |
| **HITL Interrupt & Execution Gate** | `propose_action` pauses at interrupt; calling `execute_action` while NestJS approval mock returns `PENDING` raises `SecurityError` (403); calling after `APPROVED` with `reviewed_by` executes restricted worker |
| **MCP Server Integration** | Real stdio connection from FastAPI MCP client to `mcp-server/server.py` against running `simulated_services.py` returns structured JSON and logs row in `tool_executions` |

### Run Command
```bash
cd ai-service
pytest tests/integration -v
```

---

## 3. Cross-Service End-to-End Smoke Test (Phase 7 & Phase 12)

With `docker compose up` running all containers:
1. Login via NestJS `POST /auth/login` as engineer → get JWT
2. Submit ticket via NestJS `POST /incidents`
3. Verify NestJS triggered FastAPI `POST /agent/investigate`
4. Wait until incident reaches `AWAITING_APPROVAL`
5. Inspect report via `GET /incidents/:id/report`
6. Approve via `POST /approvals/:id/decide`
7. Verify incident transitions to `ACTION_IN_PROGRESS` → `RESOLVED`
8. Inspect `GET /incidents/:id/audit` and verify the full timeline of events exists
