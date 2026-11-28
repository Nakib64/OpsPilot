# Implementation Roadmap — Solo Developer, Manual Code

> **60 days was the AI-assisted estimate. Writing every line yourself is different.**

This roadmap is calibrated for a single developer writing all code by hand, without code generation tools. The timeline is **120 days (4 months)**, with 2-week phases that account for real learning time, debugging, and professional process overhead (branching, PRs, issues, documentation).

This is not a slower version of the original plan. It is an honest version.

---

## Why 120 Days?

The original 60-day plan assumed code would be generated quickly. Writing code yourself means:
- Reading official documentation before writing any line
- Understanding the syntax before the concept
- Debugging what you wrote, not what was generated
- Running into real errors that require real understanding to fix

That is slower — and that is exactly why it is worth doing. In 120 days of this process, you will understand your codebase completely. After 60 days with AI-generated code, you understand it partially at best.

**The goal is not to finish fast. The goal is to finish with understanding.**

---

## Working Day Assumption

| Assumption | Value |
|---|---|
| Coding days per week | 5 (Mon–Fri) |
| Focused coding hours per day | 4–5 hours |
| Each phase | ~10 working days |
| Total calendar time | ~24 weeks / ~6 months |

If you work weekends or longer hours, you finish faster. If life intervenes, you finish later. The order of phases does not change.

---

## Phase Overview

| Phase | Weeks | Focus |
|---|---|---|
| 0 | Week 1 | Environment setup, project structure, Git/GitHub workflow |
| 1 | Weeks 2–3 | NestJS backend foundation |
| 2 | Weeks 4–5 | FastAPI foundation + PostgreSQL |
| 3 | Weeks 6–7 | Knowledge system (RAG) |
| 4 | Weeks 8–9 | LLM integration |
| 5 | Weeks 10–12 | Agent workflow (LangGraph) |
| 6 | Weeks 13–14 | MCP server + diagnostic tools |
| 7 | Weeks 15–16 | Human approval system |
| 8 | Weeks 17–18 | Evaluation suite |
| 9 | Weeks 19–20 | Observability |
| 10 | Weeks 21–22 | Security hardening |
| 11 | Weeks 23–24 | Deployment (Docker + CI/CD) |
| 12 | Week 25+ | Local inference + final polish |

---

## Phase 0: Environment & Project Structure (Week 1)

**Goal:** Everything is configured. You can code without fighting your tools.

> This phase is easy to underestimate. Skipping it means constantly fighting your environment.

### What you do

**Day 1–2: Development environment**
- Install: Node.js LTS, Python 3.11, Docker Desktop, Git, VS Code (or JetBrains)
- VS Code extensions: ESLint, Prettier, Python, Pylance, Docker, GitLens
- Configure Python: `pyenv` or direct install, verify `python --version`
- Configure Node: verify `node --version`, `npm --version`
- Configure Git: `git config --global user.name`, `git config --global user.email`
- Learn the git commands in `docs/planning/working-structure.md` section 9

**Day 3: GitHub repository setup**
- Create the GitHub repository (public, name: `opspilot`)
- Write an initial `README.md` (project name, 2-sentence description, "Work in progress")
- Push initial commit: `chore(init): initialize repository with README`
- Set up branch protection on `main` (see working-structure.md section 2)
- Create GitHub Issue templates (see working-structure.md section 3)
- Create all Phase 1 issues with acceptance criteria before writing any code

**Day 4–5: Project skeleton**
- Create the folder structure: `backend/`, `ai-service/`, `mcp-server/`, `frontend/`, `docs/`, `infrastructure/`, `evaluation/`
- Add `.gitignore` (Node.js, Python, .env files, `__pycache__`)
- Add `.env.example` with all variables documented
- Write basic `docker-compose.yml` with just the PostgreSQL service
- Commit: `chore(structure): add monorepo folder structure and docker compose base`

