# CORE Operating System Roadmap

## Baseline
The current CRM is a working UI prototype. It has entrepreneur and institutional lead markets and a tenant-aware initial schema, but the README confirms dashboard data is in memory. Authentication, persistence, file storage, invoicing and AI processing are not connected. Do not deploy as a live system for real client or financial data yet.

## Milestone 0 — Governance and repository skills
- Add this skill library, operating constitution, approval matrix and role model.
- Director reviews and approves governance documents.
- Confirm department leads, identities, numeric approval limits and communication policies.

## Milestone 1 — Secure foundation
- Supabase Auth and verified company memberships.
- Harden RLS; current migration explicitly says write policies must be tightened per role.
- Persistent audit, tasks, activities and settings.
- Secure private file storage and retention controls.

## Milestone 2 — Approvals and delegation
- Approval request, decision and execution records.
- Server-side policy engine and payload-version binding.
- Director approval inbox, department approval queue and immutable audit history.
- Negative tests: self-approval, expired approval, changed payload, wrong tenant, wrong role.

## Milestone 3 — Department operations
- Marketing and sales workflows.
- Project delivery, client onboarding and communications.
- Finance and HR records with restricted permissions.
- KPI definitions and management briefing.

## Milestone 4 — CORE orchestration
- Skill registry, tool schemas, per-skill capabilities and prompt/version management.
- Read-only agent mode, then safe internal writes.
- Human review for external actions and specialist outputs.
- Monitoring, cost limits, rate limits and failure handling.

## Milestone 5 — Controlled integrations
- Email/calendar/social/accounting integrations only after scope, consent and permissions are agreed.
- Start in draft mode; enable narrowly scoped execution after testing and Director sign-off.

## Definition of done
- Cross-tenant access tests pass.
- Every write has an authenticated actor and audit record.
- Reserved actions cannot execute without valid approval.
- AI cannot approve itself or alter its own authority.
- Every department has a named owner, clear workflow and measurable KPI.
- Backup, recovery, retention, incident response and access review are documented.
