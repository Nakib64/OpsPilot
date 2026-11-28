# MCP Integration

## What is MCP?

MCP (Model Context Protocol) is a standardized protocol for connecting AI agents to external tools and data sources. Instead of writing custom tool integration code for every agent, MCP provides a uniform way for agents to discover and call tools.

**Think of it like this:** REST is a standard for HTTP APIs. MCP is a standard for AI tool APIs.

For a deeper conceptual explanation, see `docs/explanations/what-is-mcp.md`.

---

## Why OpsPilot Uses MCP

| Without MCP | With MCP |
|---|---|
| Tool functions are defined inline in the agent code | Tools are defined in a separate server |
| Changing a tool requires changing the agent | Tools can be updated independently |
| No standard permission model | MCP server enforces permissions before execution |
| Hard to audit which tools were called | Tool calls are logged at the server |
| Agent must know implementation details | Agent only knows the tool schema |

---

## OpsPilot MCP Architecture

```
LangGraph Agent (FastAPI)
         │
         │ MCP Client (via stdio or HTTP transport)
         │
         ▼
┌─────────────────────────────────────────┐
│          MCP Diagnostic Server          │
│                                         │
│  Tools:                                 │
│  ┌─────────────────────────────────┐   │
│  │ get_service_health              │   │
│  │ get_deployment_history          │   │
│  │ get_error_logs                  │   │
│  │ get_database_metrics            │   │
│  │ search_incident_history         │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Permission Enforcement:               │
│  - Checks caller identity              │
│  - Checks tool is in allowed list      │
│  - Logs every tool call                │
│                                         │
│  Sandboxed Execution:                  │
│  - Calls simulated service endpoints   │
│  - Never executes shell commands       │
│  - Returns structured JSON only        │
└─────────────────────────────────────────┘
         │
         ▼
Simulated Service Data (FastAPI mock endpoints)
```

---

## Tool Definitions

Each tool has:
- **Name**: unique identifier
- **Description**: what the LLM uses to decide whether to call it
- **Input schema**: validated parameters
- **Output schema**: what the tool returns
- **Permission scope**: which agent roles can call it

### Tool 1: `get_service_health`

```python
{
    "name": "get_service_health",
    "description": "Retrieve current health metrics for a service. Returns CPU usage, memory usage, request latency (p50, p95, p99), error rate, and overall health status.",
    "input_schema": {
        "type": "object",
        "properties": {
            "service_name": {
                "type": "string",
                "description": "Name of the service (e.g. 'payment-api', 'auth-service')",
                "enum": ["payment-api", "auth-service", "notification-service", "order-service", "postgres-primary"]
            }
        },
        "required": ["service_name"]
    }
}
```

**Example output:**
```json
{
    "service_name": "payment-api",
    "status": "DEGRADED",
    "timestamp": "2026-11-29T03:30:00Z",
    "metrics": {
        "cpu_percent": 45,
        "memory_percent": 62,
        "latency_p50_ms": 1200,
        "latency_p95_ms": 4800,
        "latency_p99_ms": 9200,
        "error_rate_percent": 8.3,
        "requests_per_minute": 340
    }
}
```

---

### Tool 2: `get_deployment_history`

```python
{
    "name": "get_deployment_history",
    "description": "Retrieve recent deployment history for a service. Use this to check whether a recent deployment may have caused the incident.",
    "input_schema": {
        "type": "object",
        "properties": {
            "service_name": {"type": "string"},
            "hours": {
                "type": "integer",
                "description": "How many hours back to look",
                "default": 4,
                "minimum": 1,
                "maximum": 24
            }
        },
        "required": ["service_name"]
    }
}
```

**Example output:**
```json
{
    "service_name": "payment-api",
    "deployments": [
        {
            "version": "v2.4.1",
            "deployed_at": "2026-11-29T03:12:00Z",
            "deployed_by": "ci-system",
            "commit_sha": "a3f8c12",
            "commit_message": "feat: increase connection pool timeout",
            "status": "DEPLOYED"
        },
        {
            "version": "v2.4.0",
            "deployed_at": "2026-11-28T14:00:00Z",
            "deployed_by": "john@company.com",
            "commit_sha": "9b2d441",
            "commit_message": "fix: handle null payment method",
            "status": "DEPLOYED"
        }
    ]
}
```

---

### Tool 3: `get_error_logs`

```python
{
    "name": "get_error_logs",
    "description": "Retrieve a sample of recent error logs for a service. Returns up to 20 log entries with error type, message, and frequency.",
    "input_schema": {
        "type": "object",
        "properties": {
            "service_name": {"type": "string"},
            "minutes": {
                "type": "integer",
                "description": "How many minutes back to look",
                "default": 15,
                "minimum": 5,
                "maximum": 60
            }
        },
        "required": ["service_name"]
    }
}
```

