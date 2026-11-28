# Phase 5: Agent Workflow (LangGraph)

**Duration:** Weeks 10–12 (15 working days)  
**GitHub Milestone:** `Phase 5 — Agent Workflow`  
**Release Tag on Completion:** `v0.5.0`  
**Label:** `phase-05`  
**Goal:** Build a stateful, persistent LangGraph `StateGraph` that orchestrates incident classification, multi-query RAG retrieval, grounded analysis, and report drafting — surviving service restarts via PostgreSQL checkpointing.

> **Pacing Note:** This phase gets 3 full weeks. Spend Week 10 reading LangGraph documentation carefully and testing individual nodes before wiring the graph.

---

## Scope & Boundaries

**In this phase:**
- `AgentState` Pydantic schema (`src/agent/state.py`)
- 4 standalone async nodes (`classify_incident`, `search_knowledge`, `analyze_findings`, `draft_report`) + `request_more_info` end path
- Conditional routing (`should_investigate`: confidence `< 0.4` stops early)
- PostgreSQL persistence via `AsyncPostgresSaver` (`langgraph-checkpoint-postgres`)
- FastAPI `POST /agent/investigate` (background task) and `GET /agent/status/:workflow_id`
- NestJS `POST /incidents` integration triggering FastAPI investigation automatically and recording `agent_runs`

**Explicitly NOT in this phase:**
- No MCP external diagnostic tools yet (that is Phase 6)
- No human-in-the-loop `interrupt()` / action execution yet (Phase 7)

---

## Read Before Writing Code

1. LangGraph Official Docs: *Quickstart*, *Graph API / Concepts (State, Nodes, Edges)* (`langchain-ai.github.io/langgraph`)
2. LangGraph How-to Guides: *Persistence (Postgres Checkpointer)* and *Conditional Edges*
3. `docs/explanations/what-is-langgraph.md`
4. `docs/architecture/agent-workflow.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 10 (Sprint 9): State Schema & Individual Nodes
1. **Issue #1 — Define `AgentState` Schema** (`feature/phase-05-agent-state`)
   - Implement `AgentState` Pydantic model in `src/agent/state.py` covering inputs, classification, retrieved documents, findings, hypothesis, report, errors, and node tracking.
2. **Issue #2 — Implement `classify_incident` & `search_knowledge` Nodes** (`feature/phase-05-nodes-part1`)
   - Write nodes returning *partial update dicts*. In `search_knowledge`, generate 3–4 complementary queries, call `vector_search`, deduplicate by `chunk_id`, and keep top 10 by relevance.
3. **Issue #3 — Implement `analyze_findings`, `draft_report` & `request_more_info` Nodes** (`feature/phase-05-nodes-part2`)
   - Write remaining nodes and test each node function directly in unit tests before building the graph.

### Week 11 (Sprint 10): Graph Wiring, Postgres Checkpointing & API
4. **Issue #4 — Wire `StateGraph` & Conditional Routing** (`feature/phase-05-stategraph`)
   - Define `should_investigate` conditional edge (`confidence >= 0.4` → `search_knowledge`, else → `request_more_info` → `END`), compile graph.
5. **Issue #5 — Configure `AsyncPostgresSaver` Checkpointer** (`feature/phase-05-checkpointer`)
   - Set up `AsyncPostgresSaver` inside FastAPI `lifespan` (`await checkpointer.setup()`), compile graph once onto `app.state.graph`.
6. **Issue #6 — `POST /agent/investigate` & `GET /agent/status/:workflow_id`** (`feature/phase-05-agent-endpoints`)
   - Trigger investigation via FastAPI `BackgroundTasks` returning `workflow_id` immediately; expose status endpoint reading `graph.aget_state(config)`.

### Week 12 (Sprint 11): NestJS Integration & Persistence Tests
7. **Issue #7 — Trigger Investigation from NestJS `POST /incidents`** (`feature/phase-05-nestjs-trigger`)
   - When a ticket is created in NestJS, call FastAPI `POST /agent/investigate`, record the `agent_runs` row, and transition incident status `NEW` → `INVESTIGATING`.
8. **Issue #8 — Workflow & Restart Persistence Integration Tests** (`test/phase-05-langgraph-tests`)
   - Verify full trajectory (`classify → search → analyze → report`), low-confidence early exit (`confidence < 0.4`), and checkpoint inspection/survival across graph re-instantiation.

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
ai-service/src/
├── agent/
│   ├── __init__.py
│   ├── state.py                  # AgentState Pydantic model
│   ├── nodes.py                  # async node functions (or nodes/ folder per node)
│   ├── routing.py                # should_investigate(state) -> str
│   └── graph.py                  # create_compiled_graph(checkpointer)
└── routers/
    └── agent.py                  # POST /agent/investigate, GET /agent/status/{workflow_id}
```

### Graph Flow (Phase 5 Version)
```
START → classify_incident → [confidence >= 0.4 ?]
                              ├── YES → search_knowledge → analyze_findings → draft_report → END
                              └── NO  → request_more_info → END
```

### Key Implementation Rules (Write Manually)
1. **Return only changed fields:** Every node receives `state: AgentState` and returns a plain `dict` containing only keys updated by that node (e.g., `return {"classification": result, "current_node": "classify_incident"}`). Never mutate and return the entire object carelessly.
2. **Thread IDs are mandatory:** Always pass `config={"configurable": {"thread_id": workflow_id}}` when calling `ainvoke` or `aget_state`.
3. **Resilience inside BackgroundTasks:** Uncaught exceptions inside a `BackgroundTask` don't return HTTP 500 to the already-completed POST request! Wrap the background runner in `try/except`, record errors into `agent_runs.status = 'FAILED'`, and notify NestJS on failure.
4. **Edge cases to handle:**
   - What if `search_knowledge` finds `0` documents above `min_score`? Do not crash — pass empty docs note so `analyze_findings` explicitly marks hypothesis confidence low and states lack of KB evidence.
   - What if `GET /agent/status/{unknown_id}` is called? Return `404 Not Found` cleanly when checkpoint state is empty.

---

## Manual Verification & Debugging Playbook

1. Create an incident via NestJS `POST /incidents` with a clear payment slowdown ticket.
2. Poll `GET /agent/status/{workflow_id}` → watch `current_node` advance and `has_report` become `true`.
3. Inspect checkpoints in Python/psql: query LangGraph's `checkpoints` table or run a short inspection script using `graph.aget_state_history(config)` to print every step's state snapshot.
4. Submit a vague ticket (`"things are weird"`) → verify `should_investigate` routes to `request_more_info` and does NOT run `search_knowledge`.

**Common Manual-Coding Pitfalls:**
- `AsyncPostgresSaver` connection pool closing prematurely or using `psycopg` vs `asyncpg`: check the exact `langgraph-checkpoint-postgres` docs version installed (`psycopg_pool.AsyncConnectionPool` with `autocommit=True` is commonly required by LangGraph's Postgres saver). Read the official docs for your exact package version!
- Sharing one `thread_id` across two different runs: always generate a fresh UUID per run so states never collide.

---

## End-of-Phase Definition of Done & Release

- [ ] All 8 Phase 5 issues closed and merged via PRs
- [ ] Full 4-node workflow executes end-to-end and saves report to PostgreSQL
- [ ] Low-confidence tickets exit cleanly via `request_more_info`
- [ ] Checkpoints persist in PostgreSQL across FastAPI container restarts
- [ ] NestJS automatically initiates agent runs when tickets are submitted
- [ ] Update `CHANGELOG.md` under `[0.5.0]` and tag `v0.5.0`
