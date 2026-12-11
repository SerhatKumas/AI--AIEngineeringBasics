# Element 3.4 — Model Context Protocol (MCP) & `JSON-RPC 2.0`

> **Core Question:** *How does MCP let one tool server work across Claude, Cursor, Antigravity, and your own Python agents—and what is actually on the wire?*

---

## 1. The $N \times M$ Integration Problem
Without MCP, connecting 5 AI apps to 10 tools (GitHub, Postgres, Slack, Calendar, Jira) meant writing **50 bespoke adapters**. MCP standardizes one protocol so you build an integration **once** as an **MCP Server**, and any **MCP Host/Client** can discover and invoke its **Tools, Resources, and Prompts**.

---

## 2. Under the Hood: `JSON-RPC 2.0` Wire Protocol
MCP is **not magic**—it is standard **`JSON-RPC 2.0`** messages over two transports:
1. **`stdio` Transport (Local):** Host spawns your server as a subprocess and exchanges newline-delimited JSON over `stdin` / `stdout` (never `print()` debug logs to `stdout`—use `stderr` or it corrupts the JSON-RPC stream!).
2. **Streamable HTTP / SSE (Remote):** Multi-user cloud servers over HTTP POST + SSE streams.

Key lifecycle messages: `initialize` → `tools/list` → `tools/call` (`{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {...}}`).

---

## 3. Watch, Read & Do
- **Watch:**
  - YouTube — *"Model Context Protocol (MCP) Explained in 20 Minutes"* by **Shawhin Talebi** (~20 min) OR *"MCP In 26 Minutes"* by **Tina Huang** (~26 min).
  - Course — [DeepLearning.AI: MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/).
- **Read:** [MCP Official Docs](https://modelcontextprotocol.io/) & [LangChain MCP Integration Guide](https://python.langchain.com/docs/integrations/platforms/mcp/).
- **Do:** Build a 50-line Python `FastMCP` server exposing `list_notes` and `search_notes`, and inspect raw `JSON-RPC 2.0` messages with MCP Inspector.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
