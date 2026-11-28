# Feature: RAG Search

See `docs/architecture/rag-system.md` for the full design, chunking strategy, and implementation.
See `docs/explanations/what-is-rag.md` for a conceptual explanation.

## Summary

The RAG search feature enables the agent to find relevant information from the internal knowledge base during an incident investigation.

**How it works:**
1. Documents are chunked and embedded during ingestion (Phase 3 setup step)
2. During investigation, the agent generates 3–4 search queries
3. Each query is embedded and searched against `document_chunks` using pgvector cosine similarity
4. Results are deduplicated, re-ranked, and the top 10 chunks are passed to the analysis node
5. The agent must cite sources for any claim derived from retrieved content

## Documents in the Knowledge Base

- Payment API architecture and troubleshooting
- Database connection pool guide
- Deployment and rollback runbook
- Incident response process
- Per-service runbooks (auth, notification, order)
- Previous incident records

## Key Files

- Chunker: `ai-service/src/knowledge/chunker.py`
- Embedder: `ai-service/src/knowledge/embedder.py`
- Vector search: `ai-service/src/knowledge/search.py`
- Ingestion script: `ai-service/scripts/ingest_documents.py`
- Search endpoint: `ai-service/src/routers/knowledge.py`

## Phase

Built in Phase 3. Used by agent from Phase 5 onwards.
