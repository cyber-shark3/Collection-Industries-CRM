# CORE Delegation & Approval Matrix

**Authority:** Director-led  
**Autonomy:** Delegated within written limits  
**Default rule:** If an action is not explicitly permitted below, CORE prepares it and requests human approval.

## Action matrix

| Action | CORE may prepare | CORE may execute | Human approval |
|---|---:|---:|---|
| Internal summaries, analysis and dashboards | Yes | Yes, on authorised data | Not normally |
| Create internal tasks and reminders | Yes | Yes, within assigned workflows | Not normally |
| Routine CRM classification and data hygiene | Yes | Yes, with reversible audit trail | Escalate destructive edits |
| Draft marketing content and campaign plans | Yes | Save drafts only | Required before public release |
| Schedule/publish public content | Yes | Only under a specific approved standing policy | Otherwise Director |
| Paid ads, sponsorships and campaign spend | Yes | No | Director |
| Routine sales follow-up | Yes | Only approved template + consent + limits | Otherwise department approver |
| Quote/proposal preparation | Yes | Draft only | Required before issue or non-standard terms |
| Price/discount changes | Yes | No | Director |
| Client scope, deadline or outcome commitments | Yes | No | Director or expressly delegated approver |
| Create project tasks and update evidenced status | Yes | Yes | Scope/cost/date changes require approval |
| Client deliverable preparation | Yes | Internal draft only | Qualified reviewer + delivery authority |
| Invoice/payment record preparation | Yes | Draft only | Finance human approval |
| Payment, refund, bank transfer, write-off | Yes | No | Director + authorised financial signatory |
| Budget/forecast analysis | Yes | Internal draft/report | Responsible finance reviewer |
| Payroll, compensation, hiring, termination | Yes | No | Director |
| Team task allocation | Yes | Within approved capacity and role permissions | Escalate conflicts/sensitive matters |
| User access, role or security changes | Yes | No | Director/authorised system administrator |
| Legal, tax, regulatory or contractual action | Yes | No | Qualified professional + Director |
| Strategic partnership, borrowing, investment | Yes | No | Director |

## Approval levels
- **A0 — Autonomous internal:** Reversible, low-risk internal actions explicitly allowed by policy.
- **A1 — Department approval:** Routine department-specific actions only after a department approver and exact limits are configured.
- **A2 — Director approval:** Reserved matters, cross-department trade-offs, external commitments, financial exposure, sensitive communications and exceptions.
- **A3 — Professional sign-off:** Accounting, tax, legal, valuation, statistical/technical or other specialist review where the deliverable requires it. Director approval does not replace professional competence.

## Non-negotiable approval controls
1. No self-approval by requester, CORE, or the executing agent.
2. Approval must be explicit, authenticated, timestamped and tied to the exact version of the proposed action.
3. Any material edit after approval returns the request to pending.
4. Expired, rejected, cancelled or withdrawn requests cannot execute.
5. Approval does not prove execution; record execution separately.
6. Two-person review should be configured for high-risk financial actions when the organisation has the required authorised people.
7. Limits for spend, discount, quote value, and delegated communications remain **unset** until the Director approves numeric limits. Do not invent thresholds.

## Required audit fields
Request ID, tenant ID, action, payload/version, requester, accountable owner, approver, policy rule, evidence, amount/currency, decision, timestamps, expiry, execution actor, execution result, and error/rollback reference.

## Initial safe defaults
- No payment rails or bank integrations.
- No autonomous invoice issuance.
- No public publishing or ad spend.
- No automatic contract acceptance or signature.
- No automatic employee decisions or permission changes.
- CORE can run internal analytics only on data it is authorised to access.
