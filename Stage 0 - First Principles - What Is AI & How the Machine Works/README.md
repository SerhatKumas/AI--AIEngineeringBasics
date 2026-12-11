# Stage 0: First Principles — What Is AI & How Does This Machine Actually Work?

> **Goal:** Build rock-solid university-level intuition before writing AI APIs or frameworks. By the end of Stage 0, AI will no longer feel like "magic"—you will understand what a model file physically is, how it learns from data, why GPUs make it fast, and why its 4 inherent limits create the entire field of AI Engineering.

---

## Lesson Index

1. [01 - Traditional Software vs AI](./01%20-%20Traditional%20Software%20vs%20AI/01%20-%20Traditional%20Software%20vs%20AI.md) — `if/else` rules vs. learned functions (`AI → ML → Deep Learning → GenAI`)
2. [02 - Inside the Machine - Weights, Parameters & Neural Networks](./02%20-%20Inside%20the%20Machine%20-%20Weights%2C%20Parameters%20%26%20Neural%20Networks/02%20-%20Inside%20the%20Machine%20-%20Weights%2C%20Parameters%20%26%20Neural%20Networks.md) — What a model actually is on disk (weights, neurons, activations)
3. [03 - How the Machine Learns - Loss & Gradient Descent](./03%20-%20How%20the%20Machine%20Learns%20-%20Loss%20%26%20Gradient%20Descent/03%20-%20How%20the%20Machine%20Learns%20-%20Loss%20%26%20Gradient%20Descent.md) — Loss functions, backpropagation, learning rate, and overfitting
4. [04 - How Modern LLMs Are Constructed - Pre-Training, SFT & RLHF](./04%20-%20How%20Modern%20LLMs%20Are%20Constructed%20-%20Pre-Training%2C%20SFT%20%26%20RLHF/04%20-%20How%20Modern%20LLMs%20Are%20Constructed%20-%20Pre-Training%2C%20SFT%20%26%20RLHF.md) — How "internet autocomplete" becomes a helpful assistant
5. [05 - Attention, GPUs & Precision Math](./05%20-%20Attention%2C%20GPUs%20%26%20Precision%20Math/05%20-%20Attention%2C%20GPUs%20%26%20Precision%20Math.md) — Self-attention (`Q, K, V`), CPU vs. GPU memory bandwidth, and `FP16`/`INT4` VRAM math
6. [06 - Core Limits of the Machine](./06%20-%20Core%20Limits%20of%20the%20Machine/06%20-%20Core%20Limits%20of%20the%20Machine.md) — Hallucinations, knowledge cutoffs, statelessness, and why Stages 1–6 exist

---

## Stage 0 Hands-On Projects (Intuition Builders)

### Project 0.1 — Visual Neural Net Lab (`playground.tensorflow.org`)
- [ ] Open [TensorFlow Playground](https://playground.tensorflow.org).
- [ ] Solve the **Circle** dataset (show why 0 hidden layers fails and 1 hidden layer succeeds).
- [ ] Solve the **Spiral** dataset and observe how **learning rate** (`0.001` vs. `10`) affects training.
- [ ] Intentionally trigger **overfitting** by turning up noise + adding extra layers/neurons and watching *Test Loss* rise while *Training Loss* drops.
- [ ] Write a short note in your own words explaining **weights, activation functions, loss, learning rate, and overfitting**.

### Project 0.2 — 30-Line Pure-Python "Baby Autocomplete Machine"
- [ ] Create a small Python script (zero AI libraries—only built-in `collections` and `random`) that reads a sample text file (e.g., 5–10 paragraphs of docs or a story).
- [ ] Build a bigram/trigram probability map: `word -> Counter(possible_next_words)`.
- [ ] Generate a 30-word sentence by repeatedly sampling the next word using `random.choices()` weighted by frequency.
- [ ] Compare **greedy decoding** (always picking the #1 most common next word—gets stuck in loops!) vs. **weighted sampling** (more creative, occasionally makes nonsense!).
- [ ] Notice the core insight: **An LLM is an ultra-scaled neural version of this exact next-token probability machine.**
