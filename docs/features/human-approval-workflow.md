# Feature: Human Approval Workflow

## Overview

The human approval workflow is the safety checkpoint between the agent proposing an action and that action executing against infrastructure.

**Core rule:** The agent proposes. A human decides. The backend executes only after the backend confirms a human approved.

---

## Why Human Approval Exists

An AI agent that can directly execute infrastructure changes without oversight is a liability:

1. The agent might have a wrong hypothesis and execute a harmful action
2. A prompt injection attack could cause the agent to propose and execute a destructive action
3. There is no accountability without a human decision on record

The approval workflow solves all three: even if the agent is wrong or manipulated, a human reviews the proposal before anything executes.

---

## Full Approval Sequence

```
1. Agent node: propose_action()
   - Formulates ActionProposal (action type, target, params, reason)
   - Calls interrupt() — workflow freezes here
   - State saved to PostgreSQL

2. FastAPI: notifies NestJS via internal HTTP call
   POST /internal/approvals
   {
     "workflow_id": "...",
     "incident_id": "...",
     "action": "rollback_deployment",
     "target": "payment-api-staging",
     "params": {"version": "v2.4.0"},
     "reason": "Deployment at 03:12 preceded latency spike"
   }

3. NestJS: creates approval record (status: PENDING)
   - Writes audit log: ACTION_PROPOSED

4. Frontend: displays pending approval
   - User sees: proposed action, reason, evidence summary
   - Buttons: [Approve] [Reject with reason]

5. User clicks Approve:
   POST /approvals/{id}/decide
   {"decision": "APPROVED", "note": "Looks right, proceed"}

6. NestJS:
   - Updates approval record (status: APPROVED, reviewed_by: user_id)
   - Writes audit log: ACTION_APPROVED
   - Calls FastAPI: POST /agent/resume/{workflow_id} {"decision": "APPROVED"}

7. FastAPI: resumes LangGraph workflow
   - Workflow continues from interrupt point

8. execute_action node:
   - Calls NestJS to verify: GET /approvals/{id}
   - Checks: status == APPROVED AND reviewed_by != null
   - Only proceeds if both checks pass
   - Calls restricted diagnostic worker
   - Writes tool_execution record

9. verify_outcome node:
   - Polls service health 3 times (every 30s)
   - Compares before/after metrics
   - Determines: success, partial, or failure

10. Update incident:
    - FastAPI notifies NestJS: investigation complete
    - NestJS updates incident status: RESOLVED or CLOSED
    - Writes audit log: INCIDENT_RESOLVED
```

---

## What the User Sees

### Approval Card (UI Component)

```
┌─────────────────────────────────────────────────────────────────┐
│  ⚠ ACTION REQUIRES YOUR APPROVAL                                │
├─────────────────────────────────────────────────────────────────┤
│  Action:   Rollback Deployment                                  │
│  Target:   payment-api-staging (v2.4.1 → v2.4.0)              │
│                                                                 │
│  Reason:                                                        │
│  Deployment v2.4.1 was deployed 18 minutes before the latency  │
│  spike began. Error logs confirm connection pool exhaustion     │
│  starting at the same time. A similar incident (INC-0892) was  │
│  resolved by rollback.                                         │
│                                                                 │
│  Evidence cited:                                                │
│  • deployment_history tool (deployed_at: 03:12 UTC)            │
│  • error_logs tool (ConnectionPoolExhausted × 235)             │
│  • INC-0892 (previous similar incident)                        │
│                                                                 │
│  ┌────────────┐           ┌──────────────────┐                 │
│  │  ✓ APPROVE │           │  ✗ REJECT         │                 │
│  └────────────┘           └──────────────────┘                 │
└─────────────────────────────────────────────────────────────────┘
```

### After Rejection

```
┌─────────────────────────────────────────────────────────────────┐
│  Reject: Please provide a reason (optional)                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ The deployment was for a hotfix unrelated to the pool   │   │
│  │ issue. Investigating DB settings instead.               │   │
│  └─────────────────────────────────────────────────────────┘   │
│  [ Confirm Rejection ]                                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## NestJS Implementation

### Approval DTO

```typescript
export class DecideApprovalDto {
  @IsEnum(['APPROVED', 'REJECTED'])
  decision: 'APPROVED' | 'REJECTED';

  @IsString()
  @IsOptional()
  note?: string;
}
```

### Approval Service

```typescript
async decide(approvalId: string, userId: string, dto: DecideApprovalDto): Promise<Approval> {
  const approval = await this.findPending(approvalId);
  
  if (!approval) {
    throw new NotFoundException('Approval not found or already decided');
  }
  
  // Update approval record
  await this.db.update(approvals).set({
    status: dto.decision,
    reviewedBy: userId,
    reviewedAt: new Date(),
    rejectionReason: dto.decision === 'REJECTED' ? dto.note : null,
  }).where(eq(approvals.id, approvalId));
  
  // Write audit log
  await this.auditLog.write({
    eventType: dto.decision === 'APPROVED' ? 'ACTION_APPROVED' : 'ACTION_REJECTED',
    actorType: 'USER',
    actorId: userId,
    incidentId: approval.incidentId,
    metadata: { approvalId, action: approval.proposedAction, note: dto.note },
  });
  
  // Notify FastAPI to resume the workflow
  await this.fastApiClient.post(`/agent/resume/${approval.agentRunId}`, {
    decision: dto.decision,
  });
  
  return approval;
}
```

---

## Security Properties

| Property | Enforcement |
|---|---|
| Only authenticated users can approve | NestJS JWT guard on approval endpoint |
| Only engineers and admins can approve | NestJS role guard |
| Agent cannot approve itself | Approval endpoint requires human User JWT |
| Approval IDs are single-use | NestJS marks as APPROVED/REJECTED after first decision |
| Backend verifies before execution | execute_action node re-checks NestJS before calling worker |
| Every decision is audited | Audit log written on every approve/reject |

---

## Edge Cases

| Scenario | Behavior |
|---|---|
| User approves then service restarts | LangGraph resumes from checkpoint, re-verifies approval |
| Two users try to approve simultaneously | Optimistic lock: first writer wins, second gets "already decided" error |
| Approval expires (timeout) | Not implemented in MVP; add a TTL check in Phase 11+ |
| Agent proposes action with no approval created | Cannot happen — propose_action node always creates approval before interrupt |
| FastAPI resume called without approval | execute_action node blocks with SecurityError |
