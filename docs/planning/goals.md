# Project Goals

## Primary Goal

Build a production-quality, AI-powered incident response platform that serves as the central portfolio project demonstrating skills in:

- AI agent engineering
- Backend systems (Python + TypeScript)
- Infrastructure and deployment
- Security and evaluation

---

## Learning Objectives by Category

### Python & Backend Engineering
- [ ] Write idiomatic Python with type hints
- [ ] Build REST APIs with FastAPI and Pydantic validation
- [ ] Handle async programming with `asyncio`
- [ ] Work with PostgreSQL through SQLAlchemy ORM
- [ ] Understand database migrations with Alembic

### AI & LLM Integration
- [ ] Call hosted LLM APIs with structured output
- [ ] Implement function/tool calling with schema validation
- [ ] Understand token limits, context windows, and prompt design
- [ ] Compare hosted vs locally-hosted models (Ollama)

### RAG (Retrieval-Augmented Generation)
- [ ] Chunk and embed documents correctly
- [ ] Store and query vectors with pgvector
- [ ] Design retrieval that returns relevant, not just similar, content
- [ ] Cite sources in agent responses

### Agent Orchestration (LangGraph)
- [ ] Build a stateful agent workflow with nodes and edges
- [ ] Handle conditional routing based on agent decisions
- [ ] Implement retry logic and error handling
- [ ] Persist workflow state across interruptions

### MCP (Model Context Protocol)
- [ ] Understand what MCP is and why it exists
- [ ] Build an MCP server that exposes tools
- [ ] Connect the LangGraph agent to MCP tools
- [ ] Enforce tool permissions at the server level

### Human-in-the-Loop
- [ ] Interrupt an agent workflow and wait for human input
- [ ] Design a secure approval interface
- [ ] Prevent the model from bypassing approval
- [ ] Resume the workflow after approval or rejection

### Evaluation
- [ ] Build a dataset of incident test cases
- [ ] Write automated evaluation scripts
- [ ] Measure: classification accuracy, retrieval quality, tool selection, approval compliance
- [ ] Understand what hallucination means in this context and test for it

### Observability
- [ ] Instrument the FastAPI service with OpenTelemetry
- [ ] Trace LangGraph agent runs with Langfuse
- [ ] Track token usage and cost per incident
- [ ] Alert on latency and error rate thresholds

### Security
- [ ] Understand prompt injection and test for it
- [ ] Enforce least-privilege tool access
- [ ] Sandbox the diagnostic worker
- [ ] Separate model decisions from backend authorization

### NestJS (Deepen Existing Skills)
- [ ] Design a clean module structure for a complex application
- [ ] Implement JWT authentication and RBAC
- [ ] Build approval workflow APIs
- [ ] Write integration tests with Jest and Supertest

### Infrastructure & Deployment
- [ ] Containerize all services with Docker
- [ ] Write a Docker Compose file for local development
- [ ] Set up GitHub Actions CI/CD pipeline
- [ ] Understand Kubernetes fundamentals

---

## Portfolio Goals

By the end of this project, the GitHub repository should demonstrate:

### 1. Code Quality
- Clean, readable, well-commented code
- Consistent naming conventions and project structure
- No copy-pasted AI code you don't understand

### 2. System Thinking
- Clear separation of concerns between services
- Explicit data flow between components
- Thoughtful API design

### 3. AI Engineering Depth
- Not just "I called the OpenAI API"
- Shows understanding of agent state, tool constraints, evaluation, observability

### 4. Reliability Mindset
- Tests exist and pass
- Errors are handled, not ignored
- Edge cases are documented even when not fully handled

### 5. Security Awareness
- Approval cannot be bypassed by the model
- Diagnostic tools have explicit permission scopes
- Sensitive credentials are never in source code

### 6. Measurability
- Evaluation results are published in the README
- Numbers are real, not invented

---

## Career Target

**Role:** AI Systems Engineer — Agentic AI & Infrastructure

**Why OpsPilot fits:**
- Demonstrates full-stack AI platform engineering (not just model calling)
- Shows understanding of reliability, security, and evaluation
- Proves ability to build systems, not just prototypes
- Covers Python + TypeScript, two languages expected at this level

---

## What "Done" Looks Like

The project is complete when:

1. A user can submit an incident ticket through the UI
2. The agent investigates using knowledge search and diagnostic tools
3. An investigation report is generated with evidence and sources cited
4. A proposed action is surfaced and requires human approval
5. After approval, the action executes against a simulated environment
6. The system verifies the outcome and updates the incident
7. An audit log captures the full decision chain
8. The evaluation suite runs against 50+ test cases and reports metrics
9. All services run via Docker Compose with one command
10. A CI/CD pipeline runs tests on every pull request
11. The README explains every component and how to run it

---

## What "Done" Does NOT Look Like

- A chatbot that answers questions from PDFs
- A collection of unrelated AI demos
- A project with technologies listed on the README but not actually used
- An application where you cannot explain what any file does
- Evaluation metrics you invented rather than measured
