# Element 6.5 — Cloud Deployment & AI System Design Interviews

> **Core Question:** *How do you deploy Dockerized AI systems to live cloud HTTPS endpoints—and crush senior AI System Design interviews?*

---

## 1. Shipping Live to the Cloud
Local `docker compose up` is step 1; hiring managers love clicking a live URL or dialing a live phone agent:
- Deploy FastAPI + workers on **Cloud Run**, **Fly.io**, **Railway**, or **AWS ECS** with proper `/healthz` checks, secret managers (never `.env` in Git!), structured JSON logs, and graceful SIGTERM shutdown (waiting for active SSE/WebSocket calls to finish).

---

## 2. AI System Design Interview Framework
Whenever asked *"Design a production Customer Support RAG / Voice Agent / Coding Assistant,"* walk through these **6 pillars** clearly:
1. **Architecture Choice:** Deterministic workflow vs. RAG vs. Long-Context vs. Agent (justify why!).
2. **Data & Retrieval:** Parsing, chunking, incremental sync, hybrid search + reranking, RBAC pre-filtering.
3. **Latency Budget:** Prefill vs. Decode, prompt caching, streaming SSE/sentence-level TTS (<800ms for voice).
4. **Cost-at-Scale Math:** Calculate tokens/day × price + vector DB RAM (`1M vectors × 1536 dims × 4 bytes ≈ 6 GB + HNSW overhead`) + GPU/worker sizing.
5. **Reliability & Security:** Retries, fallbacks, semantic cache, idempotency, spend caps, Dual-LLM / prompt-injection defense.
6. **Observability & Evals:** Langfuse tracing + Golden Datasets + CI/CD eval gates + shadow rollouts.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"AI System Design Interview RAG Voice Agent"* (15–25 min).
- **Read:** Cloud Run / Fly.io Python Docker quickstarts & Eugene Yan's *"Patterns for Building LLM-based Systems & Products"* (`eugeneyan.com`).
- **Do:** Deploy 2 flagship services publicly, compute exact monthly API + DB + compute cost at 10,000 DAU, and write 2 concise 1-page architecture docs.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