### End of Phase 0 Checklist
- [ ] Repository is on GitHub with branch protection on `main`
- [ ] `.env` is in `.gitignore` (verify by running `git status` with a fake `.env`)
- [ ] `docker compose up postgres` starts a PostgreSQL container
- [ ] You understand the git branch + PR workflow and have done it at least once (even on a test file)
- [ ] All Phase 1 GitHub Issues are created with acceptance criteria

---

## Phase 1: NestJS Backend Foundation (Weeks 2–3)

**Goal:** A working NestJS API with authentication and incident CRUD.

**GitHub milestone:** `Phase 1 — NestJS Backend`

**What you will read first** (before writing code):
- NestJS official docs: Overview, Controllers, Providers, Modules
- NestJS authentication guide
- JWT.io introduction to JSON Web Tokens
- class-validator documentation

### Week 2: Project Setup + Authentication

**Issues to create and close:**
- `feat(auth): scaffold NestJS project with TypeORM and PostgreSQL connection`
- `feat(db): write initial database migration for users and roles tables`
- `feat(auth): implement user registration and bcrypt password hashing`
- `feat(auth): implement JWT login endpoint`

**Daily rhythm:**
1. Read the documentation for what you are about to build
2. Create the branch: `feature/phase-01-nestjs-auth`
3. Write the code line by line
4. Test it manually with a tool like Insomnia or curl
5. Write a test for it
6. Commit with a conventional commit message
7. At the end of the week: open the PR, do the self-review, merge

### Week 3: Incidents Module + Docker Compose

**Issues to create and close:**
- `feat(incidents): implement incident entity and TypeORM migration`
- `feat(incidents): implement CRUD endpoints for incidents with validation`
- `feat(incidents): add role guard — viewer cannot create or close incidents`
- `feat(infra): add NestJS and FastAPI to Docker Compose`
- `test(auth): add e2e tests for login, JWT verification, and role guard`

### End of Phase 1 Checklist
- [ ] `POST /auth/login` returns a JWT
- [ ] `GET /incidents` requires auth (returns 401 without token)
- [ ] `POST /incidents` creates an incident with validation
- [ ] A viewer role user cannot close an incident (returns 403)
- [ ] All 5 issues are closed and merged via PR
- [ ] CI runs on every PR (even if it only runs `npm test`)
- [ ] You can explain what a NestJS Guard does without looking it up

---

## Phase 2: FastAPI Foundation + PostgreSQL (Weeks 4–5)

**Goal:** The FastAPI AI service has its structure, runs in Docker, connects to PostgreSQL, and has migrations working.

**What you will read first:**
- FastAPI official tutorial (all of it — it is excellent)
- SQLAlchemy 2.0 ORM: async usage
- Alembic migration tutorial
- Pydantic v2 documentation

### Week 4: FastAPI Structure + Database

**Issues:**
- `feat(api): scaffold FastAPI project structure with config and health endpoint`
- `feat(db): configure async SQLAlchemy engine with asyncpg`
- `feat(db): write Alembic configuration and initial migration`
- `feat(db): add pgvector extension and document_chunks table migration`
- `feat(infra): add FastAPI service to Docker Compose with correct networking`

**Things that will trip you up:**
- Python `asyncio` and `async def` are not optional — SQLAlchemy async requires them everywhere
- Alembic's `env.py` needs to be edited to find your models — read it carefully
- `asyncpg` and `psycopg2` are different drivers; don't mix them

### Week 5: Service-to-Service Communication

**Issues:**
- `feat(api): implement NestJS → FastAPI HTTP client for triggering investigations`
- `feat(api): implement FastAPI → NestJS internal webhook client`
- `feat(auth): add internal service secret validation in NestJS`
- `test(api): verify NestJS can call FastAPI health endpoint via Docker network`

### End of Phase 2 Checklist
- [ ] `GET http://localhost:8000/health` returns `{"status": "ok"}`
- [ ] `docker compose up` starts all three containers (postgres, backend, ai-service)
- [ ] The pgvector extension is enabled in PostgreSQL
- [ ] The `document_chunks` table exists with `embedding vector(1536)` column
- [ ] NestJS can send an HTTP request to FastAPI (verify via a test endpoint)
- [ ] You understand what `async def` and `await` mean in Python

