# Element 1.1 — How LLMs Work: Tokens, Context, Sampling, SSE & Latency

> **Core Question:** *What actually happens between sending a JSON payload to an LLM endpoint and receiving streamed words back?*

---

## 1. Tokens & Tokenization (BPE)
LLMs never see raw characters or words—they see integer **token IDs** produced by **Byte-Pair Encoding (BPE)** (~1 token ≈ 4 chars / 0.75 English words).
- **Under the Hood:** Common English words are 1 token (`"hello"`), while numbers (`"123456"` → `"123"` + `"456"`), Python indentation, and JSON punctuation fragment unevenly.
- **Why bugs happen:** This is why raw LLMs fail `"How many r's are in strawberry?"`—the model sees `[1616, 1775, 19412]` (`"straw"` + `"berry"`), not individual letters!
- **Watch:** YouTube — *"Transformers, the tech behind LLMs | Deep Learning Chapter 5"* by **3Blue1Brown** (~27 min, focus on tokenization/embeddings).
- **Read:** [OpenAI Tokenizer](https://platform.openai.com/tokenizer).
- **Do:** Tokenize a Python function, JSON object, and English paragraph in `tiktoken` and compare token counts.

---

## 2. Context Windows vs. Max Output Tokens
- **Context Window:** Total working memory for a single request:
  `System Prompt + Tool Schemas + Retrieved Docs + Chat History + Model Output`.
- **`max_tokens` (`max_completion_tokens`):** Only caps how long the *single assistant reply* can be.
- **Under the Hood:** Larger prompts grow the GPU's **KV Cache** linearly and increase attention computation, while burying facts in the middle degrades recall ("lost in the middle").
- **Watch:** YouTube — Search *"Context Window vs Max Tokens explained"* (5–10 min).
- **Do:** Write `trim_history_to_budget(messages, max_input_tokens=4000)` pinning the system prompt and dropping oldest turns.

---

## 3. Temperature & 4. Top-P (Nucleus Sampling)
Before emitting each token, the model outputs raw scores (**logits**) across ~100,000+ vocabulary tokens:
- **Temperature ($T$):** Divides logits before softmax ($z_i / T$).
  - `T = 0.0`: Greedy/near-deterministic (best for JSON extraction, SQL, classification). *Note: GPU floating-point batching can still cause rare tie flips even at 0!*
  - `T = 0.7–1.0`: Flattens probabilities so creative/less-obvious tokens get picked.
- **Top-P (Nucleus Sampling):** Keeps only the top tokens whose cumulative probability sums to `top_p` (e.g., `0.9` drops the weird tail).
- **Engineering Rule:** Tune **either** `temperature` **or** `top_p`—never both simultaneously.
- **Do:** Run an ambiguous prompt 5 times at `temperature=0.0` vs. `1.2` and diff the outputs.

---

## 5. System / Developer vs. User vs. Assistant Prompts
Message roles define your **trust boundary**:
- `system` / `developer`: Trusted developer rules, persona, and tool policies.
- `user`: Untrusted external input (user text, emails, scraped docs).
- `assistant`: Previous model replies or curated **few-shot examples**.
- **Rule:** Never `f"..."` interpolate untrusted user text into the `system` prompt—wrap untrusted text in explicit delimiters (`<user_input>...</user_input>`).
- **Read:** [Anthropic Prompting Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview).

---

## 6. Streaming & Server-Sent Events (SSE)
Instead of buffering a 10-second response, LLM APIs stream over **SSE** (`Content-Type: text/event-stream`):
```http
data: {"delta": {"content": "Hello"}}

data: {"delta": {"content": " world"}}

data: [DONE]
```
- **Under the Hood:** SSE uses standard unidirectional HTTP chunked transfer (works cleanly behind proxies/CDNs, unlike bidirectional WebSockets).
- **Critical Production Bug:** If a user closes their browser mid-stream, your FastAPI generator must catch `asyncio.CancelledError` and close the upstream LLM stream immediately—otherwise you keep paying for tokens nobody is reading!
- **Watch:** YouTube — *"WebSockets in 100 Seconds"* by **Fireship** (~2 min) + search *"Server-Sent Events explained"* (5–10 min).

---

## 7. Latency Metrics: TTFT vs. Tokens/Sec (Prefill vs. Decode)
Every LLM call has two completely different compute phases:
1. **Prefill (Compute-Bound):** Processes your *entire* input prompt in parallel to populate the Key-Value (KV) cache → determines **TTFT (Time to First Token)**.
2. **Decode (Memory-Bandwidth-Bound):** Generates 1 output token per forward pass, reading weights + KV cache from GPU HBM → determines **TPS (Tokens/Sec)** or **TPOT (Time Per Output Token)**.

$$\text{Total Latency} = \text{TTFT} + (\text{Output Tokens} - 1) \times \text{TPOT}$$

- **Do:** Instrument `time.perf_counter()` in a streaming script and measure TTFT & TPS on a 300-token prompt vs. a 5,000-token prompt.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
