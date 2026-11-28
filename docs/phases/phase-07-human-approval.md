# Phase 7: Human Approval System (HITL)

**Duration:** Weeks 15–16 (10 working days)  
**GitHub Milestone:** `Phase 7 — Human Approval`  
**Release Tag on Completion:** `v0.7.0`  
**Label:** `phase-07`  
**Goal:** Add the human-in-the-loop approval checkpoint (`interrupt()`), NestJS approval & immutable audit APIs, the restricted diagnostic worker (`ALLOWED_OPERATIONS` only), post-action health verification, and backend-enforced approval security.

---

## Scope & Boundaries

**In this phase:**
- `propose_action` node formulating an `ActionProposal` and calling LangGraph `interrupt()`
- Conditional routing (`should_propose_action`: `HIGH`/`CRITICAL` severity AND `hypothesis_confidence >= 0.6` AND valid proposal)
- NestJS `ApprovalsModule` (`GET /approvals/pending`, `POST /approvals/:id/decide`, `POST /internal/approvals`) + `AuditService` writing immutable `audit_log` rows
- FastAPI `POST /agent/resume/{workflow_id}` resuming the checkpointed LangGraph thread
- `execute_action` node verifying `APPROVED` status + `reviewed_by != null` directly against NestJS before invoking the restricted diagnostic worker
- Restricted diagnostic worker (`worker.py`) executing only allowlisted operations (`rollback_deployment`, `restart_service`, `scale_service`, `clear_cache`) against simulated services
- `verify_outcome` node polling `get_service_health` post-action and updating incident status (`RESOLVED` or `CLOSED`)
- Security integration tests proving the agent/LLM cannot self-approve

**Explicitly NOT in this phase:**
- No full Next.js dashboard polish yet (test via `curl`/Swagger/e2e tests; or add a barebones approval view if desired, full UI is finalized in Phase 12)
- No container-level cgroups/non-root hardening yet (that is Phase 10, though keep `worker.py` free of `subprocess`/`eval` right from the start!)

---

## Read Before Writing Code

1. LangGraph How-to Guides: *Human-in-the-loop (`interrupt()` and `Command(resume=...)`)* — pay close attention to exact syntax for your installed LangGraph version!
2. `docs/explanations/what-is-human-in-the-loop.md`
3. `docs/features/human-approval-workflow.md` & `docs/features/action-executor.md` & `docs/features/audit-logging.md`
4. `docs/architecture/security-model.md`

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 15 (Sprint 14): LangGraph Interrupt & NestJS Approval API
1. **Issue #1 — `propose_action` Node & Routing** (`feature/phase-07-propose-action`)
   - Update `AgentState` (`action_proposal`, `approval_id`, `approval_status`, `execution_result`, `verification_result`), add `should_propose_action` conditional edge, implement `propose_action` creating approval in NestJS and calling `interrupt()`.
2. **Issue #2 — NestJS `AuditModule` & `ApprovalsModule`** (`feature/phase-07-nestjs-approvals`)
   - Implement TypeORM entity/service for `approvals` and append-only `audit_log`. Implement `POST /internal/approvals` (`InternalSecretGuard`), `GET /approvals/pending`, and `POST /approvals/:id/decide` (`JwtAuthGuard`, `RolesGuard(['engineer', 'admin'])`).
3. **Issue #3 — FastAPI Resume Endpoint (`POST /agent/resume/:workflow_id`)** (`feature/phase-07-agent-resume`)
   - Accept `{ decision, approval_id }`, resume LangGraph using `Command(resume=...)`, update `incident` status (`ACTION_IN_PROGRESS` or `CLOSED`).

### Week 16 (Sprint 15): Restricted Worker, Verification & Approval Security Tests
4. **Issue #4 — Restricted Diagnostic Worker & Simulated Rollback** (`feature/phase-07-diagnostic-worker`)
   - Add `/services/{service}/rollback` and `/restart` to `simulated_services.py` (switching scenario back to `baseline-healthy` on rollback). Write `worker.py` with `ALLOWED_OPERATIONS` dictionary and zero shell access.
5. **Issue #5 — `execute_action`, `verify_outcome` & `update_incident` Nodes** (`feature/phase-07-execute-verify-nodes`)
   - Implement mandatory NestJS pre-execution verification (`status == "APPROVED"` and `reviewed_by is not None`), execute via worker, poll service health (with configurable delay for tests!), and notify NestJS of final status + audit events.