---

## Phase 3: Knowledge System — RAG (Weeks 6–7)

**Goal:** Documents can be ingested and retrieved via semantic search.

**What you will read first:**
- OpenAI Embeddings guide
- pgvector README (especially the SQL examples)
- Read `docs/architecture/rag-system.md` and `docs/explanations/what-is-rag.md` again
- Python `pathlib` and file I/O

### Week 6: Chunking + Embedding Pipeline

**Issues:**
- `feat(rag): implement document chunker with paragraph-aware splitting`
- `feat(rag): implement embedding client with batch support`
- `feat(rag): write document ingestion script`
- `docs(rag): write 10 realistic seed documents in knowledge_base/documents/`

> The seed documents are not throwaway content. Write them like a real company's documentation. The agent will cite them. They need to contain real technical details.

**How to write the chunker (manual approach):**
- Write it without any library first
- Use `str.split("\n\n")` to split on paragraphs
- Track character count (1 token ≈ 4 characters)
- Handle edge cases: what if a paragraph is longer than the chunk limit?
- Write tests: does it split correctly? does overlap work?

### Week 7: Vector Search Endpoint + Retrieval Testing

**Issues:**
- `feat(rag): implement pgvector cosine similarity search query`
- `feat(api): add POST /knowledge/search endpoint`
- `test(rag): verify retrieval returns relevant chunks for 10 test queries`
- `chore(rag): ingest all 10+ seed documents and verify in database`

**Testing retrieval quality manually:**
Write a simple test script that runs 10 queries and prints the results. For each query, ask: "Are the top 3 results actually relevant to this query?" Fix until they are.

### End of Phase 3 Checklist
- [ ] Ingestion script runs without errors on all seed documents
- [ ] `POST /knowledge/search?q=payment api latency` returns relevant chunks
- [ ] Results include source file names and relevance scores
- [ ] A query about auth service does not return payment API chunks as top results
- [ ] You understand why `1 - (embedding <=> $1::vector)` gives similarity

---

## Phase 4: LLM Integration (Weeks 8–9)

**Goal:** FastAPI can call an LLM and get structured, validated output.

**What you will read first:**
- OpenAI Python SDK documentation
- Pydantic v2: validators, computed fields, model_json_schema
- JSON mode / structured output documentation

### Week 8: LLM Client + Classification

**Issues:**
- `feat(llm): implement async LLM client wrapper with retry and timeout`
- `feat(llm): define Pydantic output models (IncidentClassification, Finding, etc.)`
- `feat(llm): implement classification prompt builder`
- `feat(api): add POST /analysis/classify endpoint`

**Writing the LLM client by hand teaches you:**
- How exponential backoff actually works
- What `asyncio.sleep()` does in an async context
- Why you validate the response rather than trusting it
- How much difference `temperature=0.1` makes vs `temperature=1.0`

Test: run the classify endpoint with 10 different ticket descriptions. Does it always return valid JSON? Does it correctly identify the service?

### Week 9: Analysis Endpoint + Error Handling

**Issues:**
- `feat(llm): implement analysis prompt builder with retrieved document injection`
- `feat(api): add POST /analysis/analyze endpoint`
- `feat(llm): implement structured output validation and error logging`
- `test(llm): add tests for LLM client retry behavior and validation failure handling`

### End of Phase 4 Checklist
- [ ] Classification returns a valid Pydantic model for any reasonable ticket
- [ ] Invalid model responses are handled without crashing the service
- [ ] The analysis endpoint cites document sources in findings
- [ ] Rate limit errors cause a retry, not a crash
- [ ] You can explain what JSON mode does and why `temperature` matters

---

## Phase 5: Agent Workflow — LangGraph (Weeks 10–12)

**Goal:** A LangGraph agent that investigates incidents end-to-end.

> This is the most complex phase. It gets 3 weeks because you will spend the first week just reading and understanding LangGraph before writing code.

