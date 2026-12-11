# Stage 4: AI Automations & Event-Driven Workflows

> **Goal:** Combine visual OAuth orchestrators (`n8n`) with distributed backend engineering (`Redis/Celery`, idempotency, Dead-Letter Queues, spend circuit breakers) so automated workflows never double-bill or silently drop jobs.

---

## Lesson Index

1. [01 - Hybrid Automation Architecture (n8n + FastAPI)](./01%20-%20Hybrid%20Automation%20Architecture%20%28n8n%20%2B%20FastAPI%29/01%20-%20Hybrid%20Automation%20Architecture%20%28n8n%20%2B%20FastAPI%29.md) — OAuth/trigger glue in `n8n` + testable AI microservices in Python
2. [02 - Distributed Queues, Crash Recovery & Spend Circuit Breakers](./02%20-%20Distributed%20Queues%2C%20Crash%20Recovery%20%26%20Spend%20Circuit%20Breakers/02%20-%20Distributed%20Queues%2C%20Crash%20Recovery%20%26%20Spend%20Circuit%20Breakers.md) — `Redis + Celery`, `acks_late`, DLQs, and hard budget caps
3. [03 - Webhook Security, Idempotency & Confidence Routing](./03%20-%20Webhook%20Security%2C%20Idempotency%20%26%20Confidence%20Routing/03%20-%20Webhook%20Security%2C%20Idempotency%20%26%20Confidence%20Routing.md) — Constant-time HMAC verification, Redis `SET NX`, and HITL triage
4. [04 - Browser & Computer Use Automation (Playwright)](./04%20-%20Browser%20%26%20Computer%20Use%20Automation%20%28Playwright%29/04%20-%20Browser%20%26%20Computer%20Use%20Automation%20%28Playwright%29.md) — Accessibility Trees (AXTree) & ARIA locators over brittle CSS selectors

---

## Stage 4 Hands-On Projects

- [ ] **Project 4.1 — Autonomous Customer Support & Inbox Triage Pipeline:** **n8n + FastAPI + Redis** pipeline reading tickets/emails, checking your Stage 2 RAG KB, drafting replies, and routing low-confidence drafts to Slack/Telegram with Approve/Edit/Reject buttons.
- [ ] **Project 4.2 — Event-Driven Lead-to-CRM Enrichment Agent:** Triggered via HMAC-verified, idempotent webhook → Celery worker with DLQ + spend circuit breaker → researches company, scores fit in Pydantic, and updates CRM/Notion with full audit logs.
- [ ] **Project 4.3 — Browser-Use / Playwright Scraping & Form-Filling Worker:** Queued worker using AXTree/ARIA locators on a JS-rendered site without an API, handling auth state and retries cleanly.
