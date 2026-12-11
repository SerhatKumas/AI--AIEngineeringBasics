# Element 2.4 — BM25, RRF & Bi-Encoders vs. Cross-Encoders

> **Core Question:** *Why does pure semantic search miss exact error codes like `E-4001`, and why does adding a two-stage Reranker boost precision dramatically?*

---

## 1. Hybrid Search: BM25 + Dense Vectors
- **Dense Vectors** excel at synonyms and intent (*"reset login"* ↔ *"forgot password"*), but compress exact tokens into fuzzy averages—missing product SKUs, function names, and error codes (`E-4001`).
- **BM25 (Lexical Search):** Probabilistic keyword scoring combining **Term Frequency** (with diminishing returns), **Inverse Document Frequency** (rare words weigh more), and **Document Length Normalization**.

### Merging Incompatible Scales with RRF
You cannot add a cosine score (`0.78`) to a BM25 score (`14.3`). **Reciprocal Rank Fusion (RRF)** ignores raw scores and fuses purely by rank position:
$$\text{RRF}(d) = \sum_{r \in \text{retrievers}} \frac{1}{60 + \text{rank}_r(d)}$$
Any document appearing near the top of *both* BM25 and Vector lists rises straight to #1.

---

## 2. Bi-Encoders vs. Cross-Encoders (Two-Stage Reranking)
| Architecture | How It Works | Speed | Accuracy | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Bi-Encoder** | Embeds `query` and `doc` **independently** into 2 vectors | Ultra-fast (millions in ms) | Good | **Stage 1:** Fetch top 25–50 candidates |
| **Cross-Encoder** | Feeds `[query + doc]` **together** into full self-attention | Slow (can't precompute) | Exceptional | **Stage 2:** Rerank top 25 → keep top 5 |

---

## 3. Watch, Read & Do
- **Watch:**
  - YouTube — *"Hybrid Search Explained: Why RAG Needs Keywords + Vectors"* by **Schovia** (~10–15 min).
  - YouTube — *"RAG Reranking Explained: How To Improve RAG Results"* by **Pixegami** (~10–15 min).
  - YouTube — *"The Complete Guide to Hybrid Search in RAG (BM25 + Embeddings + Reranker)"* by **Dave Ebbelaar** (~20–25 min).
- **Read:** [Qdrant Hybrid Search & RRF Docs](https://qdrant.tech/documentation/) & `sentence-transformers` *CrossEncoder* docs.
- **Do:** Write RRF in 15 lines of pure Python merging a BM25 ranking and vector ranking, then test `BAAI/bge-reranker-base` on 10 keyword-heavy error-code queries.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
