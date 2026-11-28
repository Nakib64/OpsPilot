# Database Schema

## Overview

All data lives in a single PostgreSQL instance with the pgvector extension. The schema is divided into logical domains:

1. **Identity & Access** — users, roles, permissions
2. **Operations** — incidents, tickets, services
3. **AI Workflow** — agent runs, tool calls, checkpoints
4. **Approval** — pending and resolved approvals
5. **Audit** — immutable audit log
6. **Knowledge** — document chunks and embeddings

---

## Schema Diagram

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│    users     │────<│    incidents     │────<│   tickets    │
├──────────────┤     ├──────────────────┤     ├──────────────┤
│ id           │     │ id               │     │ id           │
│ email        │     │ title            │     │ incident_id  │
│ password_hash│     │ description      │     │ submitted_by │
│ role_id      │     │ status           │     │ content      │
│ created_at   │     │ severity         │     │ created_at   │
└──────────────┘     │ category         │     └──────────────┘
                     │ affected_service │
┌──────────────┐     │ created_by       │
│    roles     │     │ assigned_to      │
├──────────────┤     │ created_at       │
│ id           │     │ updated_at       │
│ name         │     │ resolved_at      │
│ permissions  │     └────────┬─────────┘
└──────────────┘              │
                              │
              ┌───────────────┴───────────────┐
              │                               │
┌─────────────▼──────────┐   ┌───────────────▼────────────┐
│      agent_runs        │   │        approvals           │
├────────────────────────┤   ├────────────────────────────┤
│ id                     │   │ id                         │
│ incident_id            │   │ agent_run_id               │
│ workflow_id (langgraph)│   │ incident_id                │
│ status                 │   │ proposed_action            │
│ started_at             │   │ action_params (json)       │
│ completed_at           │   │ reason                     │
│ token_cost             │   │ status (pending/approved/  │
│ latency_ms             │   │         rejected)          │
│ model_used             │   │ reviewed_by                │
└────────────────────────┘   │ reviewed_at                │
                             │ rejection_reason           │
                             │ created_at                 │
                             └────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                      audit_log                          │
├─────────────────────────────────────────────────────────┤
│ id (uuid)                                               │
│ event_type (TICKET_CREATED / AGENT_STARTED /            │
│             ACTION_PROPOSED / APPROVED / REJECTED /     │
│             ACTION_EXECUTED / INCIDENT_RESOLVED)        │
│ actor_type (USER / SYSTEM / AGENT)                      │
│ actor_id                                                │
│ incident_id                                             │
│ metadata (jsonb)   -- immutable, append-only            │
│ created_at                                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                   document_chunks                       │
├─────────────────────────────────────────────────────────┤
│ id                                                      │
│ document_id                                             │
│ content (text)                                          │
│ embedding (vector(1536))  ← pgvector                   │
│ chunk_index                                             │
│ metadata (jsonb)  -- source file, section, tags        │
│ created_at                                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                     documents                           │
├─────────────────────────────────────────────────────────┤
│ id                                                      │
│ title                                                   │
│ file_path                                               │
│ doc_type (runbook / architecture / incident / policy)  │
│ service_tags (text[])                                   │
│ created_at                                              │
│ updated_at                                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                   tool_executions                       │
├─────────────────────────────────────────────────────────┤
│ id                                                      │
│ agent_run_id                                            │
│ tool_name                                               │
│ input_params (jsonb)                                    │
│ output (jsonb)                                          │
│ executed_at                                             │
│ latency_ms                                              │
│ success                                                 │
└─────────────────────────────────────────────────────────┘
```

---

## Table Definitions (SQL)

### Identity & Access

```sql
CREATE TABLE roles (
    id          SERIAL PRIMARY KEY,
    name        VARCHAR(50) UNIQUE NOT NULL,
    permissions JSONB NOT NULL DEFAULT '{}'
);

CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email         VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    display_name  VARCHAR(100),
    role_id       INTEGER REFERENCES roles(id),
    is_active     BOOLEAN DEFAULT TRUE,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
);
```

### Incidents & Tickets

```sql
CREATE TYPE incident_status AS ENUM (
    'NEW', 'INVESTIGATING', 'AWAITING_APPROVAL',
    'ACTION_IN_PROGRESS', 'RESOLVED', 'CLOSED'
);

CREATE TYPE severity_level AS ENUM ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL');

