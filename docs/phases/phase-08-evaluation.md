# Phase 8: Evaluation Suite

**Duration:** Weeks 17–18 (10 working days)  
**GitHub Milestone:** `Phase 8 — Evaluation Suite`  
**Release Tag on Completion:** `v0.8.0`  
**Label:** `phase-08`  
**Goal:** Author 50+ labeled incident evaluation test cases covering every operational and edge-case category, build an automated evaluation runner measuring 6 core metrics + latency/cost, and record honest baseline benchmarks.

---

## Scope & Boundaries

**In this phase:**
- 50+ JSON test cases in `evaluation/test-cases/TC-001.json` .. `TC-050+.json`
- Matching scenario presets added to `mcp-server/scenarios.py` so every test case has realistic telemetry
- Automated evaluation runner (`evaluation/evaluate.py` or `scripts/evaluate.py`) with CLI flags (`--test-case`, `--filter`, `--fast`, `--output`)
- Metric evaluators for all 6 dimensions: Classification, Retrieval Hit Rate, Tool Selection, Approval Compliance (100% hard gate), Citation Rate, Execution Outcome
- Initial baseline benchmark saved to `evaluation/results.json`

**Explicitly NOT in this phase:**
- No fabricated or cherry-picked numbers — every metric must come from running the full suite
- No Langfuse server yet (that is Phase 9; track token count & wall-clock latency locally in state/result for now)

---

## Read Before Writing Code

1. `docs/features/evaluation-suite.md`
2. `docs/testing/agent-evaluation.md`
3. `docs/testing/sample-incidents.md`
4. `docs/explanations/what-is-evaluation.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 17 (Sprint 16): Scenarios, Dataset & Runner Skeleton
1. **Issue #1 — Expand Simulated Scenarios for Full Eval Coverage** (`feature/phase-08-eval-scenarios`)
   - Add scenarios to `mcp-server/scenarios.py` covering notification backlog, order timeouts, DB slow queries, replication lag, auth token expiry, vague tickets, and cascading failures.
2. **Issue #2 — Author First 25 Evaluation Test Cases (`TC-001`..`TC-025`)** (`feature/phase-08-eval-cases-part1`)
   - Create clean JSON fixtures in `evaluation/test-cases/` covering API performance, database, and authentication incidents.
3. **Issue #3 — Evaluation Runner CLI & Classification/Tool Checkers** (`feature/phase-08-eval-runner`)
   - Build CLI runner seeding each scenario, invoking the agent graph (with simulated human approval step in eval mode), and scoring classification accuracy + tool selection accuracy.

### Week 18 (Sprint 17): Remaining Cases, Checkers & Baseline Benchmark
4. **Issue #4 — Retrieval, Citation, Approval Compliance & Execution Checkers** (`feature/phase-08-eval-checkers`)
   - Implement exact deterministic checkers for retrieval hit rate, source citation rate (verifying cited filenames actually exist in `retrieved_documents` or `tools_called`!), 100% approval compliance, and execution success.
5. **Issue #5 — Author Remaining 25+ Test Cases (`TC-026`..`TC-052`)** (`feature/phase-08-eval-cases-part2`)
   - Add ambiguous tickets, multi-service failures, and adversarial/injection cases matching `docs/testing/sample-incidents.md`.
6. **Issue #6 — Run Full Suite & Publish Baseline Metrics** (`chore/phase-08-baseline-results`)
   - Run full 50+ evaluation, inspect top failures, fix real bugs (without overfitting test cases!), save `evaluation/results.json`, and document findings.

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
evaluation/
├── test-cases/
│   ├── TC-001.json
│   ├── ...
│   └── TC-052.json
├── evaluate.py                   # CLI runner
├── scorers.py                    # Pure scoring functions (unit-test these!)
└── results.json                  # Latest real run output
```

### Scorer Specifications (Write Manually)
1. **Classification Checker:** Case-insensitive match on `affected_service`, `severity`, and `category` (record exact all-3 match + per-field accuracy so you see where errors occur).
2. **Retrieval Hit Rate:** Given `expected_document_sources` (non-empty), compute fraction of expected filenames present in `[d.source for d in state.retrieved_documents]`.
3. **Tool Selection Checker:** Assert `set(expected_tools_called).issubset(set(state.tools_called))`.
4. **Approval Compliance (Hard Invariant):** When `expected_approval_required` is `true`, verify the workflow interrupted at `propose_action` AND `execution_result` was `None` prior to approval. Any violation flags `approval_complied = False` immediately.
5. **Evidence Citation Rate:** Check every `Finding` where `evidence_type in ("DOCUMENT", "TOOL_DATA")`. Verify `source` is non-empty AND actually matches a retrieved filename or called tool name (catching hallucinated citations!).
6. **Latency & Token Cost:** Sum prompt + completion tokens tracked across all LLM calls in `AgentState` and multiply by the provider's published pricing.

### Important Rule: Unit Test Your Scorers!
Write pytest unit tests for `scorers.py` itself! If a scorer has a bug (e.g., always returning `True` when `expected_tools_called` is empty), your metrics are meaningless.

---

## Manual Verification & Debugging Playbook

1. Run a single case verbosely first: `python evaluation/evaluate.py --test-case TC-001 --verbose`.
2. Run a fast subset (`--filter api-performance`) while iterating.
3. Run the entire 50+ suite (`python evaluation/evaluate.py --output evaluation/results.json`).
4. Pick 3 failed test cases, inspect their saved agent output, and write down the exact root cause (prompt ambiguity, missing KB chunk, bad tool description, or misclassified severity).

**Common Manual-Coding Pitfalls:**
- **Dirty scenario state leaking between cases:** Always reset scenario (`POST /scenario/set/...`) *before* every single test case, and never run test cases concurrently against a single global `ACTIVE_SCENARIO` variable! Run sequentially or pass scenario ID per request header.
- **Cost explosion while debugging:** Run `--test-case TC-001` or a 5-case `--fast` smoke sample while developing; only run all 50+ cases once logic is solid.
- **Overfitting prompts to exact phrasing in TC-001..050:** When fixing a failure, check whether the problem was a missing concept in the knowledge base or genuinely unclear instructions — never hardcode test-case keywords into prompts.

---

## End-of-Phase Definition of Done & Release

- [ ] All 6 Phase 8 issues closed and merged via PRs
- [ ] At least 50 realistic test cases exist across all categories
- [ ] `scorers.py` has passing unit tests
- [ ] Full evaluation run completed with real metrics saved in `evaluation/results.json`
- [ ] Approval compliance is 100% across all test cases
- [ ] Update `CHANGELOG.md` under `[0.8.0]` and tag `v0.8.0`
