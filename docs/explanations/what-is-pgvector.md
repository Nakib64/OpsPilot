# What is pgvector?

## Simple Explanation

pgvector is a PostgreSQL extension that adds a `vector` data type and efficient similarity search to PostgreSQL. It allows you to store numerical vectors (like text embeddings) in a PostgreSQL table and query for the most similar vectors to a given input.

It is what makes the RAG system's retrieval work without needing a separate vector database.

---

## Why pgvector Instead of a Dedicated Vector Database?

Dedicated vector databases (Pinecone, Weaviate, Qdrant, ChromaDB) exist for one reason: fast vector similarity search at massive scale.

For OpsPilot, you don't need massive scale. You have thousands of document chunks, not millions. pgvector is more than sufficient and has significant advantages:

| Factor | pgvector | Dedicated Vector DB |
|---|---|---|
| Infrastructure complexity | One database | Two databases to manage |
| Joins with relational data | Native SQL JOIN | Requires extra code |
| Transactions | Full ACID | Often eventual consistency |
| Operational overhead | Same as your existing DB | Additional service to run |
| Scale limit | Millions of vectors (sufficient) | Billions of vectors |
| Cost | Included with PostgreSQL | Paid hosted service or self-host |

For a portfolio project (or even a production system with moderate document volume), pgvector is the right choice.

---

## How pgvector Works

### The vector data type

```sql
-- A column that stores 1536-dimensional vectors
embedding vector(1536)
```

The number 1536 must match your embedding model's output dimension. OpenAI's `text-embedding-3-small` outputs 1536 dimensions.

### Similarity operations

pgvector adds three distance operators:

| Operator | Distance type | Use case |
|---|---|---|
| `<->` | L2 (Euclidean) | Good for normalized vectors |
| `<=>` | Cosine | Best for semantic similarity |
| `<#>` | Dot product | Good for maximum inner product |

For text embeddings, **cosine distance** (`<=>`) is what you want. It measures the angle between vectors, which captures semantic similarity regardless of vector magnitude.

```sql
-- Find the 5 most similar chunks to a query vector
SELECT content, 1 - (embedding <=> $1) AS similarity
FROM document_chunks
ORDER BY embedding <=> $1
LIMIT 5;
```

The `1 - cosine_distance` converts distance to similarity (higher = more similar).

### The IVFFlat Index

Without an index, similarity search scans every vector in the table (O(n)). For thousands of vectors, this is fast enough. For millions, it becomes slow.

The IVFFlat index (Inverted File with Flat compression) speeds up search by clustering vectors:

```sql
CREATE INDEX ON document_chunks 
USING ivfflat (embedding vector_cosine_ops) 
WITH (lists = 100);
```

- `lists = 100` means 100 clusters
- At query time, only the nearest cluster(s) are searched
- This is approximate search — a tradeoff: faster but may miss some results

For OpsPilot's scale, this index is not strictly necessary but it's good practice to include.

---

## Installing pgvector

Use the official pgvector PostgreSQL Docker image:

```yaml
# docker-compose.yml
postgres:
  image: pgvector/pgvector:pg16
```

Enable the extension in your first migration:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

---

## Troubleshooting pgvector

**Error: "type vector does not exist"**
→ The pgvector extension is not enabled. Run `CREATE EXTENSION IF NOT EXISTS vector;`

**Error: "different vector dimensions"**
→ You are trying to compare vectors of different sizes. Check that your embedding model and table column use the same dimension.

**Slow search**
→ You may need the IVFFlat index. Also check that you're using `<=>` (cosine) not `<->` (L2) for text embeddings.

**Index not being used**
→ The query planner may choose a sequential scan for small tables. For small datasets, this is fine.
