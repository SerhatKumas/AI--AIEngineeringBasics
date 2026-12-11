# Element 6.2 — Automated Evals, Variance & Judge Calibration

> **Core Question:** *How do you prove a prompt or model upgrade actually improved quality—and avoid being fooled by stochastic runs or biased LLM judges?*

---

## 1. Golden Datasets & The RAG Triad (`RAGAS` / `DeepEval`)
Stop "vibe-checking" 3 manual prompts before merging. Maintain a **50+ case Golden Dataset** (real user logs + tricky edge cases + adversarial inputs) measuring:
- **Context Precision / Recall:** Did retrieval fetch the right facts without noise?
- **Faithfulness:** Is every claim in the answer strictly grounded in retrieved context (catching hallucinations)?
- **Answer Relevancy & Tool Trajectory:** Did the agent call the right tools with valid arguments?

---

## 2. Under the Hood: Statistical Rigor & Judge Biases
- **Single-Run Variance Lies:** Because LLMs sample stochastically, run critical evals across 3 trials and track **`pass@k`** (at least 1 of `k` passes) vs. **`pass^k`** (all `k` trials pass consistently—essential for enterprise reliability!).
- **LLM-as-a-Judge Biases:**
  1. **Verbosity Bias:** Judges reward longer, wordier answers over crisp accurate ones.
  2. **Position Bias:** In A/B pairwise comparisons, judges often favor whichever answer appears first (swap A/B order and average!).
  3. **Self-Preference:** Models slightly favor text written by their own model family.
- **Calibration Rule:** Always hand-label 30–50 examples first and verify your automated LLM judge agrees with your human labels before trusting it in CI/CD!

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"RAGAS Evaluation explained"* or *"DeepEval pytest for LLMs tutorial"* (10–15 min).
- **Read:** [RAGAS Docs](https://docs.ragas.io) & [DeepEval Docs](https://docs.confident-ai.com) (*Pytest, `GEval`, CI/CD*).
- **Do:** Build a 20-case golden JSON dataset, write `test_rag_evals.py` in `pytest` using DeepEval/RAGAS assertions, and wire it into a **GitHub Actions** workflow.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
