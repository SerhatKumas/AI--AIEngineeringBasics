# Element 1.3 — Token Budgeting, Local Models (`Ollama`) & LLM Gateways

> **Core Question:** *How do you develop and test AI systems without burning API credits—and prevent one bug or upstream outage from taking down production?*

---

## 1. Local Dev Models with `Ollama`
Running models locally via **Ollama** exposes an OpenAI-compatible HTTP endpoint at `http://localhost:11434/v1`:
- **Zero cost & offline:** Ideal for testing streaming, retry logic, and RAG plumbing before calling paid frontier models.
- **Privacy:** Keeps sensitive local files off third-party clouds.
- **Reality check:** Local 7B–8B quantized models (`llama3.2`, `qwen2.5:7b`) are weaker at complex multi-step tool calling than frontier models—great for dev plumbing, verify final prompts on production models.

---

## 2. Multi-Provider LLM Gateways (`LiteLLM` / Custom Router)
Never hardcode a single vendor SDK across 20 files. Put a thin **Gateway Layer** in front of providers to centralize:
1. **Model Routing:** Send simple classification/extraction to fast/cheap models; route hard reasoning to frontier models.
2. **Automatic Fallbacks & Backoff:** On `429 RateLimitError` or `503`, retry with jittered exponential backoff, then fail over to a secondary provider.
3. **Token-Bucket Rate Limiting & Spend Logging:** Track `prompt_tokens`, `completion_tokens`, latency, and estimated `$` cost on every request.

---

## 3. Token Budgeting Math
Always calculate input + output cost **before** shipping:
```text
1,000 requests/day × (3,000 input tokens + 500 output tokens)
= 3M input + 0.5M output tokens/day → 90M input + 15M output/month
```
Count input tokens pre-flight (`tiktoken`) and fail fast (`413 Payload Too Large`) or compact history before hitting context limits.

---

## 4. Watch, Read & Do
- **Watch:** YouTube — *"How To Build an API with Python (LLM Integration, FastAPI, Ollama & More)"* (~20 min).
- **Read:** [Ollama Docs](https://ollama.com/) & [LiteLLM Docs](https://docs.litellm.ai/).
- **Do:** Pull `qwen2.5:7b` or `llama3.2` in Ollama, measure its local TTFT/TPS, and build a 40-line wrapper that switches between local Ollama and a cloud model via one `MODEL_NAME` environment variable.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
