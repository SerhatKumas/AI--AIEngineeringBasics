# Element 1.2 — Modern Python, Raw HTTP, `asyncio` Pooling & Docker

> **Core Question:** *Why do naive Python AI backends crawl under concurrent users, and what happens if we talk to an LLM without any framework or SDK?*

---

## 1. Async Python (`asyncio`) — Don't Block the Event Loop
LLM API calls are **pure network I/O** (taking 0.5s to 15s).
- If you call synchronous `requests.post(...)` inside a FastAPI `async def` route, you freeze the **entire worker process** for all other users while waiting!
- Use `async def` with `httpx.AsyncClient` / `AsyncOpenAI` / `AsyncAnthropic` and fan out independent calls with `asyncio.gather()`.

---

## 2. Under the Hood: Connection Pooling via FastAPI `lifespan`
Creating a fresh `httpx.AsyncClient()` inside every request forces a brand-new **TCP 3-way handshake + TLS negotiation** (100–300ms wasted per call) and risks exhausting OS file descriptors under load.

Instead, create **one shared client** in FastAPI's `lifespan` context manager:
```python
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(
        timeout=httpx.Timeout(30.0, connect=5.0),
        limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
    )
    yield
    await app.state.http.aclose()

app = FastAPI(lifespan=lifespan)
```

---

## 3. Tooling: `uv` & Docker from Day One
- **`uv`:** Rust-based Python package/venv manager (~10–100× faster than `pip`, deterministic `uv.lock` builds).
- **Docker + `docker compose`:** Guarantees your Python service, Postgres/`pgvector`, and Redis run identically locally and in Cloud Run / Fly.io.

---

## 4. Watch, Read & Do
- **Watch:**
  - YouTube — *"Docker in 100 Seconds"* by **Fireship** (~2 min).
  - YouTube — *"FastAPI in 15 Minutes: The Ultimate Crash Course"* (15 min) & *"FastAPI Tutorial: Async & Background Tasks"* (<20 min).
- **Read:** [FastAPI Async Docs](https://fastapi.tiangolo.com/async/) & `httpx` Async/Connection Pooling docs.
- **Do (No-SDK Drill):** Call an LLM REST API directly using raw `httpx.AsyncClient.stream("POST", ...)` and parse `data: ...` SSE lines manually with `aiter_lines()` *before* installing any official SDK.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
