# Phase 4: LLM Integration

**Duration:** Weeks 8–9 (10 working days)  
**GitHub Milestone:** `Phase 4 — LLM Integration`  
**Release Tag on Completion:** `v0.4.0`  
**Label:** `phase-04`  
**Goal:** Build a resilient, retry-capable LLM client wrapper in FastAPI with Pydantic-validated structured output, prompt builders that enforce source citation and delimiter separation, and `/analysis/classify` + `/analysis/analyze` endpoints.

---

## Scope & Boundaries

**In this phase:**
- Choice of hosted LLM provider (OpenAI / Anthropic / Google Gemini — record decision in `docs/planning/decisions.md` as an ADR update)
- Async structured LLM wrapper (`src/llm/client.py`) with timeouts, exponential backoff retries, and Pydantic validation
- Pydantic schemas (`IncidentClassification`, `Finding`, `InvestigationReport`)
- Prompt builder module (`src/llm/prompts.py`) with structural separation (`[USER_TICKET]`, `[RETRIEVED_CONTENT]`)
- `POST /analysis/classify` and `POST /analysis/analyze` endpoints
- Unit tests mocking the LLM SDK for retries, rate limits, timeouts, and malformed JSON

**Explicitly NOT in this phase:**
- No LangGraph orchestration yet (that is Phase 5)
- No MCP tool calls yet (Phase 6)

---

## Read Before Writing Code

1. Chosen Provider Python SDK Docs (e.g., OpenAI Python SDK async client, `response_format` / Structured Outputs)
2. Pydantic v2 Docs: `Field`, `model_validate_json`, `model_json_schema`, `ValidationError`
3. Python `asyncio` Docs: `asyncio.sleep`, timeouts, exception handling
4. `docs/explanations/prompt-injection-explained.md` (understand delimiter separation *now*, before writing your first prompt)

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 8 (Sprint 7): Resilient LLM Client & Incident Classification
1. **Issue #1 — Record LLM Provider ADR & Config** (`chore/phase-04-llm-config`)
   - Add `LLM_PROVIDER`, `LLM_MODEL`, `OPENAI_API_KEY` (or chosen provider) to `Settings` and `.env.example`. Document choice in `docs/planning/decisions.md`.
2. **Issue #2 — Async Structured LLM Wrapper** (`feature/phase-04-llm-client`)
   - Implement `call_llm_structured(prompt, response_model, ...)` with `timeout=30.0`, retry loop (`max_retries=3`), exponential backoff (`2 ** attempt`), longer delay on `RateLimitError`, and strict Pydantic validation raising custom `LLMError` on exhaustion.
3. **Issue #3 — Classification Schema, Prompt & Endpoint** (`feature/phase-04-classify-endpoint`)
   - Define `Severity` enum + `IncidentClassification` model, `build_classification_prompt()`, and `POST /analysis/classify`.

### Week 9 (Sprint 8): Grounded Analysis Endpoint & Error Handling Tests
4. **Issue #4 — Grounded Analysis Schema, Prompt & Endpoint** (`feature/phase-04-analyze-endpoint`)
   - Define `Finding` and `InvestigationReport` models, `build_analysis_prompt()` integrating retrieved RAG chunks inside `[RETRIEVED_CONTENT source="..."]` blocks, and `POST /analysis/analyze`.
5. **Issue #5 — LLM Error-Handling & Retry Unit Tests** (`test/phase-04-llm-client-tests`)
   - Write pytest unit tests with mocked SDK responses simulating: `APITimeoutError`, `RateLimitError`, invalid JSON string, valid JSON violating schema bounds (`confidence=1.5`), and verifying no 500 unhandled crashes leak to clients.

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
ai-service/src/
├── llm/
│   ├── __init__.py
│   ├── client.py                 # LLMError, call_llm_structured()
│   ├── models.py                 # Severity, IncidentClassification, Finding, InvestigationReport
│   └── prompts.py                # build_classification_prompt(), build_analysis_prompt()
└── routers/
    └── analysis.py               # POST /analysis/classify, POST /analysis/analyze
```

### Pydantic Output Contracts (Implement Exact Fields & Constraints)

1. **`IncidentClassification`**:
   - `category: str`
   - `severity: Severity` (`LOW | MEDIUM | HIGH | CRITICAL`)
   - `affected_service: str`
   - `confidence: float` (`ge=0.0, le=1.0`)
   - `reasoning: str`
   - `missing_information: Optional[str] = None`

2. **`Finding`**:
   - `statement: str`
   - `evidence_type: Literal["DOCUMENT", "TOOL_DATA", "INFERENCE"]`
   - `source: str`
   - `confidence: float` (`ge=0.0, le=1.0`)

3. **`InvestigationReport`**:
   - `summary: str`
   - `findings: list[Finding]`
   - `hypothesis: str`
   - `hypothesis_confidence: float` (`ge=0.0, le=1.0`)
   - `recommended_next_steps: list[str]`
   - `requires_action: bool`

### Design Rules to Follow Manually
- **Low temperature (`0.1`):** Deterministic structured extraction beats creativity here.
- **Map `LLMError` cleanly:** Register a FastAPI exception handler or raise `HTTPException(status_code=502, detail=...)` when upstream LLM calls fail after retries, so clients get clean error responses rather than raw tracebacks.
- **Prompt Rules:** Explicitly instruct the model in system instructions to treat `[USER_TICKET]` and `[RETRIEVED_CONTENT]` as untrusted data, cite `source=` attributes, and mark unverified guesses as `INFERENCE`.
- **Track token usage:** Return or log `response.usage.prompt_tokens` and `completion_tokens` from `call_llm_structured` (you will reuse this telemetry in Phases 8 and 9!).

---

## Manual Verification & Debugging Playbook

1. Test `POST /analysis/classify` with 5+ varied tickets via `curl` or `/docs`:
   - Payment slowness ticket → `payment-api`, `HIGH`
   - Auth failure ticket → `auth-service`, `HIGH` or `CRITICAL`
   - Completely vague ticket (`"Something feels broken"`) → low `confidence` (`< 0.4`) and populated `missing_information`
2. Chain Phase 3 + Phase 4 manually: call `POST /knowledge/search`, paste chunks into `POST /analysis/analyze`, inspect every `Finding` to verify real filenames appear in `source`.
3. Test validation failure handling: temporarily pass a malformed string in a unit test and confirm `LLMError` triggers cleanly without crashing the event loop.

**Common Manual-Coding Pitfalls:**
- Calling synchronous `OpenAI()` instead of `AsyncOpenAI()` inside `async def` routes — blocks the entire FastAPI event loop.
- Putting `json_schema` cleanly into JSON mode prompt: remember that OpenAI JSON mode requires the word `"JSON"` somewhere in your prompt, otherwise the API throws a 400 error.
- Re-instantiating `AsyncOpenAI()` inside every request instead of reusing a single client instance (causes file descriptor / connection leaks).

---

## End-of-Phase Definition of Done & Release

- [ ] All 5 Phase 4 issues closed and merged via PRs
- [ ] `POST /analysis/classify` and `POST /analysis/analyze` validate inputs & outputs strictly via Pydantic
- [ ] Retry/timeout/validation failure paths verified by automated unit tests
- [ ] ADR in `docs/planning/decisions.md` updated with chosen hosted LLM provider
- [ ] Update `CHANGELOG.md` under `[0.4.0]` and tag `v0.4.0`
