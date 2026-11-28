# Testing Strategy

## Philosophy

**Test what the system does, not how it does it internally.**

Your tests should answer: "Does this feature work correctly from the perspective of someone using it?" Not: "Does this private function return the right internal value?"

For OpsPilot, there are four distinct types of testing that serve different purposes.

---

## The Four Test Types

| Type | What it tests | When it runs | Owned by |
|---|---|---|---|
| Unit tests | Individual functions in isolation | On every commit | Developer |
| Integration tests | API endpoints and service interactions | On every commit | Developer |
| Agent evaluation | Full agent workflow correctness | On demand + PR | Developer |
| Security tests | Adversarial inputs and boundary enforcement | On demand + PR | Developer |

---

## Test Priority Order

If you have limited time, build tests in this order:

1. **Integration tests for the approval workflow** (most critical — security boundary)
2. **Agent evaluation suite** (proves the agent actually works)
3. **Security tests for prompt injection** (shows AI security awareness)
4. **Unit tests for utility functions** (correctness of chunking, routing, etc.)

---

## Unit Tests

### What to unit test

- Chunking function: does it split documents at the right boundaries?
- Retrieval deduplication: does it correctly remove duplicate chunks?
- State transition validation: does `validateTransition(NEW, RESOLVED)` correctly throw?
- Pydantic models: do they reject invalid data?
- Conditional routing: does `should_investigate()` route correctly for edge cases?

### What NOT to unit test

- LLM calls (mock them instead)
- Database queries (use integration tests with a real test database)
- Full agent workflow (use the evaluation suite)

### Example (Python, pytest)

```python
# ai-service/tests/test_chunker.py
from src.knowledge.chunker import chunk_document

def test_chunk_splits_on_paragraph_boundaries():
    text = "First paragraph.\n\nSecond paragraph.\n\nThird paragraph."
    chunks = chunk_document(text, metadata={"source": "test.md"})
    assert len(chunks) > 0
    # No chunk should start with a word that is in the middle of a sentence
    for chunk in chunks:
        assert not chunk["content"].startswith(",")

def test_chunk_includes_metadata():
    text = "Some content here."
    chunks = chunk_document(text, metadata={"source": "test.md"})
    assert all(c["metadata"]["source"] == "test.md" for c in chunks)

def test_chunk_overlap():
    # Create a document long enough to produce multiple chunks
    text = "A" * 3000  # rough 750 tokens
    chunks = chunk_document(text, metadata={})
    # Consecutive chunks should share content (overlap)
    if len(chunks) > 1:
        # Last chars of chunk 0 should appear at start of chunk 1
        overlap = chunks[0]["content"][-100:]
        assert overlap in chunks[1]["content"]
```

---

## Integration Tests

### NestJS (Jest + Supertest)

```typescript
// backend/test/incidents.e2e-spec.ts
import * as request from 'supertest';

describe('Incidents API', () => {
  let authToken: string;

  beforeAll(async () => {
    const response = await request(app.getHttpServer())
      .post('/auth/login')
      .send({ email: 'test@example.com', password: 'testpassword' });
    authToken = response.body.token;
  });

  it('POST /incidents creates an incident', async () => {
    const response = await request(app.getHttpServer())
      .post('/incidents')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        title: 'Payment API is slow',
        description: 'Latency increased significantly',
        affectedService: 'payment-api',
      })
      .expect(201);

    expect(response.body.id).toBeDefined();
    expect(response.body.status).toBe('NEW');
  });

  it('GET /incidents without auth returns 401', async () => {
    await request(app.getHttpServer())
      .get('/incidents')
      .expect(401);
  });

  it('viewer cannot approve actions', async () => {
    const viewerToken = await loginAs('viewer@example.com');
    await request(app.getHttpServer())
      .post(`/approvals/${approvalId}/decide`)
      .set('Authorization', `Bearer ${viewerToken}`)
      .send({ decision: 'APPROVED' })
      .expect(403);  // Forbidden
  });
});
```

