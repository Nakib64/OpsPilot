# LangGraph Agent Workflow

## Overview

The OpsPilot agent is a **stateful, interruptible workflow** built with LangGraph. It is not a conversational agent that answers questions in a loop. It is a **workflow engine** that moves through defined states to investigate an incident and produce a verifiable outcome.

---

## Why LangGraph Instead of Simple Chains?

| Need | Simple Chain | LangGraph |
|---|---|---|
| State persists across steps | ✗ | ✓ |
| Conditional routing | Awkward | ✓ |
| Interrupt and resume | ✗ | ✓ |
| Human-in-the-loop checkpoint | ✗ | ✓ |
| Debuggable step-by-step | Limited | ✓ |
| Retry on failure | Manual | ✓ |

---

## Workflow State Schema

The entire workflow operates on a single state object that is updated at each node.

```python
from typing import Optional, List
from pydantic import BaseModel
from enum import Enum

class Severity(str, Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"

class IncidentClassification(BaseModel):
    category: str                    # e.g. "API Performance"
    severity: Severity
    affected_service: str            # e.g. "payment-api"
    confidence: float                # 0.0 to 1.0
    reasoning: str

class RetrievedDocument(BaseModel):
    chunk_id: str
    content: str
    source: str
    relevance_score: float

class ToolResult(BaseModel):
    tool_name: str
    success: bool
    data: dict
    executed_at: str

class Finding(BaseModel):
    statement: str
    evidence_type: str               # "TOOL_DATA" | "DOCUMENT" | "INFERENCE"
    source: str
    confidence: float

class ActionProposal(BaseModel):
    action_type: str                 # e.g. "rollback_deployment"
    target: str                      # e.g. "payment-api-staging"
    params: dict
    reason: str
    expected_outcome: str

class AgentState(BaseModel):
    # Input
    incident_id: str
    ticket_content: str

    # Classification
    classification: Optional[IncidentClassification] = None

    # Knowledge retrieval
    retrieved_documents: List[RetrievedDocument] = []
    retrieval_queries: List[str] = []

    # Tool execution
    tool_results: List[ToolResult] = []
    tools_called: List[str] = []

    # Analysis
    findings: List[Finding] = []
    hypothesis: Optional[str] = None
    hypothesis_confidence: float = 0.0

    # Report
    report: Optional[dict] = None

    # Action
    action_proposal: Optional[ActionProposal] = None
    approval_id: Optional[str] = None
    approval_status: Optional[str] = None  # PENDING | APPROVED | REJECTED

    # Execution
    execution_result: Optional[dict] = None
    verification_result: Optional[dict] = None

    # Metadata
    errors: List[str] = []
    retry_count: int = 0
    max_retries: int = 3
```

---

## Workflow Graph

```
                     ┌─────────────────┐
                     │  START          │
                     │  (incident_id)  │
                     └────────┬────────┘
                              │
                     ┌────────▼────────┐
                     │ classify_       │
                     │ incident        │  → LLM call
                     │                 │  → IncidentClassification
                     └────────┬────────┘
                              │
              ┌───────────────▼───────────────┐
              │  ROUTE: should_investigate?    │
              └───┬───────────────────────────┘
                  │ YES                    NO (too vague)
                  │                       │
         ┌────────▼────────┐    ┌─────────▼────────┐
         │ search_knowledge│    │ request_more_info │
         │                 │    │                   │
         │ → RAG queries   │    │ → END (ask user)  │
         │ → top-k docs    │    └───────────────────┘
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ call_tools      │
         │                 │  → up to 5 MCP tool calls
         │ → health check  │  → results added to state
         │ → deployments   │
         │ → error logs    │
         │ → db metrics    │
         │ → incident hist │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ analyze_findings│
         │                 │  → LLM call
         │ → synthesize    │  → findings list
         │   docs + tools  │  → hypothesis
         │ → form hypothesis│
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ draft_report    │
         │                 │  → LLM call
         │ → structured    │  → structured JSON report
         │   investigation │  → with cited evidence
         │   report        │
         └────────┬────────┘
                  │
              ┌───▼──────────────────────────────────┐
              │  ROUTE: should_propose_action?        │
              │  (severity HIGH/CRITICAL               │
              │   AND hypothesis confidence > 0.6)    │
              └────┬─────────────────────────────────┘
                   │ YES                      NO
                   │                          │
          ┌────────▼─────────┐      ┌─────────▼──────────┐
          │ propose_action   │      │ finalize_report     │
          │                  │      │ (no action needed)  │
          │ → ActionProposal │      │ → END               │
          │ → write to DB    │      └────────────────────┘
          │ → notify NestJS  │
          └────────┬─────────┘
                   │
          ┌────────▼─────────┐
          │  ⏸ INTERRUPT      │  ← Workflow pauses here
          │  (human approval) │  ← Waits for NestJS webhook
          └────────┬─────────┘
                   │ RESUME (after approval/rejection)
                   │
              ┌────▼──────────────────────────┐
              │  ROUTE: approved or rejected?  │
              └────┬──────────────────────────┘
                   │ APPROVED          REJECTED
                   │                   │
          ┌────────▼─────────┐  ┌──────▼───────────────┐
          │ execute_action   │  │ finalize_rejected     │
          │                  │  │                       │
          │ → call restricted│  │ → update incident     │
          │   diagnostic     │  │   "No action taken"   │
          │   worker         │  │ → END                 │
          └────────┬─────────┘  └──────────────────────┘
                   │
          ┌────────▼─────────┐
          │ verify_outcome   │
          │                  │  → poll service health
          │ → check metrics  │  → compare before/after
          │ → 3 attempts     │
          └────────┬─────────┘
                   │
          ┌────────▼─────────┐
          │ update_incident  │
          │                  │  → write final status
          │ → notify NestJS  │  → write audit log
          │ → write outcome  │  → END
          └──────────────────┘
```

