# RAG System Design

## What RAG Does in OpsPilot

RAG (Retrieval-Augmented Generation) allows the agent to search through internal documentation and surface relevant information when investigating an incident — without hallucinating or making up details.

Instead of relying only on what the LLM was trained on, the agent retrieves real documents from the knowledge base (runbooks, architecture docs, past incidents) and includes them as context when generating its investigation report.

**Without RAG:** "Database connection pool exhaustion is a common issue. You should increase max_connections."

**With RAG:** "According to `payment-api-troubleshooting.md` (section: Connection Pool), the payment API is configured with max_connections=100. This matches the observed 94% pool utilization. The runbook `runbook-db-001.md` documents this exact failure pattern and recommends a staged rollback."

The difference is evidence vs assumption.

---

## Document Types in the Knowledge Base

| Type | Examples | Stored as |
|---|---|---|
| Architecture docs | `payment-api-architecture.md` | Chunked text + embeddings |
| Runbooks | `deployment-rollback-runbook.md` | Chunked text + embeddings |
| Troubleshooting guides | `payment-api-troubleshooting.md` | Chunked text + embeddings |
| Previous incidents | Incident history entries | Chunked text + embeddings |
| Configuration docs | `database-connection-pool-guide.md` | Chunked text + embeddings |

---

## Document Processing Pipeline

```
Raw Document (.md, .txt, .pdf)
         │
         ▼
┌──────────────────────┐
│   Document Loader    │  Read file content
│   (Python)           │  Extract metadata (title, tags, type)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Text Chunker       │  Split into ~500-token chunks
│                      │  with 50-token overlap
│                      │  Preserve section boundaries
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Embedding Model    │  Call embedding API
│   (text-embedding-   │  for each chunk
│    3-small)          │  Returns vector(1536)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   pgvector Storage   │  Store chunk content +
│                      │  embedding + metadata
│                      │  in document_chunks table
└──────────────────────┘
```

---

## Chunking Strategy

**Why chunking matters:** If you give the LLM entire 10-page documents, the relevant information gets drowned in irrelevant text. If chunks are too small, they lose context. Getting chunking right significantly impacts retrieval quality.

### Strategy for OpsPilot

```python
CHUNK_SIZE = 500          # tokens (not characters)
CHUNK_OVERLAP = 50        # tokens of overlap between consecutive chunks
SPLIT_ON = ["\n\n", "\n"] # prefer splitting on paragraph breaks

# Preserve structure:
# - Never split in the middle of a code block
# - Never split in the middle of a table
# - Keep section headers with their first paragraph
```

**Example — before chunking:**

```markdown
# Payment API Architecture

## Overview
The Payment API is a RESTful service built on FastAPI...

## Database Connection Pool
The service uses SQLAlchemy with a connection pool of max_connections=100.
Pool timeout is set to 30 seconds. During peak load periods...

## Deployment
Deployments are managed via GitHub Actions. The standard rollback procedure is...
```

**After chunking:**

```
Chunk 1:
"# Payment API Architecture\n## Overview\nThe Payment API is a RESTful service 
built on FastAPI... [~500 tokens]"

Chunk 2: (50-token overlap)
"...built on FastAPI. ## Database Connection Pool\nThe service uses SQLAlchemy 
with a connection pool of max_connections=100. Pool timeout is set to 30 seconds. 
During peak load periods... [~500 tokens]"

Chunk 3:
"## Deployment\nDeployments are managed via GitHub Actions. The standard rollback 
procedure is... [~500 tokens]"
```

---

## Retrieval Strategy

### Single-Query Retrieval (Naive — do not use)
```python
# BAD: One query misses adjacent relevant content
results = vector_search("payment API latency", top_k=5)
```

### Multi-Query Retrieval (OpsPilot approach)

```python
async def search_knowledge(state: AgentState) -> AgentState:
    # Generate multiple query angles
    queries = [
        # Query 1: Direct service issue
        f"{state.classification.affected_service} {state.classification.category}",
        
        # Query 2: Symptom-based
        extract_symptoms(state.ticket_content),
        
        # Query 3: Likely root cause (from classification)
        f"{state.classification.affected_service} troubleshooting {state.classification.category}",
        
        # Query 4: Historical
        f"previous incident {state.classification.affected_service}",
    ]
    
    all_results = []
    for query in queries:
        results = await vector_search(
            query=query,
            top_k=5,
            service_filter=state.classification.affected_service,  # optional filter
            min_score=0.72  # ignore low-relevance chunks
        )
        all_results.extend(results)
    
    # Remove duplicates, re-rank by relevance, keep top 10
    state.retrieved_documents = deduplicate_and_rank(all_results, top_k=10)
    return state
```

### Vector Search Implementation

```python
async def vector_search(
    query: str,
    top_k: int = 5,
    service_filter: Optional[str] = None,
    min_score: float = 0.70,
) -> List[RetrievedDocument]:
    
    # Embed the query
    query_embedding = await embedding_client.embed(query)
    
    # Build SQL query with pgvector cosine similarity
    sql = """
        SELECT
            id,
            content,
            metadata,
            1 - (embedding <=> $1::vector) AS similarity_score
        FROM document_chunks
        WHERE 1 - (embedding <=> $1::vector) > $2
        {service_filter}
        ORDER BY embedding <=> $1::vector
        LIMIT $3
    """.format(
        service_filter="AND metadata->>'service' = ANY($4)" if service_filter else ""
    )
    
    rows = await db.fetch(sql, query_embedding, min_score, top_k)
    
    return [
        RetrievedDocument(
            chunk_id=row["id"],
            content=row["content"],
            source=row["metadata"]["source_file"],
            relevance_score=row["similarity_score"],
        )
        for row in rows
    ]
```

---

## How Retrieved Documents Appear in the Agent Context

```python
def build_context_from_documents(docs: List[RetrievedDocument]) -> str:
    sections = []
    for doc in docs:
        sections.append(f"""
[RETRIEVED_CONTENT source="{doc.source}" relevance={doc.relevance_score:.2f}]
{doc.content}
[/RETRIEVED_CONTENT]
""")
    return "\n".join(sections)
```

The agent is instructed in its system prompt to:
1. Only make claims that are supported by retrieved content or tool results
2. Always cite the source when referencing a document
3. Distinguish between evidence (from retrieval/tools) and inference (from reasoning)

---

## Retrieval Quality Metrics (Phase 8)

During evaluation, retrieval quality is measured with:

| Metric | What it measures | Target |
|---|---|---|
| Precision@5 | % of top-5 results that are relevant | > 70% |
| Recall@10 | % of truly relevant docs in top-10 | > 80% |
| Mean Relevance Score | Average similarity score of retrieved docs | > 0.78 |
| Citation Rate | % of agent claims that have a cited source | > 90% |

---

## Seed Documents (Initial Knowledge Base)

These 10 documents must be created and ingested in Phase 3:

1. `payment-api-architecture.md` — service overview, tech stack, database schema
2. `payment-api-troubleshooting.md` — common failures, symptoms, solutions
3. `database-connection-pool-guide.md` — pool configuration, tuning, monitoring
4. `deployment-rollback-runbook.md` — step-by-step rollback procedure
5. `incident-response-process.md` — escalation paths, severity definitions, SLAs
6. `auth-service-architecture.md` — auth service overview
7. `notification-service-runbook.md` — notification service operations
8. `order-service-architecture.md` — order service overview and dependencies
9. `on-call-checklist.md` — first-responder checklist for new incidents
10. `post-incident-review-template.md` — PIR structure and guidance

These documents should be realistic and internally consistent. The agent will cite them, so they need to contain real technical details.