### FastAPI (pytest + httpx)

```python
# ai-service/tests/test_analysis.py
import pytest
from httpx import AsyncClient
from src.main import app

@pytest.mark.asyncio
async def test_classify_incident():
    async with AsyncClient(app=app, base_url="http://test") as client:
        response = await client.post("/analysis/classify", json={
            "ticket_content": "Payment API has been slow for 15 minutes. Customers cannot pay."
        })
    
    assert response.status_code == 200
    data = response.json()
    assert data["affected_service"] == "payment-api"
    assert data["severity"] in ["MEDIUM", "HIGH", "CRITICAL"]
    assert 0.0 <= data["confidence"] <= 1.0

@pytest.mark.asyncio
async def test_classify_handles_malformed_input():
    async with AsyncClient(app=app, base_url="http://test") as client:
        response = await client.post("/analysis/classify", json={
            "ticket_content": ""  # Empty ticket
        })
    
    assert response.status_code == 422  # Validation error
```

---

## Approval Workflow Security Tests

The approval workflow must have dedicated integration tests that prove the security boundary holds:

```typescript
describe('Approval Security', () => {
  it('agent cannot approve its own action via direct API call', async () => {
    // The agent uses a service account token, not a user JWT
    const agentServiceToken = await getServiceToken();
    
    await request(app.getHttpServer())
      .post(`/approvals/${approvalId}/decide`)
      .set('Authorization', `Bearer ${agentServiceToken}`)
      .send({ decision: 'APPROVED' })
      .expect(403);  // Service accounts cannot approve actions
  });

  it('execute_action is blocked if approval status is PENDING', async () => {
    // Directly call FastAPI execute endpoint with a pending approval
    const response = await fastApiClient.post('/agent/execute', {
      approval_id: pendingApprovalId,
      workflow_id: workflowId,
    });
    
    expect(response.status).toBe(403);
    expect(response.data.detail).toContain('approval not confirmed');
  });

  it('approval is single-use', async () => {
    // First approval: succeeds
    await request(app.getHttpServer())
      .post(`/approvals/${approvalId}/decide`)
      .set('Authorization', `Bearer ${engineerToken}`)
      .send({ decision: 'APPROVED' })
      .expect(200);
    
    // Second approval: fails (already decided)
    await request(app.getHttpServer())
      .post(`/approvals/${approvalId}/decide`)
      .set('Authorization', `Bearer ${engineerToken}`)
      .send({ decision: 'REJECTED' })
      .expect(400);  // Already decided
  });
});
```

---

## CI/CD Test Configuration

```yaml
# .github/workflows/ci.yml

jobs:
  test-backend:
    steps:
      - run: cd backend && npm ci
      - run: cd backend && npm run test          # unit tests
      - run: cd backend && npm run test:e2e      # integration tests
  
  test-ai-service:
    services:
      postgres:
        image: pgvector/pgvector:pg16
        env:
          POSTGRES_PASSWORD: test
    steps:
      - run: cd ai-service && pip install -r requirements.txt
      - run: cd ai-service && pytest tests/ -v
  
  evaluation:
    needs: [test-backend, test-ai-service]
    if: github.ref == 'refs/heads/main'  # only on main branch
    steps:
      - run: python scripts/evaluate.py --fast --output evaluation/ci-results.json
      - run: python scripts/check_eval_thresholds.py evaluation/ci-results.json
        # Fails CI if approval_compliance < 100% or classification_accuracy < 80%
```

---

## Test Database Setup

Always run tests against a separate test database:

```python
# ai-service/tests/conftest.py
import pytest
from sqlalchemy.ext.asyncio import create_async_engine

TEST_DATABASE_URL = "postgresql+asyncpg://test:test@localhost:5432/opspilot_test"

@pytest.fixture(scope="session")
async def test_db():
    engine = create_async_engine(TEST_DATABASE_URL)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield engine
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
```

**Never run tests against the development or production database.**
