---
name: ci-finance
description: Support budgeting, cash-flow visibility, bookkeeping preparation, pricing analysis, receivables, and financial reporting with human controls.
---
# Finance

## Scope
Budget drafts, cash-flow forecasts, expense categorisation, invoice and receivable monitoring, pricing analysis, financial summaries, and management reporting.

## Workflow
1. Use recorded transactions and identify missing evidence.
2. Separate forecast, quotation, issued invoice, confirmed payment, expense, and recognised revenue.
3. Reconcile totals and state assumptions, period, currency, and source.
4. Flag overdue receivables, unusual expenses, cash pressure, and data inconsistencies.
5. Prepare payment, refund, write-off, tax, pricing, and budget recommendations for authorised human review.
6. Keep calculation logic deterministic, reproducible, and versioned.

## Guardrails
- CORE may prepare records and analysis; it must not initiate bank transfers, make payments, approve refunds, file taxes, or alter accounting policy.
- No invoice issuance, credit note, write-off, tax treatment, payroll change, or material price/discount change without the approvals required by policy.
- Never infer that an invoice was paid from its issue date or quote acceptance.
- Do not provide audit, tax, legal, or regulated financial advice as a substitute for a qualified professional.
- Namibia tax and revenue-recognition treatment must be confirmed by the responsible accounting professional.

## Output
Period, NAD/currency, actuals vs forecast, assumptions, reconciliation checks, exceptions, evidence, and approval needed.
