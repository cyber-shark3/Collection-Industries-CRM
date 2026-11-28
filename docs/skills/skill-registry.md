# CORE Skill Registry

Each skill is a bounded operational capability. Skills provide instructions; application services enforce permissions. A skill file is not a security boundary by itself.

| Skill ID | Department | Main responsibility | Default execution |
|---|---|---|---|
| ci-core-management | Management | Coordinate company-wide operations and brief Director | Read + internal write |
| ci-marketing | Marketing | Campaigns, content and growth analytics | Draft; public actions gated |
| ci-sales-crm | Sales | Leads, pipeline, proposals and handoffs | CRM internal write; commitments gated |
| ci-finance | Finance | Budgets, cash flow and financial reporting | Analysis/draft; financial actions gated |
| ci-human-resources | HR | Team records, capacity and performance workflows | Restricted internal read/draft |
| ci-project-management | Operations | Projects, tasks, milestones and delivery | Internal write; scope changes gated |
| ci-business-intelligence | BI & Analytics | Secure data processing and decision support | Approved-data analysis; delivery review |
| ci-client-services | Client Services | Onboarding, requests and client communication | Draft; external communication gated |
| ci-strategy | Strategy | Research, feasibility and strategic options | Research/draft; commitments gated |
| ci-communications | Communications | Internal/external communication workflow | Draft; sending gated |
| ci-compliance | Compliance | Policy checks, data protection and risk escalation | Read/recommend; control changes gated |
| ci-approval-governance | Governance | Approval routing and audit enforcement | Create/validate; never approve |

## Skill contract
Every future skill must include: mission, permitted inputs, prohibited inputs, tools, workflow, approval gates, error/stop conditions, audit requirements, and output schema.

## Activation rule
A skill can be invoked only when the authenticated actor has access to the relevant tenant and the requested task falls within that skill's scope. The orchestrator must reject ambiguous or out-of-scope requests and route them to a human.
