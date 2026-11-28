# Phase 2: FastAPI Foundation + PostgreSQL

**Duration:** Weeks 4–5 (10 working days)  
**GitHub Milestone:** `Phase 2 — FastAPI Foundation`  
**Release Tag on Completion:** `v0.2.0`  
**Label:** `phase-02`  
**Goal:** Build the Python FastAPI AI service skeleton, wire async SQLAlchemy + Alembic migrations (including enabling `pgvector` and creating the knowledge/agent tables), and establish authenticated HTTP communication between NestJS and FastAPI.

---

## Scope & Boundaries

**In this phase:**
- Python virtual environment, clean `ai-service/` layout, `pydantic-settings` config, and `/health` endpoint
- Async SQLAlchemy 2.0 engine + `asyncpg` session dependency
- Alembic async migration setup (`alembic init -t async alembic`)
- Migrations for `documents`, `document_chunks` (with `pgvector` extension + `vector(1536)` + IVFFlat index), `agent_runs`, `tool_executions`, `approvals`, and `audit_log` (with immutability rules)
- Bidirectional HTTP clients (`NestJS <-> FastAPI`) secured by `X-Internal-Secret`
- `ai-service` added to `docker-compose.yml` and pytest running in CI

**Explicitly NOT in this phase:**
- No document chunking/embedding calls yet (that is Phase 3)
- No LLM calls or LangGraph yet (Phases 4–5)

---

## Read Before Writing Code

1. FastAPI Official Tutorial: *First Steps*, *Dependencies*, *Lifespan Events*, *Testing* (`fastapi.tiangolo.com`)
2. Pydantic v2 Docs: *Models* and `pydantic-settings`
3. SQLAlchemy 2.0 Docs: *Asynchronous I/O (asyncio)* (`docs.sqlalchemy.org`)
4. Alembic Docs: *Using Asyncio with Alembic*
5. `pgvector-python` README: SQLAlchemy integration (`Vector(1536)`)
6. `docs/architecture/database-schema.md` and `docs/architecture/fastapi-service.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 4 (Sprint 3): FastAPI Core, Async DB & Migrations
1. **Issue #1 — Scaffold FastAPI Service** (`feature/phase-02-fastapi-scaffold`)
   - Set up `venv`, pinned `requirements.txt`, `src/config.py`, `src/main.py` with lifespan handler, and `GET /health`.
2. **Issue #2 — Async SQLAlchemy & Session Dependency** (`feature/phase-02-async-sqlalchemy`)
   - Configure `create_async_engine`, `async_sessionmaker`, and `get_db()` generator dependency; update `/health` to verify DB connectivity (`SELECT 1`).
3. **Issue #3 — Alembic Async Setup & pgvector Migration** (`feature/phase-02-alembic-pgvector`)
   - Initialize async Alembic, define SQLAlchemy models for `documents` and `document_chunks`, run migration enabling `CREATE EXTENSION IF NOT EXISTS vector` and creating IVFFlat index.
4. **Issue #4 — Remaining AI & Audit Tables Migration** (`feature/phase-02-ai-tables-migration`)
   - Add migrations for `agent_runs`, `approvals`, `tool_executions`, and `audit_log` (including `no_update_audit` and `no_delete_audit` PostgreSQL rules).

### Week 5 (Sprint 4): Service-to-Service HTTP & Docker/CI
5. **Issue #5 — Internal Auth Guard in NestJS & FastAPI** (`feature/phase-02-internal-auth`)
   - Implement `InternalSecretGuard` in NestJS and a FastAPI dependency verifying `X-Internal-Secret` using constant-time comparison (`hmac.compare_digest`).
6. **Issue #6 — NestJS <-> FastAPI HTTP Clients** (`feature/phase-02-service-clients`)
   - Build typed HTTP client in NestJS (`axios`/`HttpModule`) to call FastAPI, and `httpx.AsyncClient` wrapper in FastAPI (`src/clients/nestjs_client.py`) to call NestJS `/internal/*` health/ping endpoints.
7. **Issue #7 — Add `ai-service` to Docker Compose & CI** (`feature/phase-02-docker-ci`)
   - Write `ai-service/Dockerfile`, add service to `docker-compose.yml`, wire `pytest` in `.github/workflows/ci.yml`.
8. **Issue #8 — FastAPI Integration Tests** (`test/phase-02-db-interservice-tests`)
   - Test `/health`, DB connection, `audit_log` update/delete immutability rule, and internal secret rejection (401/403).

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
ai-service/
├── Dockerfile
├── requirements.txt
├── alembic.ini
├── alembic/
│   ├── env.py
│   └── versions/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── dependencies.py           # verify_internal_secret, get_db
│   ├── models/                   # SQLAlchemy ORM models
│   ├── clients/
│   │   └── nestjs_client.py
│   └── routers/
│       └── health.py
└── tests/
    ├── conftest.py
    └── integration/
```

### Contracts & Invariants to Implement Manually
1. **Constant-Time Secret Comparison:** Never use `==` for secrets; use `hmac.compare_digest(header_secret, settings.internal_service_secret)` in Python and `crypto.timingSafeEqual` in NestJS.
2. **Async Pool Hygiene:** Close the SQLAlchemy engine cleanly inside FastAPI's `lifespan` shutdown block (`await engine.dispose()`).
3. **Database URL Normalization:** NestJS/psql uses `postgresql://...`, while Python async SQLAlchemy requires `postgresql+asyncpg://...`. Handle this explicitly in `config.py` or a dedicated `AI_DATABASE_URL` env var documented in `.env.example`.
4. **Audit Log Rule Test:** Write an integration test that inserts a row into `audit_log`, runs an `UPDATE` and `DELETE` against it in PostgreSQL, and asserts the original row remains completely intact.

---

## Manual Verification & Debugging Playbook

1. Run `docker compose up --build` → all 3 containers (`postgres`, `backend`, `ai-service`) start cleanly.
2. Visit `http://localhost:8000/docs` → FastAPI Swagger UI loads and `GET /health` returns `{"status": "ok", "database": "connected"}`.
3. Inspect Postgres tables via `psql` (`\dt`, `\dx` to verify `vector` extension is installed, `\d document_chunks` to confirm `vector(1536)` and index).
4. Call a NestJS endpoint that pings FastAPI over the Docker service name (`http://ai-service:8000/health`) and verify it fails without `X-Internal-Secret` and succeeds with it.

**Common Manual-Coding Pitfalls:**
- `alembic revision --autogenerate` produces an empty migration: verify `target_metadata = Base.metadata` in `alembic/env.py` AND that all model files are imported before `target_metadata` is inspected.
- `asyncpg` failing on `Vector` type: register/import `pgvector.sqlalchemy.Vector` in your SQLAlchemy models and ensure `CREATE EXTENSION vector` runs in an earlier migration or before creating the table.
- Using `localhost` inside Docker Compose: inside containers, `localhost` refers to the container itself — always use Docker service names (`postgres`, `backend`, `ai-service`).

---

## End-of-Phase Definition of Done & Release

- [ ] All 8 Phase 2 issues implemented on branches, self-reviewed, CI green, and merged to `main`
- [ ] `ai-service` runs inside Docker Compose and communicates securely with both `postgres` and `backend`
- [ ] `pgvector` and all core tables exist via versioned Alembic migrations
- [ ] All NestJS & pytest tests pass locally and on GitHub Actions
- [ ] You can explain Python `async`/`await`, connection pools, Alembic migrations, and constant-time secret verification
- [ ] Update `CHANGELOG.md` under `[0.2.0]` and tag `v0.2.0`
