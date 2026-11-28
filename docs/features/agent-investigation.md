# Feature: Agent Investigation

See `docs/architecture/agent-workflow.md` for the full LangGraph workflow design and implementation details.

## Summary

The agent investigation feature is the core of OpsPilot. When an incident ticket is submitted, a LangGraph agent workflow is triggered that:

1. **Classifies** the incident (category, severity, affected service)
2. **Searches** the knowledge base for relevant runbooks and documentation
3. **Calls tools** via MCP to gather real diagnostic data (health, deployments, error logs, incident history)
4. **Analyzes** findings and forms a hypothesis
5. **Drafts** a structured investigation report with cited evidence
6. **Proposes** a remediation action if warranted
7. **Pauses** for human approval before executing anything
8. **Executes** the approved action against simulated infrastructure
9. **Verifies** the outcome and updates the incident

The workflow is stateful (LangGraph checkpoint in PostgreSQL), auditable (every step logged), and secure (approval cannot be bypassed by the model).

## Key Files

- Agent state: `ai-service/src/agent/state.py`
- Node implementations: `ai-service/src/agent/nodes.py`
- Graph wiring: `ai-service/src/agent/graph.py`
- Trigger endpoint: `ai-service/src/routers/agent.py`

## Phase

Built in Phase 5. Extended with MCP tools in Phase 6. Human approval added in Phase 7.