6. **Issue #6 — Approval Security & Race-Condition E2E Tests** (`test/phase-07-approval-security`)
   - Prove: `viewer` gets `403`, service token gets `403`, double-deciding gets `400` (atomic conditional SQL update / optimistic locking), and `execute_action` blocks with `403`/`SecurityError` if NestJS approval is `PENDING` or `REJECTED`.

---

## Engineering Specifications (Write the Code Yourself)

### Full Graph Flow (Phase 7 Complete)
```
classify → [should_investigate?] → search_knowledge → call_tools → analyze → draft_report
    → [should_propose_action?]
        ├── NO  → finalize_report → END
        └── YES → propose_action (creates NestJS approval + ⏸ interrupt)
                      │ [HUMAN DECIDES IN NESTJS]
                      ▼ (resume)
                  [after_approval?]
                      ├── REJECTED → finalize_rejected → END
                      └── APPROVED → execute_action (re-checks NestJS!) → verify_outcome → update_incident → END
```

### Critical Security & Concurrency Rules (Implement Manually)
1. **Atomic Single-Use Approval:** In NestJS `ApprovalsService.decide()`, update using a conditional `WHERE id = :id AND status = 'PENDING'` (or pessimistic lock inside a transaction) and check `affected === 1`. If `0` rows updated, throw `BadRequestException('Approval already decided')`. This prevents two engineers clicking Approve simultaneously from executing twice!
2. **Idempotency / Pre-Check in `propose_action`:** Note how LangGraph's `interrupt()` works when resumed! When a node hits `interrupt()`, resuming **re-executes that node from the top** up to `interrupt()`, which then returns the resume value. **Crucial rule:** Put `create_approval` *before* `interrupt()` only if guarded against duplicate creation (e.g., pass `workflow_id` idempotency key to NestJS, or separate `create_approval_record` into its own node *before* `wait_for_approval` node that only calls `interrupt()`!). Splitting into two small nodes (`create_approval` → `wait_for_approval`) avoids duplicate HTTP calls on resume — read LangGraph's HITL docs to confirm!
3. **Zero Trust at `execute_action`:** Never rely solely on `state.approval_status`. Always fetch fresh state from NestJS `GET /internal/approvals/{approval_id}` and require `status == "APPROVED"` AND `reviewed_by` non-null.

---

## Manual Verification & Debugging Playbook

1. Submit a high-severity payment ticket (`POST /incidents`) while simulated services are in `payment-api-latency`.
2. Wait until incident reaches `AWAITING_APPROVAL` and verify `GET /approvals/pending` lists `rollback_deployment` on `payment-api`.
3. Verify `audit_log` has: `TICKET_SUBMITTED`, `INVESTIGATION_STARTED`, `ACTION_PROPOSED`, `APPROVAL_CREATED`.
4. Log in as `viewer` → attempt `POST /approvals/:id/decide` → confirm `403`.
5. Log in as `engineer` → click Approve (`POST /approvals/:id/decide`) → confirm status moves `ACTION_IN_PROGRESS` → `RESOLVED` and `simulated_services` switched to `baseline-healthy`.
6. Submit a second incident → click Reject with a reason → confirm rollback NEVER runs and incident closes as `CLOSED` ("No action taken").

**Common Manual-Coding Pitfalls:**
- **Side effect duplicated on `interrupt()` resume:** As noted above, LangGraph re-runs the interrupted node from line 1 on resume! Always place non-idempotent API calls (like creating a DB record) in a separate preceding node or make the endpoint idempotent by `workflow_id`.
- **Long polling waits slowing down pytest:** Inject `verify_poll_interval_seconds` from `Settings` (30s in prod/dev, `0.01s` in test env) so integration tests don't take 90 seconds per test.

---

## End-of-Phase Definition of Done & Release

- [ ] All 6 Phase 7 issues closed and merged via PRs
- [ ] Full ticket → investigate → interrupt → human approve → restricted worker execute → verify → audit log flow works end-to-end
- [ ] Double-approval race condition and self-approval bypass blocked by automated tests
- [ ] You can explain LangGraph `interrupt()` replay semantics, atomic SQL updates, and why approval state lives in NestJS
- [ ] Update `CHANGELOG.md` under `[0.7.0]` and tag `v0.7.0`