CREATE TABLE incidents (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title            TEXT NOT NULL,
    description      TEXT,
    status           incident_status DEFAULT 'NEW',
    severity         severity_level,
    category         VARCHAR(100),
    affected_service VARCHAR(100),
    created_by       UUID REFERENCES users(id),
    assigned_to      UUID REFERENCES users(id),
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW(),
    resolved_at      TIMESTAMPTZ
);

CREATE TABLE tickets (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id UUID REFERENCES incidents(id) ON DELETE CASCADE,
    submitted_by UUID REFERENCES users(id),
    content     TEXT NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### Agent Workflow

```sql
CREATE TYPE agent_run_status AS ENUM (
    'RUNNING', 'AWAITING_APPROVAL', 'COMPLETED', 'FAILED'
);

CREATE TABLE agent_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id     UUID REFERENCES incidents(id),
    workflow_id     TEXT UNIQUE,  -- LangGraph thread_id
    status          agent_run_status DEFAULT 'RUNNING',
    report          JSONB,        -- structured investigation report
    started_at      TIMESTAMPTZ DEFAULT NOW(),
    completed_at    TIMESTAMPTZ,
    token_cost      INTEGER,      -- total tokens used
    latency_ms      INTEGER,
    model_used      VARCHAR(100)
);
```

### Approvals

```sql
CREATE TYPE approval_status AS ENUM ('PENDING', 'APPROVED', 'REJECTED');

CREATE TABLE approvals (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_run_id     UUID REFERENCES agent_runs(id),
    incident_id      UUID REFERENCES incidents(id),
    proposed_action  VARCHAR(100) NOT NULL,
    action_params    JSONB NOT NULL,
    reason           TEXT,
    status           approval_status DEFAULT 'PENDING',
    reviewed_by      UUID REFERENCES users(id),
    reviewed_at      TIMESTAMPTZ,
    rejection_reason TEXT,
    created_at       TIMESTAMPTZ DEFAULT NOW()
);
```

### Audit Log

```sql
-- Note: No UPDATE or DELETE allowed on this table (enforced by policy)
CREATE TABLE audit_log (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type   VARCHAR(100) NOT NULL,
    actor_type   VARCHAR(20) NOT NULL CHECK (actor_type IN ('USER', 'SYSTEM', 'AGENT')),
    actor_id     TEXT,
    incident_id  UUID,
    metadata     JSONB,
    created_at   TIMESTAMPTZ DEFAULT NOW()
);

-- Prevent any modification after insert
CREATE RULE no_update_audit AS ON UPDATE TO audit_log DO INSTEAD NOTHING;
CREATE RULE no_delete_audit AS ON DELETE TO audit_log DO INSTEAD NOTHING;
```

### Knowledge Base

```sql
-- Enable pgvector extension (run once)
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title        TEXT NOT NULL,
    file_path    TEXT,
    doc_type     VARCHAR(50),
    service_tags TEXT[],
    created_at   TIMESTAMPTZ DEFAULT NOW(),
    updated_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE document_chunks (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id  UUID REFERENCES documents(id) ON DELETE CASCADE,
    content      TEXT NOT NULL,
    embedding    vector(1536),  -- dimensions match your embedding model
    chunk_index  INTEGER,
    metadata     JSONB,         -- section title, page number, tags
    created_at   TIMESTAMPTZ DEFAULT NOW()
);

-- Index for fast vector similarity search
CREATE INDEX ON document_chunks USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);
```

### Tool Executions

```sql
CREATE TABLE tool_executions (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_run_id UUID REFERENCES agent_runs(id),
    tool_name    VARCHAR(100) NOT NULL,
    input_params JSONB,
    output       JSONB,
    executed_at  TIMESTAMPTZ DEFAULT NOW(),
    latency_ms   INTEGER,
    success      BOOLEAN
);
```

---

## Seed Data Structure

The following seed data must exist for development and testing:

### Roles
```
1. admin     — full access
2. engineer  — can submit tickets, approve actions
3. viewer    — read-only access to incidents and reports
```

### Documents (10–15 internal docs)
```
1. payment-api-architecture.md
2. payment-api-troubleshooting.md
3. database-connection-pool-guide.md
4. deployment-rollback-runbook.md
5. incident-response-process.md
6. auth-service-architecture.md
7. notification-service-runbook.md
8. database-maintenance-guide.md
9. on-call-checklist.md
10. post-incident-review-template.md
```

### Services (simulated)
```
1. payment-api
2. auth-service
3. notification-service
4. order-service
5. database (postgres-primary)
```
