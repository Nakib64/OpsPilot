# OpsPilot — Project Overview

## What is OpsPilot?

OpsPilot is a secure, AI-powered incident response and IT operations platform. It is designed to help an IT or DevOps team investigate technical problems, search through internal documentation, run safe diagnostics against infrastructure services, recommend solutions, and perform approved actions — all within a controlled, auditable workflow.

It is **not** a chatbot. It is an **agentic system** with real tool integrations, a permission model, human oversight, and measurable behavior.

---

## The Problem It Solves

Imagine a company with several internal services:

| Service | Purpose |
|---|---|
| Payment API | Handles all payment transactions |
| Authentication service | Manages user sessions and login |
| Notification service | Sends emails and SMS alerts |
| Database service | PostgreSQL cluster backing all apps |
| Order management system | Core business workflow engine |

When something breaks at 2 AM, an on-call engineer needs to:

1. Understand what is broken and how severely
2. Find relevant runbooks, past incidents, and documentation
3. Gather diagnostic data from multiple systems
4. Form a hypothesis about root cause
5. Decide on a remediation action
6. Execute that action safely
7. Verify that the fix worked
8. Document what happened

Today, this is entirely manual. It requires deep institutional knowledge, correct tool access, good judgment under pressure, and significant time.

**OpsPilot assists with every step of this process.**

---

## A Concrete Example

**Ticket submitted:**
> "Our payment API has been responding very slowly for the last 15 minutes. Customers cannot complete payments."

**What a basic chatbot does:**
> "You should check your server resources and database connections."

**What OpsPilot does:**

### Step 1 — Classify the incident
- Problem category: API performance degradation
- Affected service: Payment API
- Severity: High (customer-facing, revenue impact)
- Timeline: Started ~15 minutes ago
- Missing info: Was there a recent deployment?

### Step 2 — Search internal knowledge
The agent searches the vector database for:
- Payment API architecture documentation
- Database connection pool configuration
- Previous incidents tagged "payment" and "latency"
- Deployment and rollback runbooks

It surfaces relevant passages with source references.

### Step 3 — Query external systems (simulated)
The agent calls diagnostic tools:
- Current service health metrics
- Recent deployment history (finds: deployment 18 minutes ago)
- Error log sample (finds: connection timeout errors)
- Database connection pool utilization (finds: 94% utilized)
- Incident history search (finds: similar issue 3 months ago)

### Step 4 — Produce an investigation report
```
INCIDENT REPORT
───────────────────────────────────────
Incident:  Payment API latency spike
Severity:  HIGH
Timestamp: 2026-11-29 03:15:00 UTC

FINDINGS (EVIDENCE):
  ✓ API latency increased ~15 minutes ago [source: metrics tool]
  ✓ Deployment occurred 18 minutes ago [source: deployment history]
  ✓ Database connection pool at 94% utilization [source: db metrics]
  ✓ Similar incident on 2026-08-14 — same pattern [source: incident DB]

FINDINGS (DOCUMENTATION):
  ✓ Connection pool config: max_connections=100 [source: payment-api-docs]
  ✓ Known issue: pool exhaustion after high-traffic deployments [source: runbook-db-001]

HYPOTHESIS (NOT CONFIRMED):
  → Database connection pool exhaustion triggered by deployment-related
    traffic spike. Confidence: Medium. Requires verification.

RECOMMENDED ACTION:
  → Rollback payment-api to previous version in staging
  → Monitor connection pool utilization for 5 minutes
  → If resolved, schedule production rollback with team lead approval
───────────────────────────────────────
```

### Step 5 — Ask for human approval
```
PROPOSED ACTION
───────────────────────────────────────
Action:  rollback_deployment
Target:  payment-api-staging
Version: v2.4.1 → v2.4.0
Reason:  Deployment at 03:12 UTC preceded latency spike by 3 minutes.
         Similar incident on 2026-08-14 was resolved by rollback.

[  APPROVE  ]     [  REJECT  ]
───────────────────────────────────────
```

**The LLM cannot approve its own action. Only a human can.**

### Step 6 — Execute and verify
After approval:
- Backend executes rollback against simulated staging environment
- System polls service health every 30 seconds
- Checks latency, error rate, and connection pool utilization
- Reports result back and updates the incident record
- Writes an audit log entry with: who approved, what was executed, what the outcome was

---

## Why This Is Different From a PDF Chatbot

| Capability | PDF Chatbot | OpsPilot |
|---|---|---|
| Answers questions | ✓ | ✓ |
| Searches structured knowledge | Basic | Multi-source with citations |
| Calls external tools | ✗ | ✓ |
| Maintains workflow state | ✗ | ✓ |
| Requires human approval | ✗ | ✓ |
| Executes controlled actions | ✗ | ✓ |
| Writes audit records | ✗ | ✓ |
| Measures its own performance | ✗ | ✓ |
| Has a permission model | ✗ | ✓ |
| Is observable and traceable | ✗ | ✓ |

---

## What Makes This a Strong Portfolio Project

This project demonstrates every skill an AI Systems Engineer is expected to have:

- **RAG** — Retrieval over real operational knowledge
- **Tool use** — Agents calling external APIs through MCP
- **Orchestration** — LangGraph stateful workflows
- **Human-in-the-loop** — Approval checkpoints before action
- **Security** — Restricted execution, permission enforcement, prompt injection defense
- **Evaluation** — Measurable agent quality, not just vibes
- **Observability** — Traces, latency, token cost, error rates
- **Deployment** — Docker, CI/CD, Kubernetes fundamentals
- **Backend engineering** — NestJS + FastAPI polyglot architecture

You can explain every component. You can measure whether it works. You can describe its failure modes.

That is what makes it impressive.

---

## Target Audience for the Live System

The simulated company using OpsPilot:
- Has 5–10 internal services
- Has an IT/DevOps on-call rotation
- Has internal runbooks and documentation
- Runs deployments regularly
- Needs incident tracking and audit trails

You will simulate this environment with seeded data and mock services. No real production infrastructure is needed.
