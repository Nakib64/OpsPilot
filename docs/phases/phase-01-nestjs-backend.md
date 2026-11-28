# Phase 1: NestJS Backend Foundation

**Duration:** Weeks 2–3 (10 working days)  
**GitHub Milestone:** `Phase 1 — NestJS Backend`  
**Release Tag on Completion:** `v0.1.0`  
**Label:** `phase-01`  
**Goal:** Build the conventional application backend in NestJS with PostgreSQL persistence, bcrypt + JWT authentication, Role-Based Access Control (RBAC), and Incident CRUD endpoints — writing every line manually.

---

## Scope & Boundaries

**In this phase:**
- NestJS TypeScript project scaffolded cleanly in `backend/`
- PostgreSQL connection via TypeORM + TypeORM migrations (NO `synchronize: true` in production/real workflow)
- `roles`, `users`, `incidents`, and `tickets` tables
- User registration / seeding and `POST /auth/login` returning signed JWTs
- `JwtAuthGuard` and `RolesGuard` protecting routes (`viewer`, `engineer`, `admin`)
- Incident CRUD + status transition validation
- NestJS container added to `docker-compose.yml` + Jest unit/e2e tests running in CI

**Explicitly NOT in this phase:**
- No FastAPI code yet (that is Phase 2)
- No AI, LLM calls, RAG, or LangGraph yet
- No frontend UI yet (test everything with `curl`, Insomnia/Postman, and Jest/Supertest)

---

## Read Before Writing Code

Spend the first day of Week 2 reading official documentation thoroughly:
1. NestJS Docs: *First Steps*, *Controllers*, *Providers*, *Modules*, *Guards* (`docs.nestjs.com`)
2. NestJS Docs: *Security → Authentication* and *Authorization*
3. NestJS Docs: *Validation* (`ValidationPipe`, `class-validator`, `class-transformer`)
4. TypeORM Docs: *Entities*, *Relations*, and *Migrations*
5. `docs/architecture/database-schema.md` (Identity & Access + Incidents & Tickets sections)
6. `docs/architecture/nestjs-backend.md` & `docs/features/rbac-auth.md` & `docs/features/incident-management.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 2 (Sprint 1): Scaffolding, Database & Authentication
1. **Issue #1 — Scaffold NestJS & Config** (`feature/phase-01-nestjs-scaffold`)
   - Generate NestJS app in `backend/`, configure `@nestjs/config` with env validation, enable global `ValidationPipe`.
2. **Issue #2 — Database & Migrations for Users/Roles** (`feature/phase-01-users-roles-db`)
   - Configure TypeORM (`synchronize: false`), write `Role` and `User` entities, generate and run migration, add seed script for 3 roles (`admin`, `engineer`, `viewer`) + test users.
3. **Issue #3 — Auth Module & JWT Login** (`feature/phase-01-jwt-auth`)
   - Implement password hashing with `bcryptjs` (cost factor 12), `POST /auth/login`, `JwtStrategy`, and `JwtAuthGuard`.
4. **Issue #4 — Role-Based Access Control Guard** (`feature/phase-01-rbac-guard`)
   - Implement `@Roles(...)` custom decorator and `RolesGuard`, plus unit tests proving `viewer` is rejected where `engineer`/`admin` is required.

### Week 3 (Sprint 2): Incidents Module, Docker & E2E Tests
5. **Issue #5 — Incidents & Tickets Entities + Migration** (`feature/phase-01-incidents-db`)
   - Implement `Incident` and `Ticket` entities matching `docs/architecture/database-schema.md` and run TypeORM migration.
6. **Issue #6 — Incidents CRUD + Transition Rules** (`feature/phase-01-incidents-api`)
   - Implement `POST /incidents`, `GET /incidents` (with query filters), `GET /incidents/:id`, `PATCH /incidents/:id`, `POST /incidents/:id/close`. Enforce valid status transitions in service logic.
7. **Issue #7 — Dockerize NestJS & Wire CI** (`feature/phase-01-docker-ci`)
   - Add `backend/Dockerfile` (dev target) and add `backend` service to `docker-compose.yml`. Ensure GitHub Actions `test-backend` job runs lint + tests.
8. **Issue #8 — NestJS E2E Integration Tests** (`test/phase-01-auth-incidents-e2e`)
   - Write Supertest e2e tests covering login, 401 unauthenticated, 403 viewer restrictions, 400 invalid DTOs, and incident lifecycle.

---

## Engineering Specifications (Write the Code Yourself)

### Module & File Layout to Build
```
backend/src/
├── main.ts                       # Global ValidationPipe (whitelist: true, forbidNonWhitelisted: true)
├── app.module.ts
├── config/                       # Env validation schema
├── database/
│   ├── data-source.ts            # TypeORM CLI DataSource for migrations
│   ├── migrations/
│   └── seeds/                    # Seed roles & dev users
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── jwt.strategy.ts
│   ├── decorators/roles.decorator.ts
│   ├── guards/jwt-auth.guard.ts
│   ├── guards/roles.guard.ts
│   └── dto/login.dto.ts
├── users/
│   ├── users.module.ts
│   ├── users.service.ts
│   └── entities/
│       ├── role.entity.ts
│       └── user.entity.ts
└── incidents/
    ├── incidents.module.ts
    ├── incidents.controller.ts
    ├── incidents.service.ts
    ├── entities/
    │   ├── incident.entity.ts
    │   └── ticket.entity.ts
    └── dto/
        ├── create-incident.dto.ts
        ├── update-incident.dto.ts
        └── filter-incidents.dto.ts
