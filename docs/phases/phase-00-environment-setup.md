# Phase 0: Environment & Company Workflow Setup

**Duration:** Week 1 (Days 1–5)  
**GitHub Milestone:** `Phase 0 — Environment Setup`  
**Label:** `phase-00`  
**Goal:** Establish your local dev environment, GitHub Flow protection rules, issue/PR templates, CI skeleton, and clean monorepo skeleton before writing a single line of application logic.

---

## Scope & Boundaries

**In this phase:**
- Local toolchain installation & verification (Node.js LTS, Python 3.11+, Docker Desktop, Git, VS Code)
- Public GitHub repository with protected `main` branch
- Issue templates, PR template, labels, and all 13 phase milestones
- Empty monorepo directories, `.gitignore`, `.env.example`, and PostgreSQL-only `docker-compose.yml`
- CI pipeline skeleton (`.github/workflows/ci.yml`)
- Initial `Phase 1` GitHub Issues created with acceptance criteria

**Explicitly NOT in this phase:**
- No NestJS code, no FastAPI code, no database tables yet.

---

## Read Before Working

1. `docs/planning/working-structure.md` (entire document — internalize the branching, commit, PR, and sprint rhythm)
2. `docs/planning/github-setup.md` (follow every step)
3. `docs/planning/roadmap.md` (understand the 120-day pacing)
4. Official Git docs: Pro Git Ch. 3 (Branching & Merging)

---

## Company Workflow: Week 1 Issues

Create Milestone **`Phase 0 — Environment Setup`** and open these issues before touching files:

| # | Issue Title | Branch Name | Commit Prefix |
|---|---|---|---|
| 1 | Configure local toolchain and Git identity | *(local setup — no PR)* | — |
| 2 | Set up GitHub branch protection, labels, milestones, and templates | `chore/phase-00-github-templates` | `chore(init): ...` |
| 3 | Add comprehensive `.gitignore`, `.env.example`, and monorepo folders | `chore/phase-00-repo-skeleton` | `chore(structure): ...` |
| 4 | Add base `docker-compose.yml` with `pgvector/pgvector:pg16` | `chore/phase-00-postgres-compose` | `chore(infra): ...` |
| 5 | Add GitHub Actions CI skeleton workflow | `ci/phase-00-ci-skeleton` | `ci: ...` |
| 6 | Create all `Phase 1` GitHub Issues with acceptance criteria | *(GitHub UI — no PR)* | — |

---

## Technical Specification

### Monorepo Directory Skeleton to Create

```
opspilot/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature.md
│   │   └── bug.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       └── ci.yml
├── docs/                        (already exists)
├── frontend/                    (placeholder `.gitkeep`)
├── backend/                     (placeholder `.gitkeep`)
├── ai-service/                  (placeholder `.gitkeep`)
├── mcp-server/                  (placeholder `.gitkeep`)
├── evaluation/                  (placeholder `.gitkeep`)
├── infrastructure/              (placeholder `.gitkeep`)
├── .gitignore
├── .env.example
├── CHANGELOG.md
├── docker-compose.yml
└── README.md
```

> Note: Git does not track empty directories. Place a `.gitkeep` file in empty folders until real code lives there, and delete `.gitkeep` when you scaffold each service.

### `.env.example` Required Variables (Initial Set)

Document every variable with a comment explaining what generates or consumes it:
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL`
- `PORT` (NestJS, `4000`)
- `JWT_SECRET`, `JWT_EXPIRY`
- `FASTAPI_PORT` (`8000`)
- `INTERNAL_SERVICE_SECRET`

### Base `docker-compose.yml` Contract

Start with **only** the `postgres` service:
- Image: `pgvector/pgvector:pg16` (so pgvector is ready when Phase 2 runs migrations)
- Port mapping: `5432:5432`
- Named volume for data persistence (`pgdata:/var/lib/postgresql/data`)
- `healthcheck` using `pg_isready` so downstream services in Phases 1–2 can depend on `condition: service_healthy`

---

## Manual Verification

Run these checks yourself in the terminal:

1. Verify Git & tools:
   - `git --version`, `node -v`, `python --version`, `docker --version`
2. Verify `.gitignore` protects secrets:
   - Create a dummy `.env` file (`POSTGRES_PASSWORD=secret`), run `git status`, confirm `.env` does **not** appear as untracked.
3. Verify PostgreSQL container starts cleanly:
   - `docker compose up -d postgres`
   - `docker compose ps` → shows `(healthy)`
   - Connect via `docker compose exec postgres psql -U opspilot -d opspilot_db -c "SELECT version();"`
   - Stop container when done: `docker compose down`
4. Practice the full GitHub Flow once:
   - Checkout branch → stage specific files (`git add <file>`, never `git add .`) → conventional commit → push → open PR → read diff → self-review checklist → squash merge → pull `main` → delete local branch.

---

## End-of-Phase Definition of Done

- [ ] Public `opspilot` repository exists on GitHub with `main` branch protection enabled
- [ ] All 13 milestones (`Phase 0` through `Phase 12`) and issue labels exist on GitHub
- [ ] Issue templates, PR template, `.gitignore`, `.env.example`, `CHANGELOG.md`, and `README.md` are merged into `main` via PRs
- [ ] `docker compose up -d postgres` starts a healthy PostgreSQL 16 + pgvector container
- [ ] All `Phase 1` GitHub Issues are created, labeled, and assigned to Milestone `Phase 1 — NestJS Backend`
