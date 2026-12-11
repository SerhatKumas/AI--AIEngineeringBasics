# Element 6.1 — Tracing & Observability (`Langfuse`)

> **Core Question:** *When a user complains "the AI gave a terrible answer and took 6 seconds," how do you pinpoint the exact step that failed?*

---

## 1. Distributed Tracing for Non-Deterministic Pipelines
Traditional APM (logs + HTTP 200 status) tells you *nothing* about AI quality. Even when an endpoint returns `200 OK`, retrieval might have returned 0 relevant chunks, a reranker might have timed out, or a tool call might have looped 4 times.

**Langfuse** captures a hierarchical tree per request:
- **Trace:** End-to-end user turn (`user_id`, `session_id`, `prompt_version`, total `$` cost, user feedback score).
- **Spans:** Retrieval (`embedding_ms`, `vector_search_ms`), Reranker (`rerank_ms`), Tool Execution (`args`, `output`), and **Generations** (`model`, `input_tokens`, `output_tokens`, `TTFT`, `TPS`).

---

## 2. Prompt Versioning Linked to Traces
Never guess whether `prompt_v3` beat `prompt_v2`. Tag every trace with `prompt_name` and `prompt_version` so you can compare latency, cost, and eval scores across versions cleanly.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — *"How Ramp Uses Langfuse to Observe and Debug Production AI Agents"* (short talk) or *"Langfuse Tracing in 10 Minutes"*.
- **Read:** [Langfuse Docs](https://langfuse.com/docs) (*Python `@observe`, OpenTelemetry spans, Prompt Management*).
- **Do:** Decorate your Stage 2 RAG pipeline functions with `@observe()`, run 5 queries, and inspect retrieval vs. rerank vs. LLM generation spans inside the Langfuse dashboard.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
