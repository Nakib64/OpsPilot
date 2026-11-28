# Feature: Tool Execution

See `docs/architecture/mcp-integration.md` for the full tool definitions.

## Summary

The tool execution feature allows the agent to call diagnostic tools through the MCP server to gather real data from simulated services.

## Available Tools

| Tool | Purpose | Data returned |
|---|---|---|
| `get_service_health` | Current service status and metrics | Status, latency, error rate |
| `get_deployment_history` | Recent deployments | Versions, timestamps, deployers |
| `get_error_logs` | Recent error log sample | Error types, counts, messages |
| `get_database_metrics` | Database pool statistics | Active connections, utilization |
| `search_incident_history` | Similar past incidents | Matching incidents with resolutions |

## Permission Model

Tools have required permission scopes. The agent instance is granted only the scopes it needs. The MCP server checks permissions before executing any tool.

Calling an unlisted tool or a tool requiring an unpermitted scope raises a `PermissionError` before any execution occurs.

## Logging

Every tool call is logged to the `tool_executions` table with: tool name, input params, output, latency, and success/failure. This provides an audit trail for all diagnostic activity.

## Phase

Built in Phase 6.
