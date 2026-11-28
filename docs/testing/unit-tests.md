# Unit Testing Guide

## Purpose

Unit tests verify individual functions, classes, and pure logic in isolation — **without** touching PostgreSQL, HTTP servers, Docker, or live LLM APIs. They must run in milliseconds.

---

## When to Write Unit Tests

Write unit tests as part of every feature PR (before merging to `main`):
- Whenever you write non-trivial business logic (state transitions, chunking, deduplication, query builders, routing functions)
- Whenever you fix a bug (write a regression test that failed before the fix and passes after)

---

## Python (`ai-service` and `mcp-server`) — `pytest`

### Folder Layout
```
ai-service/tests/
├── unit/
│   ├── test_chunker.py
│   ├── test_routing.py
│   ├── test_pydantic_models.py
│   ├── test_llm_client_retries.py
│   └── test_prompt_builders.py
└── ...
```

### What to Unit Test in Python

| Module | What to verify |
|---|---|
| `knowledge/chunker.py` | Splits on `\n\n`, respects token/char limit, applies overlap, preserves metadata, handles oversized single paragraphs |
| `llm/models.py` | Rejects out-of-range confidence (`<0` or `>1`), rejects invalid `Severity` enum, enforces required fields |
| `llm/client.py` | Mocked `AsyncOpenAI`: retries on `APITimeoutError` and `RateLimitError`, stops at `max_retries`, raises `LLMError` on invalid JSON |
| `llm/prompts.py` | Wraps ticket in `[USER_TICKET]` and docs in `[RETRIEVED_CONTENT source="..."]` delimiters |
| `agent/routing.py` | `should_investigate()` routes `< 0.4` to `insufficient_info`; `should_propose_action()` requires `HIGH`/`CRITICAL` + `confidence >= 0.6` |
| `mcp_server/worker.py` | Rejects unlisted `action_type` with `PermissionError` before calling any endpoint |

### Mocking Rule
Use `unittest.mock.AsyncMock` / `monkeypatch` for LLM SDK calls in unit tests. **Never make real paid LLM API calls in unit tests.**

### Run Command
```bash
cd ai-service
pytest tests/unit -v
```

---

## TypeScript (`backend` NestJS) — `jest`

### Folder Layout
```
backend/src/
├── incidents/
│   ├── incidents.service.ts
│   └── incidents.service.spec.ts
├── approvals/
│   ├── approvals.service.ts
│   └── approvals.service.spec.ts
└── auth/
    ├── roles.guard.ts
    └── roles.guard.spec.ts
```

### What to Unit Test in NestJS

| Module | What to verify |
|---|---|
| `incidents.service.ts` | Status transition validator allows `NEW -> INVESTIGATING`, throws `BadRequestException` on `RESOLVED -> INVESTIGATING` or `CLOSED -> *` |
| `approvals.service.ts` | Rejects deciding an approval whose status is already `APPROVED` or `REJECTED` |
| `roles.guard.ts` | Allows `engineer` and `admin`, denies `viewer` when `@Roles('engineer', 'admin')` is set |
| `dto/*.ts` | `class-validator` `validate()` rejects titles shorter than 10 chars or invalid severity enums |

### Run Command
```bash
cd backend
npm test
```

---

## Rules for Writing Good Unit Tests (Manual Process)

1. **Follow Arrange–Act–Assert (AAA):** Set up inputs, call the function once, assert the expected outcome.
2. **Test edge cases explicitly:** empty strings, `None`/`null`, boundary numbers (`0.39` vs `0.40`), missing keys.
3. **One logical assertion per test function** with a descriptive name (`test_should_investigate_returns_insufficient_info_below_threshold`).
4. **Never mock the function you are testing.** Only mock its external dependencies (DB, HTTP, LLM).
