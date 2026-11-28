# What is Human-in-the-Loop?

## Simple Explanation

Human-in-the-loop (HITL) means that at certain points in an AI workflow, the system pauses and waits for a human to review and approve before continuing.

It is not the same as a human reviewing the AI's work after the fact. The human's decision is required **before** the AI can proceed to the next step.

---

## Why It Matters for Agentic AI

When an AI agent can take actions in the world (not just answer questions), human oversight becomes critical:

**Without HITL:**
```
User: "Payment API is slow"
Agent: *automatically rolls back the deployment*
Result: Maybe correct. Maybe a disaster. No human reviewed it.
```

**With HITL:**
```
User: "Payment API is slow"
Agent: "I believe the deployment at 03:12 caused this. I recommend rollback."
Human: *reviews the evidence*
Human: "Approved."
Agent: *executes rollback*
Result: A human made the decision. The AI did the investigation and execution.
```

The agent still provides enormous value (it did the investigation in 15 seconds instead of 15 minutes), but a human made the consequential decision.

---

## Why This Is a Security Design, Not Just a UX Feature

If the agent could approve its own actions:
1. A wrong hypothesis leads to an automatic bad action
2. A prompt injection attack that manipulates the agent's reasoning leads to an automatic bad action
3. There is no accountability — no record of a human decision

By requiring human approval and enforcing it at the backend level, OpsPilot ensures:
- The AI's reasoning is always reviewed before consequences
- Authorization is a backend concern, not a model concern
- Every consequential action has an accountable human decision on record

---

## How It Works in LangGraph

LangGraph has built-in support for human-in-the-loop through the `interrupt()` function.

```python
from langgraph.types import interrupt

async def propose_action(state: AgentState) -> dict:
    # 1. Write the proposal to the database (through NestJS)
    approval_id = await create_approval(state.action_proposal)
    
    # 2. Pause the workflow here
    # LangGraph saves the entire state to PostgreSQL
    # The workflow does nothing until resume() is called
    human_response = interrupt({"approval_id": approval_id})
    
    # 3. Resume happens here (after a human approves or rejects)
    # human_response contains whatever data was passed to resume()
    return {"approval_status": human_response["status"]}
```

**Key point:** The workflow state is saved to PostgreSQL. Even if the FastAPI service restarts, the workflow continues from where it paused.

---

## The Complete Loop

```
1. Agent workflow reaches decision point
2. LangGraph: interrupt() — workflow freezes, state saved
3. FastAPI → NestJS: "pending approval for incident X"
4. NestJS: creates approval record (status: PENDING)
5. Frontend: shows approval card to engineer
6. Engineer: reviews evidence, clicks Approve
7. NestJS: marks approval (status: APPROVED), writes audit log
8. NestJS → FastAPI: "resume workflow {workflow_id}"
9. FastAPI: resumes LangGraph workflow
10. Agent: execute_action node verifies approval with NestJS
11. Agent: executes action if confirmed
```

---

## What Makes OpsPilot's HITL Secure

Most tutorials show HITL as a UI feature. OpsPilot treats it as a security boundary:

| Property | How enforced |
|---|---|
| Agent cannot approve itself | Approval endpoint requires human User JWT |
| Agent verifies before every execution | execute_action re-checks NestJS before calling worker |
| Approval is single-use | NestJS marks as decided after first response |
| Every decision is audited | Audit log written on approve/reject |
| State survives restarts | LangGraph checkpoint in PostgreSQL |

---

## Real-World Analogies

**Medical diagnosis:** An AI system can analyze scans and identify patterns. A doctor approves the diagnosis before treatment begins.

**Financial trading:** An AI can identify trading opportunities. A human reviews the trade before it executes (for large trades).

**Code deployment:** A CI/CD pipeline can build and test code. A human approves the production deployment.

OpsPilot's approval workflow is the same concept applied to IT operations.

---

## When to Skip HITL

Not every AI action needs human approval. HITL adds latency and requires human availability.

**Always require approval:**
- Destructive or hard-to-reverse actions (rollbacks, restarts, data deletion)
- Actions affecting production systems
- Actions affecting customers

**Can skip approval:**
- Read-only diagnostic actions (health checks, log retrieval)
- Actions that only affect isolated test environments
- Low-risk, fully reversible actions with high confidence

OpsPilot's current design requires approval for all execution actions. A future enhancement could add a risk-scoring system that skips approval for sufficiently low-risk actions.
