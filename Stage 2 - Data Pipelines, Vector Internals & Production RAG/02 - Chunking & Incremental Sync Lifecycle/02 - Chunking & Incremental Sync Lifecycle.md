# Element 2.2 — Chunking & Incremental Sync Lifecycle

> **Core Question:** *How do you split documents without cutting meaning in half—and update a vector database when files change without re-embedding everything?*

---

## 1. Chunking Strategies That Actually Work
Fixed 500-character splitting cuts sentences mid-thought and strips away which section/document the chunk came from.
- **Structure-Aware / Markdown Splitting:** Split along `# / ## / ###` headers and preserve breadcrumb metadata (`doc_title > section > subsection > page`).
- **Parent-Child (Small-to-Big) Retrieval:** Embed small, crisp **child chunks** (~200 tokens) for high-precision vector matching, then hand the LLM the larger **parent section** (~800 tokens) so it gets full context!
- **Contextual Retrieval:** Prepend a 1–2 sentence document/section summary to each chunk before embedding so standalone pronouns (*"it increased by 12%"*) retain full subject context.

---

## 2. Production Incremental Sync (`sha256` Manifest)
Real knowledge bases change daily. Never wipe and re-embed 10,000 docs on every run:
1. Maintain a `documents` table in Postgres with `(doc_id, source_uri, sha256_hash, updated_at)`.
2. On sync:
   - Hash unchanged → **skip** (`$0` embedding cost).
   - Hash changed → **delete old chunks by `doc_id`**, insert new chunks, update hash inside a transaction.
   - File removed from source → **purge orphaned chunks** so deleted policies aren't cited!

---

## 3. Watch, Read & Do
- **Watch:** YouTube — *"5 Levels of Text Splitting / Chunking for RAG"* by **Greg Kamradt** (~15–20 min).
- **Read:** Anthropic Engineering Blog (*Contextual Retrieval*).
- **Do:** Write a sync script over a local folder of `.md` files using `hashlib.sha256` + SQLite/Postgres that handles **Add, Update, and Delete** cleanly.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
