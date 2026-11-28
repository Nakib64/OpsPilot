# Feature: Audit Logging

## Purpose

The audit log is an append-only, tamper-evident record of every significant action taken in OpsPilot. It answers the question: **"Who decided what, when, and what happened as a result?"**

---

## Why Audit Logging Matters

For an AI system that can propose and execute infrastructure changes, audit logging is not optional. It serves:

1. **Accountability** — Who approved the rollback? When? What reason did they give?
2. **Debugging** — Why did the incident get marked RESOLVED at 03:47? What executed?
3. **Security forensics** — Was there any unauthorized tool call? Any approval bypass attempt?
4. **Compliance** — Evidence that humans reviewed AI recommendations before action

This is exactly what a real company would require before deploying a system like this. Demonstrating it shows maturity beyond a basic demo.

---

## Events Logged

| Event Type | Actor | When |
|---|---|---|
| `TICKET_SUBMITTED` | USER | User submits a ticket |
| `INCIDENT_CREATED` | SYSTEM | Incident record created |
| `INVESTIGATION_STARTED` | SYSTEM | Agent workflow begins |
| `TOOL_CALLED` | AGENT | Agent calls a diagnostic tool |
| `ACTION_PROPOSED` | AGENT | Agent formulates action proposal |
| `APPROVAL_CREATED` | SYSTEM | Approval record created |
| `ACTION_APPROVED` | USER | Human approves proposed action |
| `ACTION_REJECTED` | USER | Human rejects proposed action |
| `ACTION_EXECUTED` | SYSTEM | Diagnostic worker executes action |
| `EXECUTION_VERIFIED` | SYSTEM | Outcome verification complete |
| `INCIDENT_RESOLVED` | SYSTEM | Incident marked RESOLVED |
| `INCIDENT_CLOSED` | USER/SYSTEM | Incident manually or automatically closed |
| `SECURITY_VIOLATION` | SYSTEM | Unauthorized tool call or approval bypass attempt |

---

## Schema

```sql
CREATE TABLE audit_log (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type   VARCHAR(100) NOT NULL,
    actor_type   VARCHAR(20) NOT NULL CHECK (actor_type IN ('USER', 'SYSTEM', 'AGENT')),
    actor_id     TEXT,           -- user UUID or service name
    incident_id  UUID,           -- the incident this event belongs to
    metadata     JSONB,          -- event-specific details
    created_at   TIMESTAMPTZ DEFAULT NOW()
);

-- Prevent modification after insert
CREATE RULE no_update_audit AS ON UPDATE TO audit_log DO INSTEAD NOTHING;
CREATE RULE no_delete_audit AS ON DELETE TO audit_log DO INSTEAD NOTHING;
```

---

## Example Audit Log for a Complete Incident

```
TIME       EVENT_TYPE             ACTOR_TYPE  ACTOR_ID            METADATA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
03:15:00   TICKET_SUBMITTED       USER        john@company.com    {title: "Payment API slow"}
03:15:01   INCIDENT_CREATED       SYSTEM      nestjs-backend      {incident_id: "INC-001"}
03:15:02   INVESTIGATION_STARTED  SYSTEM      nestjs-backend      {workflow_id: "wf-abc123"}
03:15:08   TOOL_CALLED            AGENT       langgraph-agent     {tool: "get_service_health", service: "payment-api"}
03:15:09   TOOL_CALLED            AGENT       langgraph-agent     {tool: "get_deployment_history", hours: 2}
03:15:10   TOOL_CALLED            AGENT       langgraph-agent     {tool: "get_error_logs", minutes: 30}
03:15:11   TOOL_CALLED            AGENT       langgraph-agent     {tool: "search_incident_history"}
03:15:18   ACTION_PROPOSED        AGENT       langgraph-agent     {action: "rollback_deployment", target: "payment-api-staging"}
03:15:18   APPROVAL_CREATED       SYSTEM      nestjs-backend      {approval_id: "apr-xyz789"}
03:22:33   ACTION_APPROVED        USER        sarah@company.com   {approval_id: "apr-xyz789", note: "Looks correct"}
03:22:33   ACTION_EXECUTED        SYSTEM      diagnostic-worker   {action: "rollback_deployment", success: true}
03:23:12   EXECUTION_VERIFIED     SYSTEM      nestjs-backend      {latency_p95_ms: 280, error_rate: 0.1}
03:23:12   INCIDENT_RESOLVED      SYSTEM      nestjs-backend      {resolution: "Rollback successful"}
```

---

## NestJS Implementation

```typescript
// src/audit/audit.service.ts
@Injectable()
export class AuditService {
  constructor(private readonly db: DatabaseService) {}

  async log(event: {
    eventType: string;
    actorType: 'USER' | 'SYSTEM' | 'AGENT';
    actorId?: string;
    incidentId?: string;
    metadata?: Record<string, unknown>;
  }): Promise<void> {
    // Synchronous insert — do not await in hot paths, but handle errors
    await this.db.execute(
      `INSERT INTO audit_log (event_type, actor_type, actor_id, incident_id, metadata)
       VALUES ($1, $2, $3, $4, $5)`,
      [event.eventType, event.actorType, event.actorId, event.incidentId, event.metadata]
    );
  }
}
```

---

## Viewing Audit Logs

### API Endpoint
```
GET /incidents/:id/audit
```

Returns all audit events for a specific incident, ordered by `created_at`.

### Frontend Display
Rendered as a vertical timeline in the incident detail view, showing:
- Event type with an icon (👤 user, ⚙ system, 🤖 agent)
- Who did it
- When
- Relevant metadata (action type, tool name, decision)

---

## Why the Audit Log Cannot Be Tampered With

1. **PostgreSQL rules** prevent UPDATE and DELETE
2. **NestJS is the only writer** — FastAPI cannot write audit records directly
3. **FastAPI audit calls go through NestJS API** — with authentication
4. **The agent has no credentials** to call the NestJS audit endpoint directly
