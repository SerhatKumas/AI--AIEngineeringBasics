# Element 6.4 — Cost, Semantic Caching (`RedisVL`), Shadow Rollouts & Runbooks

> **Core Question:** *How do you cut LLM costs and latency by 50–80% with semantic caching without serving wrong cached answers—and roll out new models safely?*

---

## 1. Semantic Caching (`RedisVL`) & The Threshold Trap
Traditional exact-match caches miss `"How do I reset my password?"` vs. `"Forgot password, how to reset?"`. A **Semantic Cache** embeds incoming queries and checks Redis vector similarity:
- Hit (`similarity > 0.92`) → return cached answer in **<30ms** (`$0` LLM cost!).
- **Two Classic Traps:**
  1. **False-Positive Thresholds:** Setting threshold too loose (`0.80`) serves *"refund policy"* answers to *"cancel order #9941"*! Scope caches strictly by `tenant_id`, and never cache personalized/stateful tool queries.
  2. **Stale Cache Invalidation:** Prefix cache keys with `prompt_version` and `kb_version` so prompt updates or doc re-indexing auto-invalidate old answers!

---

## 2. Shadow Rollouts & AI Incident Runbooks
- **Shadow / Canary Routing:** Mirror 10% of live traffic asynchronously to a candidate new model (`Model B`), log traces & eval scores in Langfuse, and promote only after proving latency/cost/quality parity.
- **Incident Runbook:** Define automatic provider fallbacks (`LiteLLM`), circuit breakers on latency spikes (>5s TTFT), and graceful degradation (`"High demand—switched to concise mode"`) when an upstream LLM vendor suffers an outage.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"Redis Semantic Caching for LLMs explained"* (8–15 min).
- **Read:** [RedisVL Semantic Caching Docs](https://docs.redisvl.com) & Langfuse *Experiments* docs.
- **Do:** Place `RedisVL` `SemanticCache` in front of FastAPI, test a near-duplicate cache hit (<50ms) and a false-positive trap (`"refund policy"` vs. `"refund order #99"`), and tune threshold/scoping.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
