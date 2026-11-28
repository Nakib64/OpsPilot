# Project Scope

## In Scope

This document defines exactly what OpsPilot will and will not include. Use this as a reference when you are tempted to add a feature.

---

### Core Workflow (Must Have)
- [ ] Incident ticket submission and management
- [ ] AI agent investigation workflow
- [ ] RAG search over internal documentation
- [ ] Diagnostic tool integration via MCP
- [ ] Human approval before action execution
- [ ] Action execution against simulated services
- [ ] Post-action verification and outcome reporting
- [ ] Incident audit log

### Backend Systems (Must Have)
- [ ] NestJS application backend with JWT auth and RBAC
- [ ] FastAPI AI service
- [ ] PostgreSQL database with pgvector
- [ ] LangGraph agent with persistent state
- [ ] MCP server with diagnostic tools

### Simulated Infrastructure (Must Have)
- [ ] Simulated health metrics API
- [ ] Simulated deployment history API
- [ ] Simulated error log API
- [ ] Simulated database metrics API
- [ ] Seeded incident history database
- [ ] Seeded internal documentation (10–15 documents)

### Evaluation (Must Have)
- [ ] 50+ incident test scenarios
- [ ] Automated evaluation runner
- [ ] Published metrics in README

### Observability (Must Have)
- [ ] Langfuse LLM tracing
- [ ] Structured logging
- [ ] Basic metrics dashboard

### Security (Must Have)
- [ ] Prompt injection test suite
- [ ] Restricted diagnostic worker
- [ ] Audit log for all actions and approvals

### Deployment (Must Have)
- [ ] Docker Compose for all services
- [ ] GitHub Actions CI/CD pipeline
- [ ] At least basic Kubernetes manifests

### Local Inference (Nice to Have)
- [ ] Ollama integration
- [ ] Hosted vs local model comparison

### Frontend (Minimal but Functional)
- [ ] Incident list and detail view
- [ ] Ticket submission form
- [ ] Investigation report display
- [ ] Approval interface
- [ ] Audit log view

---

## Out of Scope

The following are explicitly out of scope. If you find yourself building any of these, stop and ask whether it serves the project goals.

| Item | Why Out of Scope |
|---|---|
| Training a foundation model | Research skill; not platform engineering |
| Multi-agent swarms | Complexity without reliability; hard to evaluate |
| Five different agent frameworks | Depth over breadth |
| Advanced CUDA / GPU programming | Research infrastructure; not relevant here |
| Full cloud infrastructure platform | Overkill for a portfolio project |
| Real production infrastructure access | Unnecessary; simulated services serve the same purpose |
| Mobile application | Out of scope for backend/AI focus |
| Advanced analytics dashboard | Nice to have; not core |
| Billing and subscription system | Not relevant to the project domain |
| Multi-tenancy at scale | Unnecessary complexity for a portfolio |
| Real-time streaming with WebSockets | Phase 11+ only if time allows |
| Fine-tuning a model | Out of scope |

---

## Simulated vs Real Services

A common question: should I use real Prometheus metrics, a real Kubernetes API, real log aggregation?

**Answer: No.**

The engineering value of this project comes from:
1. The agent workflow and decision-making
2. The evaluation and measurement of that workflow
3. The security and permission model
4. The observability and tracing

Whether the diagnostic data comes from a real Prometheus server or a simulated endpoint returning structured JSON does not change the engineering value of items 1–4.

Building a real monitoring stack is a separate skill (Site Reliability Engineering / DevOps). That is not what this project is demonstrating.

**The simulation must be realistic:** real API shapes, realistic data, consistent behavior, and seeded failure scenarios. But it does not need to be real infrastructure.

---

## Scope Creep Warning Signs

You are probably scope-creeping if:
- You are building something you don't understand yet just because it sounds impressive
- You are adding a new technology without knowing how it connects to what you've already built
- You have been on the same phase for more than 2× the estimated time
- You are building the agent before the backend is working
- You are spending more time configuring tools than writing code

When you notice scope creep: return to this document, return to the roadmap, and pick up from where you left off.

---

## Minimum Viable Portfolio Version

If you run out of time, the absolute minimum that makes this project portfolio-worthy is:

1. Working ticket + incident API (Phase 1)
2. FastAPI foundation + PostgreSQL setup (Phase 2)
3. Document retrieval returning relevant results (Phase 3)
4. LLM-generated investigation report with citations (Phase 4)
5. LangGraph agent running the full workflow (Phase 5)
6. At least 2–3 MCP tools integrated (Phase 6)
7. Human approval gating action execution (Phase 7)
8. 20+ evaluation test cases with published results (Phase 8)
9. Docker Compose running everything (Phase 11)

That is a genuinely impressive project even if Phases 9, 10, and 12 are incomplete.
