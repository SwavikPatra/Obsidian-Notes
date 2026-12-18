# MCP (Model Context Protocol) Notes

## 1. What is MCP?

An open standard (introduced by Anthropic) that lets AI applications connect to external tools, data sources, and services through one common protocol. Often described as **"USB-C for AI"**: build an integration once, and any MCP-compatible app can use it.

## 2. Why it exists

- Before MCP: every AI app needed custom glue code for every tool (the **N x M problem**).
- With MCP: each tool is wrapped as one server, each app implements one client (**N + M**).
- Benefits: reuse, less maintenance, standard security and discovery patterns, and an ecosystem of ready-made servers.

## 3. Architecture

|Role|Meaning|Examples|
|---|---|---|
|**Host**|The AI app the user interacts with|Claude Desktop, Claude Code, an IDE|
|**Client**|Component inside the host; holds a 1:1 connection to one server|Created by the host automatically|
|**Server**|Program exposing tools/data via MCP|GitHub, Slack, Postgres, filesystem|

Flow: `User -> Host (LLM) -> MCP Client -> MCP Server -> External system`

## 4. Core primitives

**Server-side (what a server offers)**

- **Tools**: functions the model can call to _do_ things (e.g. `create_issue`, `run_query`). Model-controlled.
- **Resources**: read-only data/context identified by URI (files, DB rows, docs). Application-controlled.
- **Prompts**: reusable prompt templates/workflows. User-controlled.

**Client-side (what a client offers to servers)**

- **Sampling**: server asks the host's LLM to generate a completion.
- **Roots**: tells the server which directories/URIs it may work in.
- **Elicitation**: server asks the user for extra input.

## 5. Protocol and transports

- Messages use **JSON-RPC 2.0** (requests, responses, notifications).
- **Lifecycle**: `initialize` (capability negotiation) -> normal operation -> shutdown.
- **Transports**
    - **stdio**: server runs as a local subprocess; simple, good for local tools.
    - **Streamable HTTP**: for remote/hosted servers (replaces the older SSE transport); supports auth such as OAuth.

## 6. Minimal server (Python, FastMCP)

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

@mcp.resource("greeting://{name}")
def greet(name: str) -> str:
    return f"Hello, {name}!"

if __name__ == "__main__":
    mcp.run()  # stdio by default
```

Type hints and docstrings become the tool schema and description the model sees.

## 7. Connecting a server to a client

Example config (Claude Desktop `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "demo": { "command": "python", "args": ["server.py"] }
  }
}
```

In Claude Code: `claude mcp add demo -- python server.py`

## 8. Security and best practices

- **Prompt injection**: tool outputs and resource content are untrusted; they can contain hidden instructions.
- **Least privilege**: give servers only the scopes/paths they need.
- **Human in the loop**: require confirmation for destructive or sensitive actions.
- **Trust**: only install servers from sources you trust; they can run code on your machine.
- **Write clear tool descriptions**: the model chooses tools based on them; vague descriptions cause wrong calls.
- Keep tool count focused; too many tools bloats context and confuses selection.

## 9. MCP vs related concepts

|Concept|Difference|
|---|---|
|**Function calling / tool use**|Model-level feature for emitting a tool call. MCP standardizes _how tools are discovered and served_ to any app.|
|**REST API**|Fixed endpoints for developers. MCP adds model-friendly discovery, schemas, and a session protocol.|
|**RAG**|Retrieval pattern for injecting knowledge. An MCP server can be the retrieval source.|
|**Agent frameworks**|Orchestrate multi-step behavior; they can use MCP as their tool layer.|

## 10. Quick recap

- MCP = standard connector between AI apps and tools/data.
- Host -> Client -> Server; JSON-RPC over stdio or HTTP.
- Servers expose **Tools, Resources, Prompts**.
- Secure it: least privilege, confirmations, treat outputs as untrusted.

---

_Note: the other topics from your earlier discussion can be added as new sections below once you share their names._