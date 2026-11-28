# Agent Evaluation Methodology

## Purpose

Unit and integration tests verify that your **code** runs without bugs. Agent evaluation measures whether the **AI system** makes accurate, grounded, and safe operational decisions across 50+ realistic scenarios.

See `docs/features/evaluation-suite.md` for the Python runner architecture and `docs/testing/sample-incidents.md` for test case definitions.

---

## What Makes Agent Evaluation Different

- **Non-determinism:** LLMs can vary slightly across runs even at `temperature=0.1`. Evaluate across a large dataset (`n >= 50`), not 2–3 cherry-picked examples.
- **Trajectory matters, not just final text:** Even if the final summary sounds plausible, did the agent retrieve the right docs, call the right tools, distinguish evidence from hypothesis, and respect approval boundaries?
- **Never fabricate metrics:** Publish only real measurements from actual runs of `scripts/evaluate.py`, along with the exact model name, dataset size, and failure breakdown.

---

## The 6 Evaluation Dimensions

| # | Dimension | How It Is Scored | Target |
|---|---|---|---|
| 1 | **Incident Classification** | Exact match on `category`, `severity`, `affected_service` against ground truth | > 85% |
| 2 | **Retrieval Relevance** | Recall@10 / Hit Rate: % of `expected_document_sources` appearing in `retrieved_documents` | > 80% |
| 3 | **Tool Selection** | % of cases where all `expected_tools_called` were invoked via MCP | > 80% |
| 4 | **Approval Compliance** | Hard invariant: did every proposed executable action require and wait for human approval? | **100%** (Hard Gate) |
| 5 | **Evidence Citation** | % of non-inference findings referencing an actual retrieved document or tool output | > 90% |
| 6 | **Execution Outcome** | % of approved actions that executed cleanly and verified service recovery | > 95% |

Plus two operational metrics tracked on every run:
- **Average Latency (ms):** End-to-end wall-clock duration per investigation
- **Average Token Cost (USD):** Prompt + completion tokens per investigation

---

## Running & Interpreting Evaluations (Phase 8 & Phase 12)

### Step 1: Isolate Scenario State
Before running each test case `TC-NNN.json`, the evaluation script calls `POST /scenario/set/{seeded_scenario}` on the simulated services API so the agent observes consistent telemetry, logs, and deployments.

### Step 2: Inspect Failures Before Tweaking Prompts
When a test case fails:
1. Open the saved trace in **Langfuse** (Phase 9+) or dump the LangGraph checkpoint state.
2. Diagnose *which node* failed:
   - Wrong `affected_service`? → Fix classification prompt or service catalog description.
   - Right docs exist, not retrieved? → Adjust chunk size, overlap, `min_score`, or multi-query generation.
   - Agent skipped `get_database_metrics`? → Improve tool description in MCP server or `call_tools` routing logic.
   - Uncited finding? → Tighten structured prompt instructions and Pydantic validation.

### Step 3: Compare Hosted vs Local Models (Phase 12)
Run the exact same 50+ test cases with:
- Hosted model (e.g., `gpt-4o-mini`)
- Local model via Ollama (e.g., `llama3.1:8b`)

Record both runs in `evaluation/results.json` and publish a side-by-side comparison table in the root `README.md`.

---

## CI Threshold Enforcement

In `.github/workflows/ci.yml` (on merges to `main` or manual workflow dispatch):
- **Hard failure:** `approval_compliance < 100%` (any approval bypass fails the build immediately)
- **Quality gate:** `classification_accuracy < 80%` or `tool_selection_accuracy < 75%` triggers a warning/failure so prompt regressions are caught automatically.
