# Element 4.1 — Hybrid Automation Architecture (`n8n` + `FastAPI`)

> **Core Question:** *Why build with `n8n + FastAPI` instead of doing everything in Python or everything in no-code?*

---

## 1. Split Responsibilities Cleanly
- **Use `n8n` for the "Glue":** Webhooks, cron schedules, OAuth token refresh across 200+ SaaS apps (Gmail, Slack, Calendar, HubSpot, Notion, Jira), and interactive Slack/Telegram approval steps.
- **Use `FastAPI` for the "Brains":** RAG pipelines, Pydantic validation, multi-step LangGraph agents, unit tests (`pytest`), and version-controlled Python logic.

```text
[Gmail / Webhook / Cron]
         │
         ▼
   [n8n Orchestrator] ──► [Slack / Telegram Approval]
         │
         ▼ (Signed HTTP / Queue)
 [FastAPI AI Service] ──► [LLM + RAG + Tools] ──► [DB / CRM Update]
```

Never cram 300 lines of prompt logic inside an `n8n` JavaScript node—and never waste 2 weeks building Gmail OAuth refresh flows in Python when `n8n` gives it to you in 2 minutes.

---

## 2. Watch, Read & Do
- **Watch:** YouTube — *"I Built a RAG Pipeline in Python. Then I Connected It to n8n in 30 Minutes"* (~30 min) & *"Build Your First AI Agent in 5 Minutes"* (~5 min).
- **Read:** [n8n Official Docs](https://docs.n8n.io/) (*Webhook Node, HTTP Request Node, Wait / HITL*).
- **Do:** Run `n8n` locally via Docker (`docker compose`), trigger a webhook with `curl`, call a local FastAPI endpoint, and send the structured JSON response to Slack or Telegram.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
