# Element 3.1 — Workflows vs. Agents & Core Agent Patterns

> **Core Question:** *When should you build a simple deterministic workflow vs. an autonomous agent loop—and how does a ReAct agent work in 60 lines of plain Python?*

---

## 1. The Most Important Rule: Don't Use an Agent When a Workflow Works
- **Workflows:** Code orchestrates the LLM in predictable paths (prompt chaining, intent router, parallel fan-out + aggregator). Fast, cheap, easy to test, 100% predictable control flow.
- **Agents:** The **LLM itself** chooses which tools to call and how many iterations to run in a loop until the goal is reached. Use this *only* when the steps cannot be known ahead of time (open-ended research, debugging code, multi-step investigation).

---

## 2. Core Patterns
1. **ReAct (Reason + Act):** Loop: `Think → Call Tool → Observe Result → Repeat` until final answer or `max_steps`.
2. **Plan-and-Execute:** Planner drafts a checklist upfront; cheaper executor models run steps; replanner adjusts on failures.
3. **Evaluator-Optimizer (Reflection):** Generator drafts code/copy; Critic checks against rubric or unit tests and feeds errors back.
4. **Human-in-the-Loop (HITL):** Pause execution before high-risk actions (sending emails, charging cards, running writes) for human approval.

---

## 3. Watch, Read & Do
- **Watch:** DeepLearning.AI Short Course — *AI Agents in LangGraph* (first 3 lessons, ~10 min each).
- **Read:** [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) *(Mandatory read)*.
- **Do (No-Framework Drill):** Write a **~60-line pure-Python ReAct loop** (`while step < max_steps`) with 2 simple tools (`search_docs`, `calculator`) using raw SDK tool calls *before* installing `LangGraph`.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