```

### API Contract You Must Implement

| Method | Endpoint | Roles Allowed | Request / Query | Expected Status Codes |
|---|---|---|---|---|
| `POST` | `/auth/login` | Public | `{ email, password }` | `200` `{ access_token }`, `401` invalid |
| `GET` | `/auth/me` | Any authenticated | — | `200` user profile (no `password_hash`!) |
| `POST` | `/incidents` | `engineer`, `admin` | `{ title, description, severity?, affectedService? }` | `201` created incident + ticket, `400` invalid, `403` viewer |
| `GET` | `/incidents` | `viewer`, `engineer`, `admin` | `?status=&severity=&service=` | `200` array + pagination metadata |
| `GET` | `/incidents/:id` | `viewer`, `engineer`, `admin` | UUID param (`ParseUUIDPipe`) | `200` incident + tickets, `400` bad UUID, `404` missing |
| `PATCH` | `/incidents/:id` | `engineer`, `admin` | `{ title?, severity?, assignedTo? }` | `200` updated, `403` viewer |
| `POST` | `/incidents/:id/close` | `engineer`, `admin` | `{ reason? }` | `200` status=`CLOSED`, `400` invalid transition |

### Design Logic to Implement Manually
1. **Never return `passwordHash`** from any endpoint. Use `@Exclude()` or explicit response mapping / column `select: false`.
2. **Atomic Incident + Ticket creation:** When `POST /incidents` runs, wrap creating the `Incident` (`status = 'NEW'`) and the initial `Ticket` (`content = dto.description`) inside a TypeORM database transaction (`DataSource.transaction`). If either fails, both roll back.
3. **Explicit State Machine:** Implement a `VALID_TRANSITIONS` map in `incidents.service.ts` (see `docs/features/incident-management.md`). Reject invalid jumps (like `CLOSED -> INVESTIGATING`) with `BadRequestException`.
4. **Edge cases to handle yourself:**
   - What if `POST /auth/login` receives a nonexistent email vs wrong password? Return the *exact same* `401 Invalid credentials` message (never leak which emails exist).
   - What if `:id` is `"abc"` instead of a UUID? Use NestJS `ParseUUIDPipe` so PostgreSQL doesn't throw a 500 driver error.

---

## Manual Verification & Debugging Playbook

After running migrations and seed script:
1. Hit `GET /incidents` without a token → verify `401 Unauthorized`.
2. `POST /auth/login` as `viewer@opspilot.local` → save token → try `POST /incidents` → verify `403 Forbidden`.
3. `POST /auth/login` as `engineer@opspilot.local` → save token → `POST /incidents` with a 5-char title → verify `400 Bad Request` validation error.
4. `POST /incidents` with valid body → verify `201 Created` and check `psql` that rows exist in BOTH `incidents` and `tickets`.
5. Run `npm run lint && npm test && npm run test:e2e`.

**Common Manual-Coding Pitfalls:**
- TypeORM CLI not finding entities: verify `data-source.ts` points to `.ts`/`.js` globs correctly and loads `.env`.
- Circular dependency or `JwtModule` secret undefined at boot: register `JwtModule.registerAsync` using `ConfigService`.
- `ValidationPipe` silently allowing extra fields: enable `whitelist: true` and `forbidNonWhitelisted: true` in `main.ts`.

---

## End-of-Phase Definition of Done & Release

- [ ] All 8 Phase 1 issues implemented on feature branches, self-reviewed, CI green, and squash-merged to `main`
- [ ] `docker compose up` starts `postgres` and `backend` cleanly
- [ ] All unit tests and Supertest e2e tests pass locally and in GitHub Actions
- [ ] You can explain NestJS DI, Guards, Pipes, JWT signing/verification, and TypeORM migrations without notes
- [ ] Update `CHANGELOG.md` under `[0.1.0]` and create GitHub Release / tag `v0.1.0`
