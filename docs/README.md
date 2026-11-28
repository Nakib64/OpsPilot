# OpsPilot Documentation

> **Secure AI Incident Response & IT Operations Platform**

This documentation folder is the single source of truth for the OpsPilot project — built **by hand (without an AI IDE)** by **one developer following a large IT company engineering workflow**.

---

## Who Is This For?

**You** — building every line yourself, reading official documentation before implementing, and operating with real-world engineering discipline (GitHub Flow, Issues, Milestones, Conventional Commits, Pull Requests, Self-Review, CI/CD, and Semantic Versioning).

---

## Folder Structure

```
docs/
├── README.md                           ← You are here
│
├── planning/                           ← Project planning, process & decisions
│   ├── overview.md                     ← What OpsPilot is and why it exists
│   ├── goals.md                        ← Learning objectives and portfolio goals
│   ├── market-research.md              ← Why this project matches the job market
│   ├── decisions.md                    ← Architecture Decision Records (ADRs)
│   ├── scope.md                        ← What is in scope and what is not
│   ├── working-structure.md            ← Large IT company solo workflow (Git, PRs, Issues, Sprints)
│   ├── github-setup.md                 ← Step-by-step GitHub & CI skeleton setup
│   └── roadmap.md                      ← 120-day (24+ week) solo manual coding roadmap
│
├── architecture/                       ← System design & technical specifications
│   ├── overview.md                     ← Full system architecture & trust boundaries
│   ├── frontend.md                     ← Next.js dashboard architecture
│   ├── nestjs-backend.md               ← NestJS application backend design
│   ├── fastapi-service.md              ← FastAPI AI service design
│   ├── agent-workflow.md               ← LangGraph agent state machine & nodes
│   ├── rag-system.md                   ← Retrieval-Augmented Generation design
│   ├── mcp-integration.md              ← MCP diagnostic server & tools spec
│   ├── database-schema.md              ← PostgreSQL and pgvector schema
│   ├── security-model.md               ← Permission model & prompt injection defense
│   └── observability.md                ← Langfuse, OpenTelemetry & structured logging
│
├── phases/                             ← Phase-by-phase engineering specs (Phases 0–12)
│   ├── phase-00-environment-setup.md   ← Week 1: Tools, GitHub Flow, CI & skeleton
│   ├── phase-01-nestjs-backend.md      ← Weeks 2–3: NestJS Auth, RBAC & Incident CRUD
│   ├── phase-02-fastapi-foundation.md  ← Weeks 4–5: FastAPI, Async DB, Alembic, Inter-service HTTP
│   ├── phase-03-knowledge-system.md    ← Weeks 6–7: Chunking, Embeddings, pgvector & Seed Docs
│   ├── phase-04-llm-integration.md     ← Weeks 8–9: Structured LLM Client, Classification & Analysis
│   ├── phase-05-agent-workflow.md      ← Weeks 10–12: LangGraph StateGraph & PostgreSQL Checkpointing
│   ├── phase-06-mcp-tools.md           ← Weeks 13–14: MCP Server, Simulated Services & Tool Calls
│   ├── phase-07-human-approval.md      ← Weeks 15–16: HITL Interrupts, Approvals, Worker & Audit
│   ├── phase-08-evaluation.md          ← Weeks 17–18: 50+ Incident Eval Suite & Metrics Runner
│   ├── phase-09-observability.md       ← Weeks 19–20: Langfuse Traces, OTel & Structured Logging
│   ├── phase-10-security.md            ← Weeks 21–22: Injection Suite & Container Sandboxing
│   ├── phase-11-deployment.md          ← Weeks 23–24: Multi-stage Docker, Prod Compose, CI/CD & K8s
│   └── phase-12-final-polish.md        ← Week 25+: Ollama Local Inference, Frontend UI & v1.0.0
│
├── features/                           ← Individual feature specifications
│   ├── incident-management.md
│   ├── ticket-system.md
│   ├── rag-search.md
│   ├── agent-investigation.md
│   ├── tool-execution.md
│   ├── human-approval-workflow.md
│   ├── action-executor.md
│   ├── audit-logging.md
│   ├── evaluation-suite.md
│   ├── observability-dashboard.md
│   ├── security-sandboxing.md
│   ├── local-model-inference.md
│   ├── rbac-auth.md
│   └── simulated-services.md
│
├── explanations/                       ← Concept deep-dives for self-study
│   ├── what-is-rag.md
│   ├── what-is-langgraph.md
│   ├── what-is-mcp.md
│   ├── what-is-human-in-the-loop.md
│   ├── what-is-pgvector.md
│   ├── what-is-observability.md
│   ├── what-is-evaluation.md
│   ├── why-fastapi-and-nestjs.md
│   └── prompt-injection-explained.md
│
└── testing/                            ← Testing strategy, security & evaluation plans
    ├── strategy.md                     ← Overall testing pyramid & CI gates
    ├── unit-tests.md                   ← Jest & pytest isolation tests
    ├── integration-tests.md            ← Supertest, httpx & DB integration tests
    ├── agent-evaluation.md             ← Trajectory, retrieval & citation scoring
    ├── security-tests.md               ← Prompt injection & RBAC adversarial tests
    └── sample-incidents.md             ← 25+ labeled templates for the 50+ eval suite
```

---

## How to Use This Documentation

1. **Understand the Goal & Process first:** Read `planning/overview.md`, `planning/working-structure.md`, and `planning/roadmap.md`.
2. **Set up GitHub like a company (`Phase 0`):** Follow `planning/github-setup.md` and `phases/phase-00-environment-setup.md` before writing any feature code.
3. **Follow the Phases strictly in order (`Phase 0` → `Phase 12`):** Each phase gives you:
   - Official docs to read *before* coding
   - GitHub Issues & branch plan
   - Architecture & API contracts (so you write the actual code line by line)
   - Manual verification & self-review checklists
4. **Study Concepts When Stuck:** Read `explanations/` and official library documentation — never paste code you cannot explain.
5. **Reference Specs & Testing:** Check `architecture/`, `features/`, and `testing/` while implementing each issue.

---

> **Golden Rules:**
> 1. Never push directly to `main`. Every issue gets a branch, tests, a PR self-review, and a passing CI check.
> 2. Write every line yourself. Understanding beats speed.
> 3. Do not skip Phase N's checklist to rush into Phase N+1.
