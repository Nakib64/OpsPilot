# Feature: Incident Management

## What This Feature Does

Incident management is the core business domain of OpsPilot. It tracks the lifecycle of every operational problem from initial report through investigation to resolution.

An **incident** represents a confirmed or suspected operational problem. A **ticket** is the initial user report that triggers an investigation.

---

## Incident Lifecycle

```
NEW → INVESTIGATING → AWAITING_APPROVAL → ACTION_IN_PROGRESS → RESOLVED
 ↓                           ↓
CLOSED                    CLOSED (rejected)
```

| Status | Meaning |
|---|---|
| `NEW` | Ticket submitted, investigation not yet started |
| `INVESTIGATING` | Agent workflow is running |
| `AWAITING_APPROVAL` | Agent has proposed an action, waiting for human decision |
| `ACTION_IN_PROGRESS` | Approved action is executing |
| `RESOLVED` | Action completed and outcome verified |
| `CLOSED` | Incident closed (action rejected, insufficient info, or manual close) |

---

## Data Model

```
Incident
├── id (UUID)
├── title (string)
├── description (string, optional)
├── status (enum: see above)
├── severity (LOW | MEDIUM | HIGH | CRITICAL)
├── category (string: "API Performance", "Database", etc.)
├── affected_service (string: service name)
├── created_by (User)
├── assigned_to (User, optional)
├── created_at (timestamp)
├── updated_at (timestamp)
├── resolved_at (timestamp, optional)
│
├── Tickets (1→many)
│   └── Ticket
│       ├── id
│       ├── content (the original problem description)
│       └── submitted_by (User)
│
├── AgentRuns (1→many, usually 1)
│   └── AgentRun
│       ├── workflow_id (LangGraph thread_id)
│       ├── status
│       ├── report (JSON)
│       └── metrics
│
└── Approvals (1→many, usually 1)
    └── Approval
        ├── proposed_action
        ├── status (PENDING | APPROVED | REJECTED)
        └── reviewed_by
```

---

## NestJS API Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/incidents` | Create incident + ticket | engineer+ |
| GET | `/incidents` | List incidents (with filters) | any |
| GET | `/incidents/:id` | Get incident with full detail | any |
| PATCH | `/incidents/:id` | Update title, severity, assignment | engineer+ |
| POST | `/incidents/:id/close` | Manually close incident | engineer+ |
| GET | `/incidents/:id/report` | Get agent investigation report | any |
| GET | `/incidents/:id/audit` | Get audit log for incident | any |

---

## Who Can Do What (RBAC)

| Action | Viewer | Engineer | Admin |
|---|---|---|---|
| View incidents | ✓ | ✓ | ✓ |
| Submit ticket | ✗ | ✓ | ✓ |
| Approve action | ✗ | ✓ | ✓ |
| Close incident | ✗ | ✓ | ✓ |
| Manage users | ✗ | ✗ | ✓ |

---

## Status Transitions (Business Rules)

```typescript
// In NestJS incidents service
const VALID_TRANSITIONS = {
  NEW: ["INVESTIGATING", "CLOSED"],
  INVESTIGATING: ["AWAITING_APPROVAL", "RESOLVED", "CLOSED"],
  AWAITING_APPROVAL: ["ACTION_IN_PROGRESS", "CLOSED"],
  ACTION_IN_PROGRESS: ["RESOLVED", "CLOSED"],
  RESOLVED: ["CLOSED"],
  CLOSED: [],  // terminal state
};

function validateTransition(from: Status, to: Status): void {
  if (!VALID_TRANSITIONS[from].includes(to)) {
    throw new BadRequestException(
      `Cannot transition from ${from} to ${to}`
    );
  }
}
```

---

## Frontend Views

### Incident List
- Table with: ID, title, severity badge, status badge, affected service, age, assigned to
- Filters: status, severity, service, date range
- Sort by: created date (default), severity, status
- Each row is clickable → incident detail

### Incident Detail
- Header: title, severity, status, affected service
- Timeline: status changes with timestamps
- Investigation Report panel: shows findings with source citations
- Pending Approval panel (if applicable): proposed action with Approve/Reject buttons
- Audit Log panel: all events for this incident

### Ticket Submission Form
- Fields: title, description, affected service (dropdown), severity estimate (optional)
- After submission: redirect to incident detail, show "Investigation started" notification

---

## Notifications (Phase 11+)

Future enhancement: notify assigned engineer when:
- Investigation complete
- Approval required
- Action executed
- Incident resolved

For now: users poll the incident detail page or use the incident list to see status changes.
