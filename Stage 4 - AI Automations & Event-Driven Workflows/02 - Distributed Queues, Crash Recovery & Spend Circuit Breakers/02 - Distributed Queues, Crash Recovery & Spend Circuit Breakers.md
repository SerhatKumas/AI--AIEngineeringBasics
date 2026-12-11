# Element 4.2 — Distributed Queues, Crash Recovery & Spend Circuit Breakers

> **Core Question:** *What happens if an agent workflow takes 45 seconds inside an HTTP webhook, or a Celery worker crashes mid-LLM-call—or loops overnight?*

---

## 1. Never Run Long Agent Workflows Inside HTTP Handlers
Webhooks from Stripe, Twilio, or GitHub time out after **3–10 seconds** and automatically retry if you don't reply quickly.
- **Correct Pattern:** Validate payload → persist job state (`PENDING`) → push `job_id` to **Redis + Celery** → return `202 Accepted` in **<200ms**.

---

## 2. Under the Hood: Crash Recovery, DLQs & Spend Circuit Breakers
- **Broker Ack Semantics (`acks_late=True`):** By default, queues mark a job "done" the instant a worker pulls it. If that worker OOMs mid-LLM-call, the job vanishes! With `acks_late=True` + visibility timeouts, unacknowledged tasks automatically requeue if a worker dies.
- **Exponential Backoff + Dead-Letter Queue (DLQ):** Retry transient `429/503` errors with jittered backoff; after 3 failures, move the payload to a `dead_letter` table/queue and alert you—never silently drop jobs.
- **Hard Spend Circuit Breaker:** Store per-job and daily dollar spend in Redis (`INCRBYFLOAT`). If a background agent exceeds e.g. `$0.25/job` or `$10/day`, trip the breaker immediately so a bug cannot drain your API balance overnight.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"Celery Redis FastAPI background tasks tutorial"* (15–20 min).
- **Read:** [Celery Docs](https://docs.celeryq.dev/) (*`acks_late`, Exponential Backoff, Retries*).
- **Do:** Wire FastAPI `/jobs` → Celery + Redis with `acks_late=True`, 2 retries, a DLQ fallback handler, and a `$0.25` per-job Redis spend cap.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
