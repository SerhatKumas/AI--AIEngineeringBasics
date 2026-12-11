# Element 2.5 — Query Transformation, Agentic & GraphRAG, Recall@K & Prompt Caching

> **Core Question:** *How do you measure retrieval quality mathematically before tweaking prompts—and when is Long Context + Prompt Caching actually better than RAG?*

---

## 1. Measure Retrieval First (`Recall@K` & `MRR`)
Never blame the LLM until you verify the right chunks actually reached its context window!
- **`Recall@5`:** In what % of test queries did the ground-truth document appear inside the top 5 retrieved chunks?
- **`MRR` (Mean Reciprocal Rank):** How high up in the ranking did the first correct chunk land ($\frac{1}{\text{rank}}$)?

---

## 2. Query Transformation & Routing
Users ask messy, multi-part questions (*"Compare Q3 revenue vs Q4 and explain why churn spiked"*):
- **Query Decomposition:** Break complex prompts into 2–3 focused sub-queries, retrieve in parallel, and merge.
- **HyDE (Hypothetical Document Embeddings):** Generate a quick hypothetical answer paragraph and embed *that* so query phrasing matches document style.
- **Agentic RAG:** Let a lightweight router decide whether a query needs **Vector Search**, a **SQL query** (counts/aggregations), or **Web Search**.
- **GraphRAG:** Extract an entity-relationship graph when questions require multi-hop relational synthesis across dozens of documents.

---

## 3. RAG vs. Long Context + Prompt Caching
- Use **Long Context + Prompt Caching** when your corpus is small/static (<100K tokens, e.g., one codebase module or a 60-page contract)—cached prefixes slash input cost by 50–90% and skip chunking completely.
- Use **RAG** when your data is large (millions of tokens), changes constantly, or requires strict per-user RBAC and low per-query token cost.

---

## 4. Watch, Read & Do
- **Watch:** DeepLearning.AI Short Course — *Building and Evaluating Advanced RAG* (8–12 min lessons).
- **Read:** Anthropic / OpenAI *Prompt Caching* docs & Microsoft *GraphRAG* overview.
- **Do:** Create a 20-question JSON benchmark (`query → expected_doc_id`) and measure `Recall@5` & `MRR` before and after hybrid search + reranking.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
