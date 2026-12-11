# Element 2.3 — Embeddings, Vector Math, HNSW & Multi-Tenant RBAC

> **Core Question:** *How does a vector database search 10 million embeddings in 15 milliseconds—and how can naive filtering leak private tenant data or return empty results?*

---

## 1. Vector Math Under the Hood
An **embedding model** maps text into a dense floating-point vector (e.g., 1,536 dimensions) where semantically similar meanings point in similar directions.
- **Cosine Similarity vs. Dot Product:** When vectors are L2-normalized ($\|v\| = 1$), Cosine Similarity equals Dot Product ($\mathbf{a} \cdot \mathbf{b}$)—eliminating expensive norm divisions at query time!
- **Critical Rule:** Vectors from different models (`text-embedding-3-small` vs. `bge-base`) live in completely incompatible coordinate spaces—**never** mix models in the same index without re-embedding!

---

## 2. How HNSW (Hierarchical Navigable Small World) Works
Exact $O(N)$ brute-force comparison slows down at millions of chunks. **HNSW** achieves $O(\log N)$ Approximate Nearest Neighbor (ANN) search using a multi-layer skip-list graph:
- **Top layers:** Sparse long-range highways to jump quickly across the vector space.
- **Bottom layer:** Dense local neighborhood graph for fine-grained recall.
- **Key Knobs:** `M` (links per node → higher = better recall, more RAM) and `ef_search` (search beam width → higher = better recall, slightly slower queries).

---

## 3. Multi-Tenancy & The Post-Filtering Trap
**Never** fetch top-10 vectors globally and filter `WHERE tenant_id = 'user_42'` in Python afterward—if User 42's chunks weren't in the global top 10, you return **0 results**!

Always use **native DB inline/pre-filtering** (Qdrant payload indexes or `pgvector` iterative scans / partitioned indexes) so access control (`tenant_id`, `role`, `department`) is enforced *during* graph traversal.

---

## 4. Watch, Read & Do
- **Watch:** YouTube — *"Are Vector Databases Still Needed? RAG, AI Agents & Search"* by **IBM Technology** (~10 min) + search *"HNSW vector search explained visually"* (8–12 min).
- **Read:** [Qdrant Docs](https://qdrant.tech/documentation/) (*HNSW & Payload Filtering*) & [pgvector README](https://github.com/pgvector/pgvector).
- **Do (No-DB Drill):** Compute cosine similarity from scratch in 15 lines of `numpy` over 50 embedded sentences; then index them in `pgvector`/Qdrant with `tenant_id` filters and verify User A can never retrieve User B's chunks.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
