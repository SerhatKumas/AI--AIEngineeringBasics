# Stage 6: Evals, Statistical Rigor, Guardrails, Deployment & AI System Design

> **Goal:** Move from "works on my laptop" to statistically verified, secure, cost-optimized, cloud-deployed AI systems—and ace AI Engineer interviews.

---

## Lesson Index

1. [01 - Tracing & Observability (Langfuse)](./01%20-%20Tracing%20%26%20Observability%20%28Langfuse%29/01%20-%20Tracing%20%26%20Observability%20%28Langfuse%29.md) — Distributed traces, span latency breakdowns, cost attribution, and prompt management
2. [02 - Automated Evals, Variance & Judge Calibration](./02%20-%20Automated%20Evals%2C%20Variance%20%26%20Judge%20Calibration/02%20-%20Automated%20Evals%2C%20Variance%20%26%20Judge%20Calibration.md) — `RAGAS`, `DeepEval`, `pass@k` variance, judge biases, and CI/CD eval gates
3. [03 - Prompt Injection & Architectural Security](./03%20-%20Prompt%20Injection%20%26%20Architectural%20Security/03%20-%20Prompt%20Injection%20%26%20Architectural%20Security.md) — Why prompt injection can't be prompted away, Dual-LLM, and privilege separation
4. [04 - Cost, Semantic Caching (RedisVL), Shadow Rollouts & Runbooks](./04%20-%20Cost%2C%20Semantic%20Caching%20%28RedisVL%29%2C%20Shadow%20Rollouts%20%26%20Runbooks/04%20-%20Cost%2C%20Semantic%20Caching%20%28RedisVL%29%2C%20Shadow%20Rollouts%20%26%20Runbooks.md) — Threshold traps, invalidation, canary traffic, and incident runbooks
5. [05 - Cloud Deployment & AI System Design Interviews](./05%20-%20Cloud%20Deployment%20%26%20AI%20System%20Design%20Interviews/05%20-%20Cloud%20Deployment%20%26%20AI%20System%20Design%20Interviews.md) — Public Docker deployment (`Cloud Run` / `Fly.io`) and scale/cost interview math

---

## Stage 6 Hands-On Projects

- [ ] **Project 6.1 — CI/CD Eval Harness & Tracing Dashboard:** Add **Langfuse** tracing, a calibrated **50+ case Golden Eval Suite** (`RAGAS`/`DeepEval` with multi-run stability checks), and a **GitHub Actions eval gate** to your Stage 2 RAG and Stage 5 Call Agent repos.
- [ ] **Project 6.2 — Hardened AI Security, Shadow-Routing & Semantic Cache Proxy:** Add **RedisVL semantic cache** (with prompt-version invalidation), PII redaction, Dual-LLM/injection guardrails, 10% shadow-traffic model comparison, and per-user spend caps to your FastAPI gateway.
- [ ] **Project 6.3 — Public Cloud Deployment + AI System Design Portfolio:** Deploy at least 2 flagship services live with HTTPS, monitoring, and health checks, and publish 2 architecture/trade-off docs (*"Scaling Our Voice Agent to 500 Concurrent Calls"* & *"Designing a Multi-Tenant Enterprise RAG"*).
