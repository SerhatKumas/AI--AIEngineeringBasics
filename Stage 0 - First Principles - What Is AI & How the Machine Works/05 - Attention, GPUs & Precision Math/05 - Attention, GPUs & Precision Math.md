# Element 0.5 — Under the Hood: Attention (`Q, K, V`), GPUs & Precision Math

> **Core Question:** *How did Transformers understand context across whole pages—and how can multiplying billions of weights produce an answer in 300 milliseconds?*

---

## 1. Why Transformers & Self-Attention (`Q, K, V`) Changed Everything

Before 2017, language models (RNNs) read text **one word at a time, left to right**, forgetting early words in long paragraphs and unable to parallelize training across GPUs.

The **Transformer** fixed this with **Self-Attention**: every token looks at every other token *simultaneously* to figure out context.

Consider: `"The bank by the river was muddy."` vs. `"The bank approved my loan."`
The word `"bank"` starts with the same static vector—until **Attention** updates its meaning by looking at `"river"` or `"loan"`:
- **Query (`Q`):** *"What context am I looking for?"* (`"bank"` asks: am I money or water?)
- **Key (`K`):** *"What information do I advertise?"* (`"river"` advertises: geography/water!)
- **Value (`V`):** *"If we match, here is the meaning vector I pass to you."*

**The Catch ($O(n^2)$ Scaling):** Every token compares its Query against every other token's Key. Double the prompt length → **4× more attention comparisons** (which is why **KV Caching** and smart context management in Stages 1–3 matter so much!).

---

## 2. Why Does AI Answer So Fast? (Training vs. Inference & CPU vs. GPU)

- **Training** runs forward *and* backward passes across trillions of tokens for **months** on thousands of GPUs.
- **Inference** (when you call the API) keeps all weights **frozen** and runs **one forward pass per generated token**.

Why can a **GPU** do this 50–100× faster than a **CPU**?

| Hardware | Architecture | Strength |
| :--- | :--- | :--- |
| **CPU** | 8–64 huge, ultra-smart cores + branch prediction | Sequential `if/else` app logic, OS, databases |
| **GPU** | 10,000+ tiny simple cores + **High Bandwidth Memory (HBM)** | Multiplying giant matrices in parallel (`Tensor Cores`) |

Neural network inference is 95% **giant matrix multiplications** (`W × x`). A GPU multiplies millions of numbers in **one clock cycle** while feeding weights from ultra-fast HBM VRAM (e.g., 3+ TB/sec on an H100 vs. ~50–100 GB/sec on standard DDR5 CPU RAM!).

---

## 3. Precision & VRAM Math (`FP16` vs `INT8` vs `INT4`)

Every parameter is a number stored in GPU VRAM. How many bytes per number?

| Precision | Bytes / Param | 7B Model VRAM | 70B Model VRAM | Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **FP32** (Full) | 4 bytes | ~28 GB | ~280 GB | Training / reference |
| **FP16 / BF16** | 2 bytes | ~14 GB | ~140 GB | Standard serving accuracy |
| **INT8** (Quantized) | 1 byte | ~7 GB | ~70 GB | Minimal quality drop, ~2× faster decode |
| **INT4 / AWQ / GGUF** | 0.5 bytes | ~3.5 GB | ~35 GB | Runs on a laptop/single GPU, slight nuance loss |

**Aha Moment:** When generating tokens one by one, the GPU must stream *all* model weights from VRAM for *each* token. Cutting weight size in half (`FP16 → INT8`) cuts memory traffic in half—directly boosting **Tokens Per Second (TPS)**!

---

## 4. Watch, Read & Do

- **Watch:**
  - YouTube — *"Attention in transformers, step-by-step | Deep Learning Chapter 6"* by **3Blue1Brown** (~26 min).
  - YouTube — *"Why AI Needs GPUs: CPU vs GPU Explained Simply"* (<5 min) OR *"GPU vs CPU for AI Workloads"* (<12 min).
- **Read:** Search & read NVIDIA's short overview *"What Is AI Inference?"*.
- **Do:** Run this 10-line Python benchmark in your terminal to feel why vectorized matrix math crushes Python loops:
```python
import time, random
# Try 300x300 pure Python loop vs 1000x1000 NumPy matmul (install numpy if needed)
```
Compare a nested `for`-loop matrix multiply against `numpy.matmul(A, B)` and watch how orders-of-magnitude speedup happens even on a CPU before touching a GPU.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
