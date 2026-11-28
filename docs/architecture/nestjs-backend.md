# Architecture: NestJS Backend

## Purpose

The NestJS backend is the **application backend** of OpsPilot. It handles everything that a conventional web application backend handles: authentication, authorization, business logic, and data persistence for the operational domain.

The NestJS backend knows nothing about LangGraph, embeddings, or LLM calls. Those live in the FastAPI AI service.

---

## Module Structure

```
backend/src/
├── main.ts                       ← App bootstrap
├── app.module.ts                 ← Root module
│
├── config/
│   └── configuration.ts          ← Environment variable access
│
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts        ← POST /auth/login, POST /auth/refresh
│   ├── auth.service.ts           ← Login, JWT signing
│   ├── jwt.strategy.ts           ← JWT verification
│   ├── jwt-auth.guard.ts
│   ├── roles.guard.ts
│   └── dto/
│       └── login.dto.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.service.ts
│   ├── entities/
│   │   └── user.entity.ts
│   └── dto/
│
├── incidents/
│   ├── incidents.module.ts
│   ├── incidents.controller.ts   ← CRUD + status transitions
│   ├── incidents.service.ts      ← Business logic
│   ├── entities/
│   │   └── incident.entity.ts
│   └── dto/
│       ├── create-incident.dto.ts
│       └── update-incident.dto.ts
│
├── approvals/
│   ├── approvals.module.ts
│   ├── approvals.controller.ts   ← GET pending, POST decide
│   ├── approvals.service.ts
│   └── entities/
│       └── approval.entity.ts
│
├── audit/
│   ├── audit.module.ts
│   └── audit.service.ts          ← Write-only audit log service
│
├── ai-service/
│   └── ai-service.client.ts      ← HTTP client to FastAPI
│
└── internal/
    └── internal.controller.ts    ← Endpoints for FastAPI callbacks
```

---

## Key Design Decisions

1. **TypeORM for database access** — Integrates naturally with NestJS
2. **Class-validator for all DTOs** — Never trust raw input
3. **Global exception filter** — Consistent error response format
4. **Audit service is injected everywhere** — Every significant action logs itself
5. **Internal controller** — Dedicated controller for FastAPI→NestJS callbacks, protected by internal secret guard

---

## API Contract Summary

See `docs/features/incident-management.md` for full endpoint list.

Key principles:
- Every endpoint requires authentication (except `/auth/login`)
- Status transitions are validated (cannot go from RESOLVED to INVESTIGATING)
- Role guards are applied at the method level, not controller level
- All responses use consistent envelope format: `{data: ..., meta: ...}`
