# Feature: Ticket System

## Summary

The ticket system is the entry point for all incidents in OpsPilot. Users submit tickets describing problems they observe. Each ticket is attached to an incident and triggers the AI investigation workflow.

## Ticket vs Incident

| Ticket | Incident |
|---|---|
| Initial user report | The formal record of the problem |
| Submitted by a user | Created automatically when ticket submitted |
| Immutable after submission | Status changes throughout the lifecycle |
| Contains raw problem description | Contains classification, report, and resolution |

## Ticket Submission Flow

1. User fills out the submission form:
   - **Title** (required, min 10 chars): "Payment API latency spike"
   - **Description** (required): Full problem description
   - **Affected service** (optional dropdown): payment-api, auth-service, etc.
   - **Severity estimate** (optional): User's assessment

2. NestJS creates the incident record (status: NEW) and ticket record

3. NestJS calls FastAPI to start the investigation:
   `POST /agent/investigate {incident_id, ticket_content}`

4. FastAPI returns `workflow_id` immediately

5. NestJS updates incident status to INVESTIGATING and returns the incident to the frontend

6. Frontend redirects to incident detail page

## Multiple Tickets Per Incident

An incident can have multiple tickets — for example, if the same problem is reported by several users. The agent investigates based on the first ticket but all tickets are visible in the incident detail.

Future enhancement: analyze all tickets together to get a more complete picture of the problem scope.

## API

```
POST /incidents
{
  "title": "Payment API is slow",
  "description": "...",
  "affected_service": "payment-api",
  "severity": "HIGH"
}

→ 201 Created
{
  "id": "incident-uuid",
  "status": "NEW",
  "ticket_id": "ticket-uuid"
}
```

## Phase

Built in Phase 1 (basic CRUD). Frontend form finalized in Phase 12.
