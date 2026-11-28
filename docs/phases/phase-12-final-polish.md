# Phase 12: Local Inference, Frontend UI & Final Polish

**Duration:** Week 25+ (10+ working days)  
**GitHub Milestone:** `Phase 12 — Final Polish`  
**Release Tag on Completion:** `v1.0.0`  
**Label:** `phase-12`  
**Goal:** Add local LLM inference via Ollama and publish a real hosted-vs-local benchmark comparison, build out the functional Next.js dashboard UI, polish documentation and demo walkthrough, and ship `v1.0.0`.

---

## Scope & Boundaries

**In this phase:**
- Ollama integration in `ai-service` (`LLM_PROVIDER=ollama` / `LLM_MODEL=llama3.1:8b`)
- Head-to-head evaluation run comparing hosted model vs local model across the Phase 8 test suite
- Functional Next.js frontend (`frontend/`): login, incident list, ticket submission form, incident detail with structured report + evidence citations, approval card (`[Approve]` / `[Reject]`), and audit timeline
- Complete root `README.md` with architecture diagram, setup guide (<=10 min cold start), API overview, real evaluation metrics, security results, and known limitations
- End-to-end demo walkthrough + `CHANGELOG.md` + `v1.0.0` release tag

**Explicitly NOT in this phase:**
- Do NOT turn the frontend into a massive React design project — keep it clean, crisp, and strictly functional (per `docs/architecture/frontend.md`).

---

## Read Before Writing Code

1. Ollama Docs & OpenAI Compatibility Guide (`ollama.com`)
2. Next.js App Router Docs & Tailwind CSS Docs (`nextjs.org/docs`)
3. `docs/architecture/frontend.md`
4. `docs/features/local-model-inference.md` & `docs/features/incident-management.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 25 (Sprint 24): Local Inference & Frontend Dashboard
1. **Issue #1 — Ollama Provider Support & Comparison Eval** (`feature/phase-12-ollama-inference`)
   - Extend `src/llm/client.py` to route `LLM_PROVIDER=ollama` to `http://localhost:11434/v1` (or Docker `host.docker.internal:11434/v1`). Run `evaluate.py` against `llama3.1:8b` and save comparison table.
2. **Issue #2 — Next.js Login, Layout & Typed NestJS API Client** (`feature/phase-12-frontend-auth`)
   - Scaffold `frontend/` with TypeScript + Tailwind, build `lib/api.ts` talking exclusively to NestJS `:4000`, and `/login` page.
3. **Issue #3 — Incident List, Ticket Submission & Detail Views** (`feature/phase-12-frontend-incidents`)
   - Implement `/incidents`, `/incidents/new`, and `/incidents/[id]` (with 3s polling while investigating, `InvestigationReport`, `ApprovalCard`, and `AuditTimeline`).

### Week 26 (Sprint 25): Cold-Start Verification, Docs & `v1.0.0` Release
4. **Issue #4 — End-to-End Clean-Clone Smoke Test** (`test/phase-12-e2e-walkthrough`)
   - Clone into a fresh folder (or wipe volumes), follow your own README from scratch, time it (<10 min), and fix any broken setup script, missing env var, or unclear step.
5. **Issue #5 — Final Technical README & Demo Walkthrough** (`docs/phase-12-final-readme`)
   - Write the portfolio-grade `README.md` containing: architecture diagram, quick start, NestJS/FastAPI/MCP overview, **measured** evaluation & security results, hosted-vs-local comparison, and resume-aligned summary.
6. **Issue #6 — Cleanup, `CHANGELOG.md` & Tag `v1.0.0`** (`chore/phase-12-release-1.0.0`)
   - Remove dead code, unused TODOs, and debug statements; finalize `CHANGELOG.md`; merge to `main`; create GitHub Release `v1.0.0`.

---

## Manual Verification & Final Acceptance Test

Walk through the complete product as a stranger seeing it for the first time:
1. `git clone ... && cp .env.example .env` (fill API key) `&& docker compose up -d`
2. Run migration & seed commands documented in README.
3. Open `http://localhost:3000` in browser → log in as `engineer`.
4. Submit ticket: *"Our payment API has been responding very slowly for the last 15 minutes. Customers cannot complete payments."*
5. Watch status transition `NEW` → `INVESTIGATING` → `AWAITING_APPROVAL`.
6. Read the investigation report: verify findings clearly separate `DOCUMENT` / `TOOL_DATA` evidence (with source names) from the hypothesis.
7. Click **Approve** on the proposed `rollback_deployment` card.
8. Watch status move `ACTION_IN_PROGRESS` → `RESOLVED` and verify the `AuditTimeline` shows the complete chain of user, system, and agent events.
9. Open Langfuse (`http://localhost:3001`) and inspect the complete trace.
10. Verify GitHub Actions CI is green on `main` and all milestones are 100% closed.

---

## End-of-Phase Definition of Done & Release

- [ ] All Phase 12 issues closed and merged via PRs
- [ ] Hosted vs local (Ollama) evaluation comparison published with real measured numbers
- [ ] Next.js UI supports full login → submit → report → approve/reject → audit timeline flow
- [ ] Fresh-clone setup works cleanly following README instructions
- [ ] `v1.0.0` release published on GitHub with complete `CHANGELOG.md`
- [ ] You can walk an interviewer through every layer of OpsPilot's architecture, failures, security boundaries, and evaluation numbers
