# CI Roles & Permissions — Initial Model

## Role definitions
| Role | Default scope |
|---|---|
| Director | Final management authority; company-wide policy and reserved approvals |
| Department Lead | Department records and explicitly delegated department approvals |
| Finance Reviewer | Review finance records and calculations; no bank authority by default |
| Analyst / Specialist | Assigned projects and datasets; draft and review work within competence |
| Operations / Project Coordinator | Task and project coordination within assigned scope |
| Team Member | Assigned tasks and permitted department records |
| Client User | Own client workspace, own documents and explicitly shared deliverables |
| CORE Service Agent | Narrow, service-scoped permissions; no human approval authority |
| Auditor / Read-only | Read approved records and audit trails; no write permissions |

## Initial assignment policy
- The Director role is a system permission, not a display-name match.
- The known team roster may be entered as people records, but actual login identity, department, lead status and approval scope must be verified by the Director before access is granted.
- Do not infer department-head status from a person's profession or previous project assignment.
- CORE service identities must be separate from human identities and must use least-privilege access.
- Client users must never inherit internal employee permissions.

## Implementation requirements
1. Enforce permissions on the server and database, not only in the UI.
2. Use tenant-scoped membership and Row Level Security for every company-owned record.
3. Deny by default; grant only necessary capabilities.
4. Keep service-role secrets server-side and out of browser bundles.
5. Audit role, membership and permission changes.
6. Test cross-tenant access and privilege escalation before production.
