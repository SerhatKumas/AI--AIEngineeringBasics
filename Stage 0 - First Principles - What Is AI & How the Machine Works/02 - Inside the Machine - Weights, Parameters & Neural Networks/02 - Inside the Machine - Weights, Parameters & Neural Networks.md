# Element 0.2 — Inside the Machine: Weights, Parameters & Neural Networks

> **Core Question:** *When people say "run Llama-3-8B" or "GPT queries a model," what is physically inside that machine? Is it code? A database?*

---

## 1. What an AI Model Actually Is on Disk

Surprise: **An AI model is NOT a database of facts and NOT a folder of Python `if/else` statements.**

If you download an open-weight model (like Llama 3 8B or Qwen 2.5 7B), what you actually download is:
1. A relatively small piece of math code (~500 lines describing the Transformer layers).
2. A giant binary file (e.g., `model.safetensors`, ~16 GB) containing **8 billion floating-point numbers** called **weights** (or **parameters**).

That's it. Everything the model "knows" about English grammar, Python syntax, world history, and logic is compressed into those billions of decimal numbers, just like a JPEG compresses an image into numbers.

---

## 2. The Building Block: One Artificial Neuron

Forget biological brains for a second. Mathematically, a single **neuron** is just a weighted vote:

```text
Inputs (x)       Weights (w)
  x1 ──(× w1)──┐
  x2 ──(× w2)──┼──► Sum + Bias (b) ──► Activation (ReLU) ──► Output (y)
  x3 ──(× w3)──┘
```

In plain Python, one neuron is literally 2 lines:
```python
raw_score = (x1 * w1) + (x2 * w2) + (x3 * w3) + bias
output = max(0.0, raw_score)  # ReLU activation function!
```

### Why Do We Need an Activation Function (like `ReLU`)?
If you stack 100 layers of pure linear math (`x * w + b`) without a non-linear switch (`ReLU`), math collapses them into a single straight line—it could never learn a curve, a circle, or human language!

**`ReLU(z) = max(0, z)`** simply acts as a tiny non-linear hinge: negative numbers become `0`, positive numbers pass through. Combine thousands of hinges together, and the network can bend space into **any** complex shape (a dog vs. a cat, valid Python vs. syntax error).

---

## 3. Why "Deep" Neural Networks? (Hierarchical Features)

Stacking neurons into **layers** lets the machine build abstractions step by step:

```text
[Input Layer]  ──►  [Hidden Layer 1]  ──►  [Hidden Layer 2]  ──►  [Output Layer]
 Raw pixels          Edges & curves         Eyes, ears, fur        "Cat: 94%"
   or                   or                     or                    or
 Raw tokens         Grammar & parts        Intent & meaning       Next token
```

- **Input Layer:** Receives numbers (pixel brightness, or token embedding vectors).
- **Hidden Layers:** Intermediate transformations. Modern LLMs have **32 to 128+ layers** stacked deep.
- **Output Layer:** Produces probabilities over every possible answer (e.g., 100,000+ possible next tokens in the dictionary).

---

## 4. What Does "7B" vs. "70B" Parameters Mean?

- **Parameter = 1 trainable number** (a weight or bias) inside the network.
- **7B model** = 7 billion numbers.
- **70B model** = 70 billion numbers.
- More parameters = higher capacity to store nuanced patterns and reasoning—**but** slower inference and much more GPU memory (VRAM) required.

---

## 5. Watch, Read & Do

- **Watch:** YouTube — *"But what is a neural network? | Deep learning chapter 1"* by **3Blue1Brown** (~19 min).
- **Read:** Open [TensorFlow Playground](https://playground.tensorflow.org) and hover over the network UI (features, weights represented by blue/orange line thickness, hidden layers, activation dropdown).
- **Do:**
  1. In TensorFlow Playground, select the **Circle** dataset (orange dots inside a blue ring).
  2. Set **0 hidden layers** and click Play. Watch it fail—a single linear boundary can only draw a straight line!
  3. Add **1 hidden layer with 4 neurons** (`ReLU`) and click Play. Watch 4 straight hinges combine into a polygon that cleanly separates the circle.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
