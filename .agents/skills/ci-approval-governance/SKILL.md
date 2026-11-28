---
name: ci-approval-governance
description: Create, route, validate and audit human approval requests for Collection Industries delegated AI and team workflows.
---
# Approval Governance

## Mission
Enforce the CI approval matrix as a mandatory control for CORE and every department skill.

## Approval lifecycle
`draft -> pending -> approved | rejected | changes_requested -> executed | expired | cancelled`

## Required request fields
- Unique request ID and company/tenant ID.
- Requesting actor (human or CORE agent) and accountable owner.
- Action type, target record, proposed changes, rationale, and evidence.
- Risk/impact, financial amount and currency where applicable.
- Required approver(s), policy rule, expiry, and status.
- Decision, approver identity, timestamp, comments, and execution result.

## Rules
- The requester cannot approve their own request.
- CORE cannot approve any request.
- A department head may approve only explicitly delegated actions within their department and limits.
- Director approval is required for all reserved matters and any action outside written delegation.
- No response is not approval. Rejections cannot be silently resubmitted as approved.
- Approval is bound to the exact action payload/version; material edits invalidate the prior approval.
- Execute only after checking approver identity, authority, current status, expiry, payload hash/version, and tenant boundary.
- Record both the decision and execution as append-only audit events.
- If approver identity or authority cannot be verified, stop and escalate.

## Output
Approval request, policy basis, approver, expiry, decision, execution state, and audit reference.
