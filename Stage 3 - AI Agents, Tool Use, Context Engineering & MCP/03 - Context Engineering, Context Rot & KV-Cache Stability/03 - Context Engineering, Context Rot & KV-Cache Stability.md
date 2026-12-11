# Element 3.3 — Context Engineering, Context Rot & KV-Cache Stability

> **Core Question:** *Why do long-running agents get dumber and 10× more expensive after 15 tool calls—and what one prompt-ordering rule saves huge TTFT and cost?*

---

## 1. Context Rot
Every tool call appends raw search results, HTML, or file contents into the context window. After 10–20 turns, the signal gets drowned in noise (**context rot**): the model forgets early instructions, repeats tool calls, and hits token limits.

**Fixes:**
- **Tool Output Truncation + Spill-to-Disk:** Never dump a 20,000-char log directly into context. Keep the first/last ~1,500 chars and save the full output to a scratch file path the agent can inspect if needed.
- **Compaction:** Once context reaches ~60% capacity, summarize older tool turns into a compact `<state_summary>` while keeping recent turns verbatim.
- **Progressive Disclosure:** Don't stuff 50 tool schemas and 10,000-token instructions upfront—load domain skills/instructions only when relevant.

---

## 2. Critical Production Secret: KV-Cache Prefix Stability
Prompt/KV caching hashes your input tokens **strictly from index `0` forward**.
- **Anti-Pattern (Cache Buster!):** Putting `Current time: 18:42:11` or dynamic memory snippets at the **very top** of your system prompt changes token #5 on every turn—**invalidating 100% of the KV cache**, causing 5–10× higher input costs and slower TTFT!
- **Production Rule:** Keep `System Prompt + Tool Definitions` **byte-identical at the top**; append dynamic timestamps, retrieved memories, and new messages **only at the end**.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"Context Engineering for AI Agents explained"* (10–20 min).
- **Read:** [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
- **Do:** Add a middleware hook to your Python ReAct loop that caps tool results at 1,500 chars (saving full text to `/tmp/`) and compacts older turns without touching the static system prefix.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
