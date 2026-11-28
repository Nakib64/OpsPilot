# What is RAG?

## Simple Explanation

RAG stands for **Retrieval-Augmented Generation**. It is a technique for giving an AI model access to specific information it was not trained on.

**The problem RAG solves:** LLMs are trained on general internet data. They don't know your company's runbooks, your specific system configurations, or your incident history. If you ask "What is the max_connections setting for our payment API?", the model will make something up (hallucinate), because it doesn't know.

**RAG solution:** Before asking the model a question, search your own documents for relevant information and include that information in the prompt. Now the model reasons over real, specific data — not its training data.

---

## How It Works (Step by Step)

```
1. INDEXING (done once, at setup)
   Your documents → split into chunks → embed each chunk → store in vector database

2. RETRIEVAL (done at query time)
   User question → embed the question → find most similar chunks in DB → retrieve top-k

3. GENERATION (done after retrieval)
   Retrieved chunks + user question → LLM → answer with context
```

---

## A Concrete Example

**Documents in the knowledge base:**
```
payment-api-troubleshooting.md:
"The payment API uses a connection pool with max_connections=100.
Pool exhaustion is indicated by ConnectionPoolExhausted errors in logs."
```

**User query:** "Payment API is slow for 15 minutes"

**Without RAG:**
> The model might say: "API slowness can be caused by high traffic, slow database queries, or server resource constraints. Check your server metrics."
> (Generic and not useful)

**With RAG:**
1. Search: embed "Payment API is slow for 15 minutes" → find similar chunks
2. Top result: the connection pool passage above (relevance: 0.89)
3. Send to LLM: "Given that the Payment API uses max_connections=100 and shows ConnectionPoolExhausted errors, analyze this incident..."
4. LLM: "Based on the documentation, this matches the pattern of connection pool exhaustion. The documentation states max_connections=100. The ConnectionPoolExhausted error type confirms this. I recommend checking current pool utilization and reviewing recent deployments that might have increased per-request connection usage."

The difference is evidence vs. guessing.

---

## Why RAG Instead of Fine-tuning?

A common question: why not just train the model on your documents?

| | RAG | Fine-tuning |
|---|---|---|
| Cost | Low (embedding API) | High (GPU compute) |
| Update documents | Easy (re-embed) | Hard (retrain) |
| Source citation | Easy (you have the chunks) | Hard (model doesn't track sources) |
| Knowledge cutoff | No cutoff | Frozen at training time |
| Hallucination risk | Lower (grounded in retrieved text) | Still present |
| When to use | Specific knowledge access | Style/format/behavior changes |

For OpsPilot, RAG is the right choice. You need to access specific documents, cite them, and update them without retraining.

---

## Key Terms

**Embedding:** A numerical representation of text. Similar texts have similar vectors. Enables semantic search (finds meaning, not just keywords).

**Vector database:** A database optimized for storing and searching vectors (pgvector in OpsPilot).

**Chunk:** A section of a document. Documents are split into chunks so individual sections can be retrieved independently.

**Similarity search:** Finding the stored vectors closest (most similar) to a query vector. Uses cosine similarity or dot product.

**Top-k retrieval:** Returning the k most similar chunks to a query. OpsPilot uses k=5–10.

**Relevance threshold:** A minimum similarity score. Chunks below this score are ignored even if they are the "most similar" in the database. Prevents returning irrelevant results when no good match exists.

---

## What Can Go Wrong

| Problem | Cause | Fix |
|---|---|---|
| Wrong documents retrieved | Chunks are too generic | Better chunking, more specific queries |
| Relevant doc not retrieved | Similarity threshold too high | Lower threshold or add queries |
| Model ignores retrieved docs | Prompt design issue | Put retrieved content prominently in prompt |
| Model hallucinates despite RAG | Retrieved content is irrelevant | Improve retrieval quality |
| Slow retrieval | No vector index | Add IVFFlat index to pgvector |

---

## RAG in OpsPilot Specifically

OpsPilot uses multi-query RAG:
- Generates 3–4 different queries for each investigation
- Retrieves top-5 results per query
- Deduplicates and re-ranks
- Keeps top-10 chunks total

This reduces the risk of missing relevant information because a single query phrased differently might retrieve different (and complementary) documents.

For the full implementation, see `docs/architecture/rag-system.md`.
