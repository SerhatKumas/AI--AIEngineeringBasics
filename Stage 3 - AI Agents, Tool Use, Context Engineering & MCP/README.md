# Stage 3: AI Agents, Tool Use, Context Engineering & MCP

> **Goal:** Understand what an agent loop actually does under the hood—build one from scratch first, then scale with `LangGraph`, MCP (`JSON-RPC 2.0`), KV-cache-safe context engineering, sandboxing, and streaming UIs.

---

## Lesson Index

1. [01 - Workflows vs Agents & Core Agent Patterns](./01%20-%20Workflows%20vs%20Agents%20%26%20Core%20Agent%20Patterns/01%20-%20Workflows%20vs%20Agents%20%26%20Core%20Agent%20Patterns.md) — Architectural restraint + ReAct, Plan-Execute, Reflection & HITL
2. [02 - Tool Calling, Contracts & Sandboxing](./02%20-%20Tool%20Calling%2C%20Contracts%20%26%20Sandboxing/02%20-%20Tool%20Calling%2C%20Contracts%20%26%20Sandboxing.md) — How tool execution works internally + least-privilege isolation
3. [03 - Context Engineering, Context Rot & KV-Cache Stability](./03%20-%20Context%20Engineering%2C%20Context%20Rot%20%26%20KV-Cache%20Stability/03%20-%20Context%20Engineering%2C%20Context%20Rot%20%26%20KV-Cache%20Stability.md) — Prefix immutability, compaction, truncation, and progressive disclosure
4. [04 - Model Context Protocol (MCP) & JSON-RPC 2.0](./04%20-%20Model%20Context%20Protocol%20%28MCP%29%20%26%20JSON-RPC%202.0/04%20-%20Model%20Context%20Protocol%20%28MCP%29%20%26%20JSON-RPC%202.0.md) — Wire protocol (`stdio` vs. Streamable HTTP) and custom `FastMCP` servers
5. [05 - Stateful Orchestration (LangGraph), Memory & Streaming UX](./05%20-%20Stateful%20Orchestration%20%28LangGraph%29%2C%20Memory%20%26%20Streaming%20UX/05%20-%20Stateful%20Orchestration%20%28LangGraph%29%2C%20Memory%20%26%20Streaming%20UX.md) — Checkpointed state machines, A2A/ADK, and SSE/WebSocket web UIs

---

## Stage 3 Hands-On Projects

- [ ] **Project 3.1 — Natural Language SQL & Data Analyst Agent:** **LangGraph** agent inspecting schemas, writing read-only SQL, auto-correcting errors, and streaming query results + chart configs to a web UI.
- [ ] **Project 3.2 — Custom MCP Server Suite:** Build & package 2–3 reusable **MCP servers** (Postgres Explorer, GitHub PR Reviewer, Local Notes/Filesystem) tested across both IDE clients and your Python agent.
- [ ] **Project 3.3 — Multi-Agent Research & Coding Assistant (With Web UI):** Supervisor routing tasks to parallel sub-agents (Researcher, Coder, Reviewer) over MCP, featuring KV-cache-safe context compaction, sandboxed execution, streaming UI events, and HITL approval before edits.
