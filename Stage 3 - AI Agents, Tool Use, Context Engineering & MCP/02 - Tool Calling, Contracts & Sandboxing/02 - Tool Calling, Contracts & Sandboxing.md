# Element 3.2 — Tool Calling, Contracts & Sandboxing

> **Core Question:** *Does an LLM actually execute functions on its server—and how do you prevent an agent from dropping tables or running `rm -rf`?*

---

## 1. Under the Hood: How Tool Calling Actually Works
An LLM **never runs code itself**. Tool calling is just structured text generation plus a handshake in your loop:
```text
1. Your Code sends: prompt + tool JSON schemas
2. LLM Server returns: stop_reason = "tool_use", name = "run_sql", args = {"sql": "SELECT ..."}
3. YOUR Python Code executes run_sql("SELECT ...") safely in your backend/sandbox
4. Your Code appends: {"role": "tool", "content": "<query rows or error message>"}
5. Your Code makes a brand-new API request so the LLM reads the tool output!
```

---

## 2. Designing LLM-Friendly Tools & Sandboxes
- **Treat tool schemas like an API for a smart teammate:** Clear names, strict types/enums, concise outputs (don't dump 50,000 JSON chars when 5 fields suffice), and **actionable error messages** (*"Column 'user' not found; available columns: user_id, email"*) so the model self-corrects on retry!
- **Sandboxing & Guardrails:**
  - Always enforce `max_steps` and `max_tool_calls`.
  - Give SQL agents a **PostgreSQL `READ ONLY` role** with `statement_timeout = 3000`.
  - Run agent-written Python/shell inside ephemeral **Docker / E2B sandboxes** with no host filesystem or production secrets mounted.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"Function Calling / Tool Use in LLMs best practices"* (10–15 min).
- **Read:** [Anthropic: Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents).
- **Do:** Create `run_readonly_sql(query)` backed by a Postgres read-only user with a 3s timeout; intentionally pass a bad column name and watch the agent read the DB error and fix its own query.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