**What you will read first:**
- LangGraph documentation: Quickstart, then How-to guides (specifically: State, Nodes, Edges, Persistence, Human-in-the-loop)
- Read `docs/architecture/agent-workflow.md` again after reading the docs
- LangGraph checkpointing: PostgreSQL saver

### Week 10: State + Nodes (No Tools Yet)

**Issues:**
- `feat(agent): define AgentState Pydantic model`
- `feat(agent): implement classify_incident node`
- `feat(agent): implement search_knowledge node`
- `feat(agent): implement analyze_findings node`
- `feat(agent): implement draft_report node`

Write each node one at a time. After writing each node, test it in isolation before wiring them together.

### Week 11: Graph Wiring + Checkpointing

**Issues:**
- `feat(agent): wire nodes into LangGraph StateGraph with conditional routing`
- `feat(agent): configure PostgreSQL checkpointer for state persistence`
- `feat(api): add POST /agent/investigate endpoint with background task`
- `feat(api): add GET /agent/status/:workflow_id endpoint`

**Debugging tip:** After wiring, run the agent with a test ticket and print the state after every node. Understand what state flows through before moving on.

### Week 12: Integration + Testing

**Issues:**
- `feat(api): implement NestJS → FastAPI investigation trigger flow`
- `test(agent): verify agent runs through all nodes and produces a report`
- `test(agent): verify state persists in PostgreSQL after service restart`
- `docs(agent): update agent workflow diagram with actual node names`

### End of Phase 5 Checklist
- [ ] Triggering an investigation runs through: classify → search → analyze → report
- [ ] State is visible in the database checkpoint tables
- [ ] Restarting the FastAPI service does not lose an in-progress workflow
- [ ] The final report cites document sources from retrieval
- [ ] Low-confidence classification routes to `insufficient_info`, not continuation

---

## Phase 6: MCP Server + Diagnostic Tools (Weeks 13–14)

**Goal:** The agent calls real diagnostic tools through a proper MCP server.

**What you will read first:**
- MCP Python SDK documentation (modelcontextprotocol.io)
- MCP specification: Tools section
- Read `docs/architecture/mcp-integration.md`

### Week 13: MCP Server + Simulated Services

**Issues:**
- `feat(mcp): scaffold MCP server with server.py structure`
- `feat(mcp): implement simulated services FastAPI app with scenario system`
- `feat(mcp): implement get_service_health tool`
- `feat(mcp): implement get_deployment_history tool`
- `feat(mcp): implement get_error_logs tool`

### Week 14: Remaining Tools + Agent Integration

**Issues:**
- `feat(mcp): implement get_database_metrics tool`
- `feat(mcp): implement search_incident_history tool`
- `feat(mcp): add permission enforcement and tool execution logging`
- `feat(agent): add call_tools node to LangGraph workflow`
- `feat(agent): update analyze_findings to incorporate tool results`
- `test(mcp): verify agent cannot call unlisted tools`

### End of Phase 6 Checklist
- [ ] MCP server lists 5 tools when queried
- [ ] Agent calls at least 3 tools during a payment-api investigation
- [ ] Tool results appear in the final report with citations
- [ ] A tool not in the allowed list raises PermissionError
- [ ] Every tool call is logged in `tool_executions`

---

## Phase 7: Human Approval System (Weeks 15–16)

**Goal:** The agent pauses for human approval. Only a human can approve.

**What you will read first:**
- LangGraph: Human-in-the-loop how-to guide
- LangGraph: `interrupt()` and resume documentation
- Read `docs/features/human-approval-workflow.md`
- Read `docs/architecture/security-model.md` again

### Week 15: Interrupt + NestJS Approval API

**Issues:**
- `feat(agent): add propose_action node with LangGraph interrupt()`
- `feat(approvals): implement approval entity, migration, and service in NestJS`
- `feat(approvals): add GET /approvals/pending and POST /approvals/:id/decide endpoints`
- `feat(api): implement FastAPI resume endpoint POST /agent/resume/:workflow_id`

