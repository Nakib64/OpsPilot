# What is LangGraph?

## Simple Explanation

LangGraph is a Python library for building **stateful, multi-step AI workflows**. It lets you define your agent as a graph — a set of nodes (steps) connected by edges (transitions) — where the full state of the workflow is tracked and persisted.

Think of it like a state machine that uses LLMs as some of its transitions.

---

## Why Not Just Call the LLM Directly?

For simple one-shot questions: calling the LLM directly is fine.

For OpsPilot's investigation workflow, you need:
1. Multiple sequential steps (classify → search → analyze → report)
2. Conditional routing (don't investigate if confidence is too low)
3. State that persists between steps (retrieval results available to analysis step)
4. Pausing mid-workflow for human input (approval)
5. Resuming after the human responds
6. Retrying a step if it fails

None of this is possible with a simple LLM call. LangGraph handles all of it.

---

## Core Concepts

### StateGraph

```python
from langgraph.graph import StateGraph

graph = StateGraph(YourStateModel)
```

A `StateGraph` takes a state model (a Pydantic model or TypedDict) that defines what information flows through the entire workflow.

### Nodes

A node is a function that:
- Receives the current state
- Does some work (call an LLM, search a database, call a tool)
- Returns a dict of fields to update in the state

```python
async def classify_incident(state: AgentState) -> dict:
    # state has: ticket_content, incident_id, ...
    result = await call_llm(state.ticket_content)
    return {"classification": result}  # only return what changed
```

### Edges

An edge tells LangGraph what node to go to next.

```python
graph.add_edge("classify_incident", "search_knowledge")  # always go here next
```

### Conditional Edges

A conditional edge calls a function to decide where to go next.

```python
def route_after_classify(state: AgentState) -> str:
    if state.classification.confidence < 0.4:
        return "ask_for_more_info"
    return "search_knowledge"

graph.add_conditional_edges(
    "classify_incident",
    route_after_classify,
    {"ask_for_more_info": "ask_for_more_info", "search_knowledge": "search_knowledge"}
)
```

### Checkpointing

LangGraph can save the state to a database after every node. This means:
- The workflow survives service restarts
- You can inspect state at any step (great for debugging)
- Interrupts work (the state is saved while waiting for human input)

```python
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

checkpointer = await AsyncPostgresSaver.from_conn_string(DATABASE_URL)
graph = StateGraph(AgentState)
# ... add nodes and edges
compiled = graph.compile(checkpointer=checkpointer)
```

---

## The Human-in-the-Loop Pattern

LangGraph's `interrupt()` function pauses a workflow and waits for external input:

```python
from langgraph.types import interrupt

async def propose_action(state: AgentState) -> dict:
    # Create the approval record in NestJS
    approval_id = await create_approval(state.action_proposal)
    
    # Pause here — state is saved to PostgreSQL
    # Workflow does nothing until someone calls resume
    human_decision = interrupt({"approval_id": approval_id})
    
    # This line only runs AFTER resume is called
    return {"approval_status": human_decision["status"]}
```

**To resume:**
```python
await compiled_graph.ainvoke(
    None,  # no new input, just continuing
    config={"configurable": {"thread_id": workflow_id}},
    interrupt_config={"resume_value": {"status": "APPROVED"}}
)
```

---

## OpsPilot's LangGraph Workflow (Summary)

```
classify_incident
        ↓ (confidence ≥ 0.4)
search_knowledge
        ↓
call_tools (MCP)
        ↓
analyze_findings
        ↓
draft_report
        ↓ (severity HIGH/CRITICAL AND hypothesis_confidence ≥ 0.6)
propose_action
        ↓ ⏸ INTERRUPT (wait for human)
        ↓ (after APPROVED)
execute_action
        ↓
verify_outcome
        ↓
update_incident
        ↓
END
```

For the full diagram and node implementations, see `docs/architecture/agent-workflow.md`.

---

## LangGraph vs Alternatives

| Framework | Good for | Not good for |
|---|---|---|
| LangGraph | Stateful, controllable, interruptible workflows | Rapid prototyping of simple chains |
| LangChain Chains | Simple linear pipelines | Conditional routing, state persistence |
| CrewAI | Multi-agent coordination | Single-workflow control, audit trails |
| AutoGen | Research, multi-agent conversation | Predictable, auditable production systems |
| Custom state machine | Full control | Reinventing what LangGraph already provides |

For OpsPilot, LangGraph is the right choice because:
- The workflow has conditional routing
- It needs human interrupts
- State must persist across service restarts
- Each step must be individually debuggable

---

## Common LangGraph Mistakes

1. **Returning the full state from a node** — Nodes should return only the fields that changed, not a copy of the entire state
2. **Not setting up the checkpointer** — Without a checkpointer, interrupts don't work and state is lost on restart
3. **Forgetting `await`** — LangGraph nodes are async; forgetting `await` causes silent failures
4. **Building a multi-agent swarm just because you can** — Start with one graph. Add complexity only when needed.
