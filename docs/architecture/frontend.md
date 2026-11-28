# Architecture: Next.js Frontend

## Purpose

The frontend is a clean, minimal operational dashboard built with **Next.js (App Router), TypeScript, and Tailwind CSS**.

**Engineering principle for OpsPilot:** Keep the frontend intentionally simple and functional. Your major learning investment should be in Python, NestJS/FastAPI integration, AI orchestration, evaluation, observability, and security — not building flashy UI animations.

---

## Pages & Route Structure

```
frontend/src/
├── app/
│   ├── layout.tsx                ← Auth provider + navigation shell
│   ├── page.tsx                  ← Redirects to /incidents (or /login)
│   ├── login/
│   │   └── page.tsx              ← Email + password login form
│   ├── incidents/
│   │   ├── page.tsx              ← Incident list (filters, status badges, table)
│   │   ├── new/
│   │   │   └── page.tsx          ← Ticket submission form
│   │   └── [id]/
│   │       └── page.tsx          ← Incident detail + report + approval + audit log
│   └── approvals/
│       └── page.tsx              ← Queue of all pending human approvals
│
├── components/
│   ├── StatusBadge.tsx           ← Incident & severity visual indicators
│   ├── InvestigationReport.tsx   ← Structured findings (evidence vs inference) + citations
│   ├── ApprovalCard.tsx          ← Proposed action + [Approve] / [Reject] workflow
│   └── AuditTimeline.tsx         ← Chronological immutable audit log timeline
│
└── lib/
    ├── api.ts                    ← Typed fetch wrapper talking ONLY to NestJS (:4000)
    └── auth.ts                   ← JWT session storage & route protection helpers
```

---

## Architectural Rules

1. **Frontend NEVER talks directly to FastAPI (`:8000`) or PostgreSQL.**
   All API requests go through the **NestJS Backend (`:4000`)**, which acts as the single API gateway, enforcing JWT authentication and RBAC.

2. **Polling for Investigation Progress (No WebSockets in MVP).**
   After submitting a ticket, the `/incidents/[id]` page polls `GET /incidents/:id` every 3 seconds while status is `NEW`, `INVESTIGATING`, or `ACTION_IN_PROGRESS`. Stop polling once status reaches `AWAITING_APPROVAL`, `RESOLVED`, or `CLOSED`.

3. **Role-Aware UI Controls (Defense in Depth).**
   - Hide `[Approve]` / `[Reject]` and `[Close Incident]` buttons for `viewer` users.
   - Note: Hiding buttons in UI is for UX only; security is enforced by NestJS guards (`RolesGuard`).

4. **Clear Separation of Evidence vs Hypothesis.**
   In `InvestigationReport.tsx`, visually separate:
   - **Verified Evidence** (`TOOL_DATA` and `DOCUMENT` findings, with clickable source labels)
   - **Hypothesis / Inference** (explicitly labeled with confidence score and "Requires Verification" tag)

---

## Build Timeline

- **Phase 1–11:** Test all backend features via `curl`, Swagger (`/docs`), and automated tests. Only keep minimal scaffolding in `frontend/` if needed.
- **Phase 12:** Build out the complete, clean operational dashboard UI and test the end-to-end user flow.