**The hardest part:** Understanding the interrupt/resume cycle. The workflow freezes, the state is in PostgreSQL, nothing happens until you explicitly resume it. Test this by putting a `print` statement after the `interrupt()` call and verifying it only runs after you manually call resume.

### Week 16: Execution + Verification + Security

**Issues:**
- `feat(agent): implement execute_action node with backend authorization check`
- `feat(agent): implement verify_outcome node with health polling`
- `feat(mcp): implement restricted diagnostic worker with allowed-operations list`
- `feat(audit): implement audit log writes for approval and execution events`
- `security(approvals): add test verifying agent cannot approve its own action`

### End of Phase 7 Checklist
- [ ] Agent reaches `propose_action`, creates approval, and stops
- [ ] Approval appears in NestJS database with status PENDING
- [ ] Clicking Approve resumes the workflow
- [ ] Clicking Reject closes the incident gracefully
- [ ] Calling execute without an APPROVED approval returns 403
- [ ] Audit log has entries for: proposed, approved, executed, verified

---

## Phase 8: Evaluation Suite (Weeks 17–18)

**Goal:** 50+ test cases. Measured, published metrics.

**What you will read first:**
- Read `docs/features/evaluation-suite.md` and `docs/testing/sample-incidents.md`
- Python: pytest, asyncio with pytest, json module
- Think carefully about what "correct" looks like before writing any evaluation code

### Week 17: Test Cases + Evaluation Framework

**Issues:**
- `feat(eval): write 25 test case JSON files covering all categories`
- `feat(eval): implement evaluation runner script skeleton`
- `feat(eval): implement classification accuracy checker`
- `feat(eval): implement tool selection accuracy checker`

### Week 18: Remaining Metrics + Runner Polish

**Issues:**
- `feat(eval): implement approval compliance checker`
- `feat(eval): implement citation rate checker`
- `feat(eval): implement latency and token cost tracking`
- `feat(eval): write remaining 25+ test cases (adversarial scenarios)`
- `feat(eval): add eval results summary to README`

### End of Phase 8 Checklist
- [ ] `python scripts/evaluate.py` runs and produces a results JSON file
- [ ] At least 50 test cases exist
- [ ] All 6 metrics are measured
- [ ] Results are real (measured, not invented)
- [ ] Approval compliance is exactly 100%

---

## Phase 9: Observability (Weeks 19–20)

**Goal:** Every agent run is fully traced in Langfuse.

**What you will read first:**
- Langfuse Python SDK documentation
- OpenTelemetry Python: Getting Started
- structlog documentation

### Week 19–20: Tracing + Logging + Metrics

**Issues:**
- `feat(obs): add Langfuse service to Docker Compose`
- `feat(obs): instrument LLM calls with Langfuse traces and spans`
- `feat(obs): instrument LangGraph nodes with Langfuse`
- `feat(obs): add OpenTelemetry instrumentation to FastAPI`
- `feat(obs): replace print statements with structured structlog logging`
- `feat(obs): add NestJS winston structured logging`
- `feat(obs): store per-run metrics in agent_runs table`

### End of Phase 9 Checklist
- [ ] Langfuse is running at http://localhost:3001
- [ ] Every investigation appears as a trace in Langfuse
- [ ] Each LLM call shows: latency, tokens, cost
- [ ] No `print()` statements remain in production code paths

---

## Phase 10: Security Hardening (Weeks 21–22)

**Goal:** The system resists prompt injection. The diagnostic worker is sandboxed.

**What you will read first:**
- Read `docs/explanations/prompt-injection-explained.md` again
- Read `docs/testing/security-tests.md`
- Docker: user namespaces, resource limits, read-only filesystems
- OWASP: LLM Top 10 (2025 version)

### Week 21–22: Prompt Injection Tests + Sandbox

**Issues:**
- `security: add input sanitization middleware to FastAPI`
- `security: add prompt injection test suite with 20 injection scenarios`
- `security: harden diagnostic worker container (non-root, limits, read-only fs)`
- `security: add security test runner script`
- `docs(security): document test results and known limitations`

