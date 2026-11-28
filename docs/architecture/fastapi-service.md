# Architecture: FastAPI AI Service

## Purpose

The FastAPI AI service is the **AI engineering layer** of OpsPilot. It handles everything in the Python/AI ecosystem: LangGraph agent workflow, RAG, LLM calls, MCP tool integration, evaluation, and AI-specific observability.

---

## Module Structure

```
ai-service/src/
├── main.py                       ← FastAPI app + router registration
├── config.py                     ← Pydantic settings (env vars)
├── database.py                   ← SQLAlchemy async engine + session
│
├── agent/
│   ├── graph.py                  ← LangGraph StateGraph definition
│   ├── state.py                  ← AgentState Pydantic model
│   ├── nodes.py                  ← Node implementations
│   └── routing.py                ← Conditional edge functions
│
├── knowledge/
│   ├── chunker.py                ← Document chunking
│   ├── embedder.py               ← Embedding API calls
│   └── search.py                 ← Vector search queries
│
├── llm/
│   ├── client.py                 ← LLM call wrapper + retry logic
│   ├── models.py                 ← Pydantic output models
│   └── prompts.py                ← Prompt builder functions
│
├── mcp/
│   └── client.py                 ← MCP client configuration
│
├── clients/
│   └── nestjs_client.py          ← HTTP client for NestJS callbacks
│
└── routers/
    ├── health.py                 ← GET /health
    ├── agent.py                  ← POST /agent/investigate, /agent/resume
    ├── knowledge.py              ← POST /knowledge/search
    └── analysis.py               ← POST /analysis/classify (Phase 4 standalone endpoint)
```

---

## Startup Sequence

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Build LangGraph graph with checkpointer
    app.state.graph = await build_graph()
    
    # Initialize database connection pool
    await database.connect()
    
    yield
    
    # Cleanup
    await database.disconnect()

app = FastAPI(lifespan=lifespan)
```

---

## Key Design Decisions

1. **Background tasks for agent runs** — Investigation runs in a `BackgroundTask` so the POST `/agent/investigate` endpoint returns immediately with a `workflow_id`. The client polls status.

2. **Shared graph instance** — The compiled LangGraph graph is built once at startup and stored in `app.state.graph`. Building it per-request is expensive.

3. **Async everywhere** — All database calls, LLM calls, and tool calls use `asyncio`. Synchronous blocking calls in async code cause performance problems.

4. **Pydantic for all LLM outputs** — Never use raw JSON from LLM without Pydantic validation. If the model returns invalid data, Pydantic raises an error that the LLM client wrapper handles.

5. **Langfuse tracing** — Every LLM call is wrapped in a Langfuse trace/span for observability.

---

## Background Task Pattern

```python
@router.post("/investigate")
async def start_investigation(
    request: InvestigateRequest,
    background_tasks: BackgroundTasks,
    graph = Depends(get_graph),
):
    workflow_id = str(uuid.uuid4())
    background_tasks.add_task(run_workflow, graph, request, workflow_id)
    return {"workflow_id": workflow_id, "status": "started"}

async def run_workflow(graph, request, workflow_id):
    try:
        await graph.ainvoke(
            {"incident_id": request.incident_id, "ticket_content": request.ticket_content},
            config={"configurable": {"thread_id": workflow_id}},
        )
        await nestjs_client.notify_complete(workflow_id)
    except Exception as e:
        await nestjs_client.notify_error(workflow_id, str(e))
```