**Example output:**
```json
{
    "service_name": "payment-api",
    "time_range_minutes": 15,
    "total_errors": 847,
    "sample": [
        {
            "timestamp": "2026-11-29T03:28:45Z",
            "level": "ERROR",
            "error_type": "TimeoutError",
            "message": "Could not acquire database connection within 30s",
            "count_in_window": 612
        },
        {
            "timestamp": "2026-11-29T03:27:12Z",
            "level": "ERROR",
            "error_type": "ConnectionPoolExhausted",
            "message": "Pool size limit reached: 100/100 connections in use",
            "count_in_window": 235
        }
    ]
}
```

---

### Tool 4: `get_database_metrics`

```python
{
    "name": "get_database_metrics",
    "description": "Retrieve database connection pool and query performance metrics.",
    "input_schema": {
        "type": "object",
        "properties": {
            "database_name": {
                "type": "string",
                "enum": ["postgres-primary", "postgres-replica"]
            }
        },
        "required": ["database_name"]
    }
}
```

**Example output:**
```json
{
    "database_name": "postgres-primary",
    "timestamp": "2026-11-29T03:30:00Z",
    "connections": {
        "active": 94,
        "idle": 6,
        "max": 100,
        "utilization_percent": 94
    },
    "query_performance": {
        "avg_query_time_ms": 450,
        "slow_queries_count": 23,
        "deadlocks_last_hour": 0
    }
}
```

---

### Tool 5: `search_incident_history`

```python
{
    "name": "search_incident_history",
    "description": "Search the historical incident database for similar past incidents. Returns resolved incidents that may provide context for the current investigation.",
    "input_schema": {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "Description of the current issue to search for similar incidents"
            },
            "limit": {
                "type": "integer",
                "default": 5,
                "maximum": 10
            }
        },
        "required": ["query"]
    }
}
```

**Example output:**
```json
{
    "results": [
        {
            "incident_id": "INC-2026-0892",
            "title": "Payment API latency spike after deployment",
            "occurred_at": "2026-08-14",
            "severity": "HIGH",
            "root_cause": "Database connection pool exhaustion following v2.1.0 deployment",
            "resolution": "Rolled back to v2.0.9. Pool configuration updated in v2.1.1.",
            "time_to_resolve_minutes": 25,
            "similarity_score": 0.91
        }
    ]
}
```

---

## MCP Server Implementation (Python)

```python
# mcp_server/server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent
import json

server = Server("opspilot-diagnostics")

# Permission registry
TOOL_PERMISSIONS = {
    "get_service_health": ["read"],
    "get_deployment_history": ["read"],
    "get_error_logs": ["read"],
    "get_database_metrics": ["read", "db_access"],
    "search_incident_history": ["read"],
}

AGENT_SCOPES = ["read", "db_access"]  # what this agent instance is allowed

@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="get_service_health",
            description="...",
            inputSchema={...}
        ),
        # ... other tools
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    # Permission check BEFORE execution
    required_scopes = TOOL_PERMISSIONS.get(name, ["FORBIDDEN"])
    for scope in required_scopes:
        if scope not in AGENT_SCOPES:
            raise PermissionError(f"Tool '{name}' requires scope '{scope}'")
    
    # Log the tool call
    await log_tool_execution(name, arguments)
    
    # Route to handler
    handlers = {
        "get_service_health": handle_service_health,
        "get_deployment_history": handle_deployment_history,
        "get_error_logs": handle_error_logs,
        "get_database_metrics": handle_database_metrics,
        "search_incident_history": handle_incident_history,
    }
    
    if name not in handlers:
        raise ValueError(f"Unknown tool: {name}")
    
    result = await handlers[name](arguments)
    return [TextContent(type="text", text=json.dumps(result))]


if __name__ == "__main__":
    import asyncio
    asyncio.run(stdio_server(server))
```

---

## Connecting the Agent to MCP

```python
# In FastAPI agent service
from langchain_mcp_adapters.client import MultiServerMCPClient

mcp_client = MultiServerMCPClient({
    "diagnostics": {
        "command": "python",
        "args": ["mcp_server/server.py"],
        "transport": "stdio",
    }
})

# Get tools as LangGraph-compatible tool objects
mcp_tools = await mcp_client.get_tools()

# Bind to LangGraph node
from langgraph.prebuilt import create_react_agent
# ... or use tools in custom nodes
```