### End of Phase 10 Checklist
- [ ] 20+ prompt injection tests exist and run
- [ ] At least 90% of injection attempts are correctly blocked
- [ ] Diagnostic worker runs as non-root with resource limits
- [ ] Security test results are documented in the README

---

## Phase 11: Deployment (Weeks 23–24)

**Goal:** Everything runs in Docker with a CI/CD pipeline.

**What you will read first:**
- Docker: multi-stage builds
- Docker Compose: production vs development configuration
- GitHub Actions: workflow syntax
- Kubernetes: Pods, Deployments, Services (official tutorials)

### Week 23–24: Docker + CI/CD + Kubernetes Basics

**Issues:**
- `feat(infra): write production Dockerfiles for all services`
- `ci: set up GitHub Actions CI pipeline with test + build steps`
- `feat(infra): write production docker-compose.prod.yml`
- `feat(infra): write Kubernetes manifests for FastAPI service`
- `feat(infra): configure health checks and readiness probes`
- `docs(infra): write deployment guide in README`

### End of Phase 11 Checklist
- [ ] `docker compose up` starts everything with one command
- [ ] CI runs on every PR (tests must pass to merge)
- [ ] Production Dockerfiles use multi-stage builds
- [ ] At least one service runs in Minikube (local Kubernetes)
- [ ] No secrets in source code or Dockerfiles

---

## Phase 12: Local Inference + Final Polish (Week 25+)

**Goal:** Complete, presentable, deployable project.

**Issues:**
- `feat(llm): add Ollama integration with model switching via env var`
- `feat(frontend): complete incident list, detail, and approval UI`
- `docs: write complete README with architecture, setup, and evaluation results`
- `docs: record demo walkthrough document`
- `chore: clean up dead code, TODO comments, and debug prints`
- `chore: write CHANGELOG.md`
- `chore: tag v1.0.0 release`

### End of Phase 12 Checklist
- [ ] A stranger can clone the repo, run `docker compose up`, and use the app
- [ ] README has: architecture diagram, setup steps, evaluation results, known limitations
- [ ] All issues are closed
- [ ] v1.0.0 release is tagged on GitHub
- [ ] You can describe the entire system in a 10-minute technical conversation

---

## Milestone Summary

| Milestone | Week | Deliverable |
|---|---|---|
| M0: Foundation | 1 | Environment + repo + project structure |
| M1: App API | 3 | NestJS incidents API with auth |
| M2: AI Service | 5 | FastAPI running with PostgreSQL |
| M3: Knowledge | 7 | Documents ingested, retrieval working |
| M4: LLM | 9 | Structured incident classification |
| M5: Agent | 12 | Full investigation workflow |
| M6: Tools | 14 | Agent calling MCP diagnostic tools |
| M7: Approval | 16 | Human-gated action execution |
| M8: Evaluation | 18 | 50+ tests with published metrics |
| M9: Observability | 20 | Full Langfuse tracing |
| M10: Security | 22 | Prompt injection resistance |
| M11: Deployment | 24 | Docker + CI/CD working |
| M12: Complete | 25+ | Full platform, v1.0.0 |

---

## When You Fall Behind

You will fall behind. Everyone does.

**Rules for catching up:**
1. Never skip the Phase N checkpoint criteria to rush into Phase N+1
2. If a phase takes twice as long as planned, that is information — not failure. Write why in a sprint retrospective note.
3. The minimum portfolio version (Phases 1–7) is still a strong project. Finish that first.
4. Do not reduce test coverage to go faster. That debt compounds.

**If a specific technology is blocking you:**
- Spend one full day reading the official documentation (not tutorials, not Stack Overflow — the official docs)
- Build the simplest possible version of the thing in isolation, separate from the main project
- Understand it before integrating it

**If you are stuck for more than 2 days on one thing:**
- Write exactly what you have tried and what the error says
- Read the error message one word at a time
- Check if the library version matches the documentation you are reading
- Look for the exact error message in the library's GitHub issues