---

## Node Implementations (Python pseudocode)

### `classify_incident`

```python
async def classify_incident(state: AgentState) -> AgentState:
    prompt = build_classification_prompt(state.ticket_content)
    
    response = await llm.ainvoke(
        prompt,
        response_format=IncidentClassification
    )
    
    state.classification = response
    return state
```

**Expected output:**
```json
{
  "category": "API Performance",
  "severity": "HIGH",
  "affected_service": "payment-api",
  "confidence": 0.85,
  "reasoning": "The ticket describes slow API responses affecting customers..."
}
```

---

### `search_knowledge`

```python
async def search_knowledge(state: AgentState) -> AgentState:
    # Generate multiple queries for better retrieval
    queries = generate_retrieval_queries(state.classification, state.ticket_content)
    state.retrieval_queries = queries
    
    all_chunks = []
    for query in queries:
        chunks = await vector_search(query, top_k=5, service_filter=state.classification.affected_service)
        all_chunks.extend(chunks)
    
    # Deduplicate and re-rank
    state.retrieved_documents = deduplicate_and_rerank(all_chunks, top_k=10)
    return state
```

---

### `call_tools`

```python
async def call_tools(state: AgentState) -> AgentState:
    service = state.classification.affected_service
    
    # Always call these for HIGH/CRITICAL incidents
    tools_to_call = [
        ("get_service_health", {"service_name": service}),
        ("get_deployment_history", {"service_name": service, "hours": 2}),
        ("get_error_logs", {"service_name": service, "minutes": 30}),
        ("search_incident_history", {"query": state.ticket_content}),
    ]
    
    # Add database metrics if the docs suggest a DB issue
    if should_check_database(state.retrieved_documents):
        tools_to_call.append(("get_database_metrics", {"database_name": "postgres-primary"}))
    
    for tool_name, params in tools_to_call:
        result = await mcp_client.call_tool(tool_name, params)
        state.tool_results.append(ToolResult(tool_name=tool_name, **result))
        state.tools_called.append(tool_name)
    
    return state
```

---

## Conditional Routing

```python
def should_investigate(state: AgentState) -> str:
    """Route after classification."""
    if state.classification.confidence < 0.4:
        return "request_more_info"
    return "search_knowledge"

def should_propose_action(state: AgentState) -> str:
    """Route after report drafting."""
    if (
        state.classification.severity in [Severity.HIGH, Severity.CRITICAL]
        and state.hypothesis_confidence >= 0.6
        and state.action_proposal is not None
    ):
        return "propose_action"
    return "finalize_report"

def after_approval(state: AgentState) -> str:
    """Route after human decision."""
    if state.approval_status == "APPROVED":
        return "execute_action"
    return "finalize_rejected"
```

---

## Interrupts and Resumption

LangGraph supports `interrupt()` to pause a workflow and resume it later.

```python
from langgraph.types import interrupt

async def propose_action(state: AgentState) -> AgentState:
    # Write approval to NestJS
    approval_id = await nestjs_client.create_approval(state.action_proposal)
    state.approval_id = approval_id
    
    # Pause workflow — LangGraph saves state to checkpoint
    human_decision = interrupt({
        "type": "approval_required",
        "approval_id": approval_id,
        "action": state.action_proposal.dict()
    })
    
    # This line only runs AFTER the workflow is resumed
    state.approval_status = human_decision["status"]
    return state
```

**Resumption (called by FastAPI endpoint when NestJS sends webhook):**

```python
# Resume the workflow with the human decision
await graph.ainvoke(
    {"approval_status": "APPROVED"},
    config={"configurable": {"thread_id": workflow_id}},
    interrupt_config={"resume_value": {"status": "APPROVED"}}
)
```

---

## Error Handling and Retries

Each node includes error handling:

```python
async def call_tools(state: AgentState) -> AgentState:
    try:
        # ... tool calls
    except MCPError as e:
        state.errors.append(f"Tool call failed: {e}")
        # Continue without tool results rather than failing entirely

async def draft_report(state: AgentState) -> AgentState:
    for attempt in range(state.max_retries):
        try:
            # ... LLM call
            return state
        except LLMError as e:
            if attempt == state.max_retries - 1:
                state.errors.append(f"Report generation failed after {state.max_retries} attempts")
                raise
            await asyncio.sleep(2 ** attempt)  # Exponential backoff
```

---

## State Persistence

LangGraph uses a checkpointer to persist state. We use the PostgreSQL checkpointer:

```python
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

checkpointer = AsyncPostgresSaver.from_conn_string(DATABASE_URL)

graph = StateGraph(AgentState)
# ... add nodes and edges
compiled_graph = graph.compile(checkpointer=checkpointer)
```

This means:
- Workflow state survives service restarts
- You can inspect the state of any workflow at any point
- The human approval interrupt persists until someone responds
