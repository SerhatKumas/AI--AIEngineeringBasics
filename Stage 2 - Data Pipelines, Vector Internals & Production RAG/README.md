# Stage 2: Data Pipelines, Vector Internals & Production RAG

> **Goal:** Move beyond naive "chunk & embed" demos—understand how HNSW graphs, BM25, RRF, Cross-Encoders, and multi-tenant pre-filtering work internally and how retrieval breaks in production.

---

## Lesson Index

1. [01 - Document Ingestion & Multimodal Parsing](./01%20-%20Document%20Ingestion%20%26%20Multimodal%20Parsing/01%20-%20Document%20Ingestion%20%26%20Multimodal%20Parsing.md) — Layout detection, tables, and chart captioning with `Docling`
2. [02 - Chunking & Incremental Sync Lifecycle](./02%20-%20Chunking%20%26%20Incremental%20Sync%20Lifecycle/02%20-%20Chunking%20%26%20Incremental%20Sync%20Lifecycle.md) — Parent-child/contextual chunking and `sha256` incremental upserts
3. [03 - Embeddings, Vector Math, HNSW & Multi-Tenant RBAC](./03%20-%20Embeddings%2C%20Vector%20Math%2C%20HNSW%20%26%20Multi-Tenant%20RBAC/03%20-%20Embeddings%2C%20Vector%20Math%2C%20HNSW%20%26%20Multi-Tenant%20RBAC.md) — Cosine vs. dot product, HNSW internals, and inline RBAC filtering
4. [04 - BM25, RRF & Bi-Encoders vs Cross-Encoders](./04%20-%20BM25%2C%20RRF%20%26%20Bi-Encoders%20vs%20Cross-Encoders/04%20-%20BM25%2C%20RRF%20%26%20Bi-Encoders%20vs%20Cross-Encoders.md) — Lexical search, rank fusion math, and two-stage reranking
5. [05 - Query Transformation, Agentic & GraphRAG, Recall@K & Prompt Caching](./05%20-%20Query%20Transformation%2C%20Agentic%20%26%20GraphRAG%2C%20Recall%40K%20%26%20Prompt%20Caching/05%20-%20Query%20Transformation%2C%20Agentic%20%26%20GraphRAG%2C%20Recall%40K%20%26%20Prompt%20Caching.md) — Measuring Recall@K/MRR and knowing when Long Context beats RAG

---

## Stage 2 Hands-On Projects

- [ ] **Project 2.1 — Developer Docs Q&A Engine (Core RAG):** Ingest a real open-source framework's docs/repo into `pgvector` or `Qdrant`, implement parent-child/contextual chunking, measure baseline Recall@5/MRR, and return answers with clickable source citations and strict "I don't know" grounding.
- [ ] **Project 2.2 — Hybrid + Reranked Multimodal PDF Analyzer:** Parse table- and chart-heavy PDFs (`Docling` + vision summaries), combine BM25 + vector search with RRF and a cross-encoder reranker, and support incremental `sha256` file re-indexing.
- [ ] **Project 2.3 — Multi-Tenant Knowledge Base API:** FastAPI RAG backend with user/team auth (`tenant_id` / role pre-filtering) guaranteeing zero cross-tenant leakage, prompt caching, and Agentic RAG routing (docs vs. structured SQL).
