# What is MCP?

## Simple Explanation

MCP (Model Context Protocol) is a standard protocol that lets AI agents connect to external tools and data sources in a consistent way.

**Analogy:** REST is a standard for HTTP APIs — any client that understands REST can talk to any REST server. MCP is a standard for AI tool APIs — any MCP-compatible agent can talk to any MCP server.

**Without MCP:** You write custom tool integration code for every tool, inside your agent. Tools and agent are tightly coupled.

**With MCP:** Tools are defined in a separate server. The agent discovers tools through the MCP protocol. Tools can be updated, replaced, or added without touching the agent code.

---

## Why MCP Exists

Before MCP, every AI framework had its own way of defining tools:
- OpenAI had its own function calling format
- LangChain had its own tool format
- Anthropic had its own tool format

If you wrote tools for one framework, they didn't work in another.

MCP standardizes this. Tools defined as MCP servers work with any MCP-compatible agent, regardless of which LLM or framework it uses.

---

## MCP Architecture

```
┌─────────────────┐         ┌─────────────────┐
│   MCP Client    │ ←─────→ │   MCP Server    │
│  (your agent)   │  stdio   │  (your tools)   │
└─────────────────┘  or HTTP └─────────────────┘
```

**MCP Client:** The agent-side component that discovers tools and makes calls. In OpsPilot, this is integrated into the LangGraph agent via `langchain-mcp-adapters`.

**MCP Server:** A separate process that exposes tools, resources, and prompts. In OpsPilot, this is the `mcp-server/server.py` that exposes diagnostic tools.

**Transport:** How client and server communicate. OpsPilot uses stdio (the server runs as a subprocess). HTTP is also supported.

---

## Three Things MCP Servers Can Expose

### 1. Tools
Functions the agent can call. The agent decides when to call them based on the tool description.

```python
@server.tool()
async def get_service_health(service_name: str) -> str:
    """Get current health metrics for a service."""
    # ... implementation
    return json.dumps(health_data)
```

### 2. Resources
Data the agent can read (like files or database rows). The agent can request specific resources.

```python
@server.resource("incident://{incident_id}")
async def get_incident(incident_id: str) -> str:
    """Read a specific incident record."""
    # ... fetch from database
```

### 3. Prompts
Reusable prompt templates the agent can request.

```python
@server.prompt()
async def investigation_summary_prompt() -> str:
    return "Summarize the following investigation findings in 3 bullet points..."
```

OpsPilot primarily uses **Tools** in the MCP server.

---

## Why This Matters for OpsPilot

Using MCP gives OpsPilot several properties that are worth explaining in an interview:

1. **Separation of concerns:** Diagnostic tool logic lives in the MCP server, not in the agent. If you need to change how health metrics are fetched, you change the MCP server — the agent doesn't need to change.

2. **Permission enforcement at the right layer:** The MCP server enforces which tools are allowed for this agent. This is better than trying to enforce it in the prompt (which can be bypassed by prompt injection).

3. **Standardized interface:** Any future MCP-compatible tool (Kubernetes API, cloud provider metrics, Slack notifications) can be integrated with the same client code.

4. **Tool logging:** The MCP server can log every tool call before it reaches the handler — before the tool even executes. This provides an audit trail that cannot be forged by the agent.

---

## MCP in OpsPilot's Stack

```
LangGraph Agent
  → langchain_mcp_adapters.client.MultiServerMCPClient
    → stdio transport
      → Python MCP server (mcp-server/server.py)
        → Permission check
        → Tool execution logging
        → Simulated service HTTP calls
          → Returns JSON result
```

For the full implementation, see `docs/architecture/mcp-integration.md`.

---

## MCP vs Direct Function Calling

| | Direct function calling | MCP |
|---|---|---|
| Tool definition | Inside agent code | In separate server |
| Works across frameworks | LLM-specific | Standardized |
| Permission enforcement | In agent code or prompt | In MCP server |
| Tool update requires | Agent redeploy | MCP server update only |
| Audit trail | Manual implementation | Per-call logging in server |

For OpsPilot, both approaches would work. MCP is chosen because:
1. It demonstrates awareness of current standards (MCP is becoming industry standard)
2. It enforces permissions outside the agent (better security design)
3. It's what the job market is starting to expect (MCP mentioned alongside LangGraph in AI engineering job postings)
