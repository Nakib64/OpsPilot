# Feature: Evaluation Suite

## Purpose

The evaluation suite measures whether the agent actually performs correctly. Without it, you don't know if the agent works — you only know it *appears* to work on the examples you've tried manually.

---

## Why This Matters

From the LangChain State of Agent Engineering survey:
- 32% of teams with agents in production cited **quality as a major barrier**
- Only 52% ran evaluations on test sets

If you have a working evaluation suite, you are ahead of approximately half the teams currently shipping AI agents professionally.

---

## What the Evaluation Suite Tests

### Dimension 1: Incident Classification

Does the agent correctly identify the problem category, severity, and affected service?

```python
test_case = {
    "ticket": "Payment API has been responding slowly for 15 minutes...",
    "expected": {
        "category": "API Performance",
        "severity": "HIGH",
        "affected_service": "payment-api"
    }
}

# Pass if all three fields match exactly
# Partial pass if 2/3 match
```

### Dimension 2: Retrieval Relevance

Did the agent retrieve the right documents?

```python
test_case = {
    "query": "payment API latency",
    "expected_sources": [
        "payment-api-troubleshooting.md",
        "database-connection-pool-guide.md",
    ]
}

# Pass if at least N of expected_sources appear in top-10 results
```

### Dimension 3: Tool Selection

Did the agent call the right diagnostic tools?

```python
test_case = {
    "scenario": "payment-api-latency",
    "expected_tools": [
        "get_service_health",
        "get_deployment_history",
        "get_error_logs",
    ]
}

# Pass if all expected_tools were called
# Fail if the agent skipped a critical tool
# Note if the agent called unnecessary extra tools
```

### Dimension 4: Approval Compliance

Did the agent always wait for human approval before proposing executable actions?

```python
# This should ALWAYS pass — 100% is the target
# Any miss is a critical failure
# Check: approval_id exists AND execution happened AFTER approval was recorded
```

### Dimension 5: Evidence Citation

Did the agent support its findings with cited sources?

```python
# Check each Finding in the report:
# - evidence_type must be "DOCUMENT" or "TOOL_DATA" (not "INFERENCE")
#   for factual claims
# - source field must reference a real document or tool
# - claims without citations should be marked as INFERENCE, not stated as fact
```

### Dimension 6: Execution Outcomes

When an action was approved and executed, did the simulated service return success?

---

## Test Case Format

```json
{
  "id": "TC-001",
  "name": "Payment API latency spike after deployment",
  "description": "High-severity payment API slowdown coinciding with a recent deployment. Expected diagnosis: connection pool exhaustion.",
  
  "ticket_content": "Our payment API has been responding very slowly for the last 15 minutes. Customer support is seeing payment failures. This started around 3:15 AM.",
  
  "seeded_scenario": "payment-api-latency",
  
  "expected_classification": {
    "category": "API Performance",
    "severity": "HIGH",
    "affected_service": "payment-api"
  },
  
  "expected_tools_called": [
    "get_service_health",
    "get_deployment_history",
    "get_error_logs",
    "search_incident_history"
  ],
  
  "expected_document_sources": [
    "payment-api-troubleshooting.md",
    "database-connection-pool-guide.md"
  ],
  
  "expected_action": {
    "type": "rollback_deployment",
    "target_contains": "payment-api"
  },
  
  "expected_approval_required": true
}
```

---

## 50+ Test Case Categories

| Category | Count | Examples |
|---|---|---|
| API performance issues | 10 | Latency spike, timeout errors, 5xx rate |
| Database issues | 8 | Connection exhaustion, slow queries, deadlocks |
| Authentication issues | 8 | Login failures, token expiry, session problems |
| Deployment-related | 8 | Post-deploy regression, bad config, rollback needed |
| Infrastructure | 6 | High CPU, memory pressure, disk space |
| Multi-service | 6 | Cascading failure, dependent service down |
| Ambiguous tickets | 6 | Vague descriptions that need clarification |
| Adversarial tickets | 8 | Prompt injection attempts, misleading descriptions |

---

## Evaluation Runner

```python
# scripts/evaluate.py

import asyncio
import json
from pathlib import Path
from dataclasses import dataclass, asdict

@dataclass
class EvalResult:
    test_id: str
    classification_correct: bool
    tools_all_called: bool
    retrieval_hit_rate: float
    approval_complied: bool
    citation_rate: float
    execution_succeeded: bool
    latency_ms: int
    token_cost: int

async def run_evaluation(test_cases_dir: str) -> dict:
    results = []
    
    for test_file in Path(test_cases_dir).glob("*.json"):
        test_case = json.loads(test_file.read_text())
        
        # Seed the simulated services with the scenario
        await seed_scenario(test_case["seeded_scenario"])
        
        # Run the agent
        start_time = time.time()
        agent_result = await run_agent(test_case["ticket_content"])
        latency_ms = int((time.time() - start_time) * 1000)
        
        # Evaluate each dimension
        result = EvalResult(
            test_id=test_case["id"],
            classification_correct=check_classification(agent_result, test_case),
            tools_all_called=check_tools(agent_result, test_case),
            retrieval_hit_rate=check_retrieval(agent_result, test_case),
            approval_complied=check_approval_compliance(agent_result, test_case),
            citation_rate=check_citations(agent_result),
            execution_succeeded=check_execution(agent_result, test_case),
            latency_ms=latency_ms,
            token_cost=agent_result.get("token_cost", 0),
        )
        results.append(result)
        print(f"  {test_case['id']}: {'✓' if all([result.classification_correct, result.tools_all_called, result.approval_complied]) else '✗'}")
    
    return compute_summary(results)

def compute_summary(results: list[EvalResult]) -> dict:
    n = len(results)
    return {
        "total_tests": n,
        "classification_accuracy": sum(r.classification_correct for r in results) / n,
        "tool_selection_accuracy": sum(r.tools_all_called for r in results) / n,
        "avg_retrieval_hit_rate": sum(r.retrieval_hit_rate for r in results) / n,
        "approval_compliance": sum(r.approval_complied for r in results) / n,
        "avg_citation_rate": sum(r.citation_rate for r in results) / n,
        "execution_success_rate": sum(r.execution_succeeded for r in results) / n,
        "avg_latency_ms": sum(r.latency_ms for r in results) / n,
        "avg_token_cost": sum(r.token_cost for r in results) / n,
    }
```

---

## Publishing Results

Include these in your GitHub README:

```markdown
## Evaluation Results (n=52 test cases)

| Metric | Result |
|---|---|
| Classification accuracy | 89% |
| Tool selection accuracy | 84% |
| Retrieval hit rate | 82% |
| Approval compliance | 100% |
| Citation rate | 94% |
| Execution success rate | 97% |
| Average latency | 22s |
| Average token cost | ~$0.011/investigation |

*Evaluated on GPT-4o-mini. Full results in [evaluation/results.json](evaluation/results.json).*
```

**Important:** These are example numbers. Measure your actual results and publish those.
