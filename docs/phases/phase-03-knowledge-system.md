# Phase 3: Knowledge System (RAG)

**Duration:** Weeks 6–7 (10 working days)  
**GitHub Milestone:** `Phase 3 — Knowledge System (RAG)`  
**Release Tag on Completion:** `v0.3.0`  
**Label:** `phase-03`  
**Goal:** Build the internal operational knowledge base from scratch — author realistic runbooks/architecture docs, implement paragraph-aware chunking, generate embeddings, store vectors in `pgvector`, and expose semantic retrieval via FastAPI.

---

## Scope & Boundaries

**In this phase:**
- Pure Python paragraph-aware document chunker with configurable overlap
- Async embedding wrapper (`text-embedding-3-small`, 1536 dimensions) with batching
- 10–15 realistic operational Markdown documents in `knowledge_base/documents/`
- Idempotent ingestion CLI script (`scripts/ingest_documents.py`)
- `POST /knowledge/search` endpoint using pgvector cosine similarity + relevance threshold
- Unit tests for chunker + integration tests for retrieval

**Explicitly NOT in this phase:**
- No LLM chat/completion calls yet (that is Phase 4)
- No LangGraph workflow yet (Phase 5)

---

## Read Before Writing Code

1. OpenAI Docs: *Embeddings* guide (`platform.openai.com/docs/guides/embeddings`)
2. `pgvector` README: *Indexing* (IVFFlat vs HNSW) and *Querying* (`<=>` cosine distance)
3. `docs/explanations/what-is-rag.md` & `docs/explanations/what-is-pgvector.md`
4. `docs/architecture/rag-system.md`
5. Python standard library docs: `pathlib`, `hashlib`, `re`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 5–6 (Sprint 5): Seed Docs, Chunker & Embedder
1. **Issue #1 — Author 10–15 Operational Seed Documents** (`docs/phase-03-seed-knowledge-base`)
   - Write realistic, internally consistent Markdown files in `knowledge_base/documents/` (see list in `docs/architecture/rag-system.md`) with YAML frontmatter or clear title/service tags (`payment-api`, `auth-service`, `notification-service`, `order-service`, `postgres-primary`).
2. **Issue #2 — Implement Document Chunker** (`feature/phase-03-document-chunker`)
   - Build pure-Python chunker (`src/knowledge/chunker.py`) splitting by paragraphs, preserving headers/code blocks, with token estimation and overlap. Write thorough pytest unit tests.
3. **Issue #3 — Implement Async Batch Embedder** (`feature/phase-03-batch-embedder`)
   - Build `src/knowledge/embedder.py` supporting single-query and batch embedding with retry/rate-limit handling.

### Week 7 (Sprint 6): Ingestion, Search API & Quality Tuning
4. **Issue #4 — Implement Idempotent Ingestion Script** (`feature/phase-03-ingestion-script`)
   - Write `scripts/ingest_documents.py` that hashes document content (`sha256`), skips unchanged files or cleanly replaces stale chunks on update, embeds in batches, and stores in `documents` + `document_chunks`.
5. **Issue #5 — Implement `POST /knowledge/search` Endpoint** (`feature/phase-03-vector-search`)
   - Implement cosine similarity query (`1 - (embedding <=> :vec)`) with optional `service_filter` and `min_score` threshold.
6. **Issue #6 — Retrieval Quality Verification Suite** (`test/phase-03-retrieval-tests`)
   - Test 10+ queries across different services and verify the top-5 results match expected source files without cross-service pollution.

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
ai-service/
├── knowledge_base/
│   └── documents/                # 10–15 realistic operational .md files
├── scripts/
│   └── ingest_documents.py
├── src/
│   ├── knowledge/
│   │   ├── __init__.py
│   │   ├── chunker.py            # chunk_document(text, metadata, chunk_size, overlap)
│   │   ├── embedder.py           # embed_text(text), embed_batch(texts)
│   │   └── search.py             # vector_search(query, top_k, service_filter, min_score)
│   └── routers/
│       └── knowledge.py          # POST /knowledge/search
└── tests/
    ├── unit/test_chunker.py
    └── integration/test_retrieval.py
