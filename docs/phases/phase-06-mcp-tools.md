# Phase 6: MCP Server + Diagnostic Tools

**Duration:** Weeks 13–14 (10 working days)  
**GitHub Milestone:** `Phase 6 — MCP Tools`  
**Release Tag on Completion:** `v0.6.0`  
**Label:** `phase-06`  
**Goal:** Build the simulated internal services API, build a standalone MCP diagnostic server exposing 5 permission-checked tools, log every tool call to PostgreSQL, and integrate tool execution into the LangGraph agent.

---

## Scope & Boundaries

**In this phase:**
- Simulated services FastAPI app (`mcp-server/simulated_services.py`) supporting deterministic scenarios
- Standalone Python MCP Server (`mcp-server/server.py`) exposing 5 read-only diagnostic tools
- Scope-based permission enforcement inside the MCP server before any handler runs
- Tool execution persistence into `tool_executions` table
- FastAPI MCP client wrapper + new `call_tools` node in LangGraph (`search_knowledge → call_tools → analyze_findings`)
- Updating `analyze_findings` to synthesize BOTH retrieved docs (`DOCUMENT`) and live diagnostics (`TOOL_DATA`)

**Explicitly NOT in this phase:**
- No write/mutating actions (`rollback_deployment`, `restart_service`) yet — those require human approval and are built in Phase 7!

---

## Read Before Writing Code

1. Model Context Protocol Official Docs: *Introduction*, *Architecture*, and *Building MCP Servers (Python)* (`modelcontextprotocol.io`)
2. `mcp` Python SDK documentation + `langchain-mcp-adapters` README
3. `docs/explanations/what-is-mcp.md`
4. `docs/architecture/mcp-integration.md` & `docs/features/simulated-services.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 13 (Sprint 12): Simulated Services & Standalone MCP Server
1. **Issue #1 — Simulated Services API with Scenario Switcher** (`feature/phase-06-simulated-services`)
   - Implement `simulated_services.py` with endpoints for service health, deployments, error logs, DB metrics, and `/scenario/set/{scenario_name}`. Seed at least 5 initial realistic scenarios (`baseline-healthy`, `payment-api-latency`, `auth-service-down`, `db-high-connections`, `cascading-failure`).
2. **Issue #2 — MCP Server Core & Permission Registry** (`feature/phase-06-mcp-server-core`)
   - Scaffold `mcp-server/server.py` using official `mcp` Python SDK (`list_tools`, `call_tool`), implement `TOOL_PERMISSIONS` scope check before routing, and add `tool_executions` logging.
3. **Issue #3 — Implement the 5 Diagnostic Tools** (`feature/phase-06-mcp-tools`)
   - Implement strict input schema validation and handlers for: `get_service_health`, `get_deployment_history`, `get_error_logs`, `get_database_metrics`, and `search_incident_history`.

### Week 14 (Sprint 13): LangGraph Tool Integration & Permission Tests
4. **Issue #4 — Add `call_tools` Node to LangGraph** (`feature/phase-06-agent-call-tools`)
   - Connect FastAPI agent to MCP server, invoke diagnostic tools based on classification and retrieved docs, and gracefully capture per-tool errors in `state.errors` without crashing the workflow.
5. **Issue #5 — Update Analysis Prompt for Multi-Source Evidence** (`feature/phase-06-multi-source-analysis`)
   - Pass `tool_results` alongside `retrieved_documents` into `analyze_findings` so findings distinguish `DOCUMENT` vs `TOOL_DATA` vs `INFERENCE`.
6. **Issue #6 — MCP Permission & Graceful Failure Tests** (`test/phase-06-mcp-tests`)
   - Test calling an unlisted tool raises `PermissionError`, test simulated service 500/timeout degrades gracefully, and verify `tool_executions` records every call.

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
mcp-server/
├── requirements.txt
├── simulated_services.py         # Seeded scenarios & HTTP mock infrastructure (e.g. :8002)
├── scenarios.py                  # Scenario data dictionary (keep clean & separated)
├── server.py                     # MCP Server (stdio or SSE/HTTP transport)
└── tools/                        # Clean module per diagnostic handler
    ├── __init__.py
    ├── health.py
    ├── deployments.py
    ├── logs.py
    ├── database.py
    └── incident_history.py
```

### Updated Graph Flow
```
classify_incident → search_knowledge → call_tools → analyze_findings → draft_report → END
```

### Tool & Permission Contract (Implement Manually)
1. **Input validation on every tool:** Never trust raw dict args from an LLM — validate `service_name` against allowed enum (`payment-api`, `auth-service`, `notification-service`, `order-service`, `postgres-primary`) and clamp integer bounds (`hours` 1–24, `minutes` 5–60).
2. **Permission enforcement inside MCP server:** Define `TOOL_PERMISSIONS` mapping each tool to required scopes (e.g., `get_database_metrics` requires `["read", "db_access"]`). Check scopes *before* calling any handler.
3. **Tool selection logic in `call_tools`:**
   - Start with deterministic baseline diagnostics (`get_service_health`, `get_deployment_history`, `get_error_logs`, `search_incident_history`) AND conditionally add `get_database_metrics` if DB/pool keywords appear in ticket/docs or `affected_service == "postgres-primary"` (or expose tools via bound LLM tool-calling with a strict max tool-call budget of 5 calls). Decide your design, document it, and stick to a clear loop guard so the agent never loops infinitely!
4. **Graceful degradation:** If `get_error_logs` times out, record `{"tool_name": "get_error_logs", "success": false, "error": "..."}` and proceed with the remaining tools.

---

## Manual Verification & Debugging Playbook

1. Start `simulated_services.py` and set scenario: `curl -X POST http://localhost:8002/scenario/set/payment-api-latency`.
2. Test MCP server standalone using an MCP inspector or small Python client test script:
   - List tools → confirm all 5 tools + JSON schemas appear.
   - Call `get_service_health(service_name="payment-api")` → returns `DEGRADED`, `latency_p95_ms: 4800`.
   - Call `unknown_tool` or remove `"db_access"` scope and call `get_database_metrics` → confirm `PermissionError`.
3. Trigger full agent investigation on a payment latency ticket → inspect final report:
   - Confirm findings cite *both* `payment-api-troubleshooting.md` (`DOCUMENT`) AND `get_deployment_history` / `get_database_metrics` (`TOOL_DATA`).
4. Query `SELECT tool_name, success, latency_ms FROM tool_executions;` in `psql`.

**Common Manual-Coding Pitfalls:**
- `stdio` transport corrupting JSON-RPC messages: **never use `print()` in an MCP `stdio` server!** Any output written to `stdout` breaks the MCP protocol frame — log exclusively to `stderr` or database/file.
- Subprocess path mismatch when `ai-service` spawns `mcp-server/server.py` inside Docker: keep `mcp-server` either mounted/accessible or run it over HTTP/SSE transport as its own container in `docker-compose.yml` (easier to isolate and monitor!).

---

## End-of-Phase Definition of Done & Release

- [ ] All 6 Phase 6 issues closed and merged via PRs
- [ ] Simulated services + 5 MCP tools work cleanly end-to-end
- [ ] MCP server enforces scope permissions and logs every call to `tool_executions`
- [ ] Agent incorporates tool telemetry + KB docs into grounded findings
- [ ] Failed tool calls degrade gracefully without crashing the investigation
- [ ] Update `CHANGELOG.md` under `[0.6.0]` and tag `v0.6.0`
