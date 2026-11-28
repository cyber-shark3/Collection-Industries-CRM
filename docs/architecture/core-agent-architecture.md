# CORE Agent Architecture

## Design
CORE is an orchestrator over small, bounded department skills. It does not receive unrestricted database or external-tool access.

```text
Authenticated user / scheduled trigger
              |
        CORE Orchestrator
              |
     Policy + Permission Gate
              |
   Department Skill / Workflow
              |
    Typed, scoped tool interface
              |
   Application services / database
              |
      Audit + Approval service
              |
   Result, escalation or approval
```

## Agent boundaries
- Each skill declares its purpose, permitted data, tools, outputs and prohibited actions.
- Department agents cannot grant permissions or approve their own actions.
- All writes go through application services that validate tenant, role, policy and record state.
- High-risk writes require a valid approval token bound to the proposed payload/version.
- AI output is untrusted input until validated by schemas and business rules.

## Execution classes
- `read`: authorised retrieval.
- `internal_write`: reversible internal record/task update.
- `draft_external`: prepare content but do not send/publish.
- `approval_required`: create a pending approval request.
- `blocked`: action is prohibited or unsupported.

## Reliability
Use idempotency keys for external side effects, retries only for safe operations, explicit timeouts, structured logs, and a dead-letter/reconciliation path. Never claim an action succeeded until the connected service confirms it.

## Current repository reality
The current app is a Next.js 14 CRM prototype with in-memory dashboard data. Supabase Auth, persistent application data, document storage, approval execution and AI processing are not yet connected. These documents define the target design; they do not claim those runtime controls already exist.

## Implementation order
1. Authentication, verified user profiles and tenant membership.
2. Server-side role/capability checks and RLS hardening.
3. Persistent task, activity and audit services.
4. Approval request/decision/execution records and policy gate.
5. Department skill registry and scoped tool adapters.
6. CORE orchestrator with read-only mode first.
7. Internal-write mode, then individually approved external integrations.
8. Monitoring, incident handling, backup and access review.
