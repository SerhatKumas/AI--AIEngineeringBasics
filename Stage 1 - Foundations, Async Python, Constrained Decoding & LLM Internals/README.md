# Stage 1: Foundations, Async Python, Constrained Decoding & LLM Internals

> **Goal:** Build rock-solid software engineering habits for non-deterministic AI systems—understanding every HTTP call, token, KV cache, and schema constraint before adopting orchestration frameworks.

---

## Lesson Index

1. [01 - How LLMs Work - Tokens, Context, Sampling, SSE & Latency](./01%20-%20How%20LLMs%20Work%20-%20Tokens%2C%20Context%2C%20Sampling%2C%20SSE%20%26%20Latency/01%20-%20How%20LLMs%20Work%20-%20Tokens%2C%20Context%2C%20Sampling%2C%20SSE%20%26%20Latency.md) — BPE tokens, context windows, temperature/top-p, roles, SSE disconnects, TTFT vs. TPS
2. [02 - Modern Python, Raw HTTP, Asyncio Pooling & Docker](./02%20-%20Modern%20Python%2C%20Raw%20HTTP%2C%20Asyncio%20Pooling%20%26%20Docker/02%20-%20Modern%20Python%2C%20Raw%20HTTP%2C%20Asyncio%20Pooling%20%26%20Docker.md) — No-SDK `httpx` streaming, shared connection pools, `uv`, FastAPI `lifespan`, Docker
3. [03 - Token Budgeting, Local Models (Ollama) & LLM Gateways](./03%20-%20Token%20Budgeting%2C%20Local%20Models%20%28Ollama%29%20%26%20LLM%20Gateways/03%20-%20Token%20Budgeting%2C%20Local%20Models%20%28Ollama%29%20%26%20LLM%20Gateways.md) — Local zero-cost dev models, LiteLLM routing, token buckets, cost telemetry
4. [04 - Structured Outputs & Constrained Decoding (Pydantic v2)](./04%20-%20Structured%20Outputs%20%26%20Constrained%20Decoding%20%28Pydantic%20v2%29/04%20-%20Structured%20Outputs%20%26%20Constrained%20Decoding%20%28Pydantic%20v2%29.md) — Finite State Machine logit masking and multimodal schema extraction
5. [05 - Prompt Engineering & Testing Non-Deterministic Systems](./05%20-%20Prompt%20Engineering%20%26%20Testing%20Non-Deterministic%20Systems/05%20-%20Prompt%20Engineering%20%26%20Testing%20Non-Deterministic%20Systems.md) — Prompt versioning, XML boundaries, `pytest` `AsyncMock` & contract tests

---

## Stage 1 Hands-On Projects

- [ ] **Project 1.1 — Unstructured-to-JSON Multimodal Extractor:** Dockerized **FastAPI** service ingesting messy emails, resumes, or receipt/invoice images, enforcing strict **Pydantic** schemas with retries and a `pytest` mocked test suite.
- [ ] **Project 1.2 — Multi-Provider LLM Gateway Wrapper:** Routing proxy (cloud fallback + local `Ollama` dev mode) with shared `httpx` pooling, SSE streaming, per-key token-bucket rate limits, and TTFT/TPS/cost logging.
- [ ] **Project 1.3 — Terminal AI Pair-Programmer (No Frameworks):** Pure-Python async CLI chat using raw HTTP/SDKs (no LangChain) with token-budget history trimming, system prompt profiles, and markdown streaming.
