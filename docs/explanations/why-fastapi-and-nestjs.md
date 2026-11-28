# Why FastAPI and NestJS Together?

## The Short Answer

Use NestJS for what it does excellently: structured TypeScript application backends, authentication, CRUD operations, and business logic. Use FastAPI for what it does excellently: Python AI ecosystem integration, LangGraph, LLM calls, and RAG. Use both in the same project.

---

## The Longer Answer

### You Already Know NestJS

This is an important fact. Time spent learning another JavaScript backend framework is time not spent learning Python, AI engineering, and the AI ecosystem.

You should:
- Keep using NestJS for the parts of this project that NestJS handles well
- Learn Python and FastAPI for the AI-specific parts
- Not replace NestJS with FastAPI for everything

### The AI Ecosystem Is Python-First

This is not an opinion — it is a practical reality:

| Library | Python | TypeScript |
|---|---|---|
| LangChain / LangGraph | ✓ Primary | Secondary / lagging |
| LangGraph checkpointers | ✓ Full support | Limited |
| Pydantic (LLM output validation) | ✓ Native | Alternative libraries exist |
| Embedding models (OpenAI SDK) | ✓ Full | ✓ Full |
| Ollama integration | ✓ Full | ✓ Available |
| MCP Python SDK | ✓ Official | ✓ Official |
| Data science libraries (pandas, numpy) | ✓ | Poor |

For the AI components of OpsPilot, Python is the better environment. Fighting this by trying to do LangGraph in TypeScript adds friction without benefit.

### Market Data

**Stack Overflow Developer Survey 2026:**
- Node.js: 46.4% of respondents use it
- FastAPI: 18.5%
- NestJS: 5.8%

FastAPI's 18.5% is remarkable given it only appeared in 2018. Its growth tracks directly with the expansion of the Python AI ecosystem.

**The key insight:** These numbers show which language/framework combination is used in which domain. Node.js/NestJS is dominant in general web development. FastAPI's growth is driven by AI/ML engineering.

You are targeting AI engineering. FastAPI is the right learning investment for that target.

---

## What Each Service Does in OpsPilot

### NestJS Application Backend (Port 4000)

This handles everything a conventional application backend handles:

| Responsibility | Why NestJS |
|---|---|
| JWT authentication | NestJS Passport integration is excellent |
| Role-based access control | NestJS Guards are clean and well-documented |
| Incident + ticket CRUD | TypeScript + TypeORM is a productive combination |
| Approval workflow state | Business logic with clear state transitions |
| Audit log writing | Sequential, transactional writes |
| Frontend API gateway | REST API consumed by Next.js |
| Webhook sender/receiver | Standard HTTP operations |

### FastAPI AI Service (Port 8000)

This handles everything in the AI/Python ecosystem:

| Responsibility | Why FastAPI |
|---|---|
| LangGraph agent lifecycle | LangGraph is Python-first |
| LLM calls + structured output | Pydantic validation is native to Python |
| RAG: embedding + vector search | Python embedding libraries |
| MCP server client | Official Python MCP SDK |
| Document ingestion scripts | Python text processing libraries |
| Agent evaluation runner | Python data analysis tools |
| AI-specific observability | Langfuse Python SDK |

---

## How They Communicate

**HTTP calls** (synchronous):
- NestJS calls FastAPI: `POST /agent/investigate {incident_id, ticket_content}` → triggers background agent run
- NestJS calls FastAPI: `POST /agent/resume {workflow_id, decision}` → resumes after approval
- FastAPI calls NestJS: `POST /internal/approvals {action, reason}` → creates pending approval
- FastAPI calls NestJS: `POST /internal/incidents/{id}/status {status}` → updates incident

**Service-to-service authentication:**
Both services share a pre-shared secret for internal calls. Only NestJS has user JWT credentials.

**Future enhancement (Phase 11+):** Add a message queue (Redis + BullMQ) for asynchronous task processing if needed. HTTP is simpler and correct for the current scope.

---

## What This Demonstrates to Employers

**Polyglot architecture** — You can build systems that use the right tool for each job, not force everything into one language.

**Existing skill + new skill** — You didn't abandon your NestJS knowledge. You added FastAPI/Python for AI-specific work.

**Practical judgment** — You understand why the split exists, not just that it exists.

---

## The Stack Overflow Numbers in Context

NestJS (5.8%) vs FastAPI (18.5%) might seem to suggest FastAPI is "winning". That's not quite right.

NestJS is built on Node.js (46.4%). Many Node.js developers don't use NestJS specifically but use Express or other frameworks. NestJS's 5.8% is specifically NestJS, not all Node.js.

FastAPI's 18.5% represents developers who chose FastAPI specifically — many of them are AI/ML engineers who also need a backend framework.

The comparison isn't "which one should I use". It's "which one is right for which job". For OpsPilot:
- NestJS for the application backend ✓
- FastAPI for the AI service ✓

This is the same reasoning a senior engineer would use.