```

### API Contract: `POST /knowledge/search`
- **Request:** `{ "query": str, "top_k": int = 5, "min_score": float = 0.70, "service_filter": Optional[str] = None }`
- **Response (`200 OK`):** Array of `{ "chunk_id": str, "content": str, "source": str, "chunk_index": int, "relevance_score": float }`
- **Validation:** Reject empty `query` (`422`), clamp `top_k` between `1` and `20`, `min_score` between `0.0` and `1.0`.

### Algorithm Design Steps (Write the Logic Line-by-Line)
1. **Chunking logic:**
   - Estimate tokens (`len(text) // 4` or `tiktoken` if you prefer exact counts).
   - Split document on `\n\n`. Do **not** split inside fenced code blocks (` ``` `).
   - Accumulate paragraphs until adding the next exceeds `CHUNK_SIZE` (500 tokens).
   - Emit chunk with metadata (`source_file`, `service_tags`, `doc_type`, `chunk_index`), then seed the next chunk with the trailing `CHUNK_OVERLAP` (50 tokens) from the previous chunk.
   - Write a helper `_split_large_paragraph()` for any single block exceeding `CHUNK_SIZE` (split by sentences or lines).
2. **Idempotent ingestion:**
   - Look up `documents` by `file_path`. If re-running ingestion after editing a doc, delete old chunks for that `document_id` inside a transaction before inserting updated chunks so duplicates never accumulate.
3. **Vector query:**
   - Remember pgvector's `<=>` returns **cosine distance** (`0` = identical, `2` = opposite), so similarity score is `1 - distance`. Order `ASC` by distance (nearest first), filter `1 - distance >= min_score`.

---

## Manual Verification & Debugging Playbook

1. Run unit tests for chunker first (`pytest tests/unit/test_chunker.py -v`) and manually print chunks of `payment-api-troubleshooting.md` to inspect whether chunks read cleanly.
2. Run `python -m scripts.ingest_documents` → confirm chunk counts per document. Re-run it a second time → confirm row count in `document_chunks` does NOT double!
3. Test via `curl`:
   - Query `"payment API slow database pool"` → top chunks come from `payment-api-troubleshooting.md` and `database-connection-pool-guide.md`.
   - Query `"users cannot log in invalid credentials"` → top chunks come from `auth-service-architecture.md`, **not** payment docs.
   - Query `"best pizza recipe in Dhaka"` with `min_score=0.70` → returns `[]` (empty array, confirming relevance filtering works).

**Common Manual-Coding Pitfalls:**
- Passing Python `list[float]` to raw SQL without casting to `::vector` or using `pgvector`'s SQLAlchemy `cosine_distance()` comparator.
- IVFFlat index returning empty results on very small tables (<100 rows) if `lists=100` and `probes=1`: either test with enough chunks (>100 across 15 docs), set `lists=10` for small datasets, or use `hnsw` index which works accurately at any table size! (Great engineering insight to learn.)
- Running ingestion script without `PYTHONPATH=.` causing `ModuleNotFoundError: No module named 'src'`. Run as `python -m scripts.ingest_documents`.

---

## End-of-Phase Definition of Done & Release

- [ ] All 6 Phase 3 issues closed and merged to `main` via PRs
- [ ] 10–15 detailed seed documents created and ingested idempotently
- [ ] `POST /knowledge/search` returns relevant, threshold-filtered results with source filenames
- [ ] Unit tests for chunking and integration tests for retrieval pass in CI
- [ ] You can explain embeddings, chunk overlap trade-offs, cosine distance vs similarity, and IVFFlat/HNSW trade-offs
- [ ] Update `CHANGELOG.md` under `[0.3.0]` and tag `v0.3.0`
