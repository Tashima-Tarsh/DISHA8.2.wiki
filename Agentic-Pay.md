# Agentic Pay

Agentic Pay coordinates orders, receiving accounts, observations, workflow dispatch and reconciliation.

| Channel | Role |
|---|---|
| Debit observer | Collect transaction-scoped browser and payer-return signals |
| Credit observer | Accept authorized receiver-side observations |
| Email observer | Collect supporting evidence from an authorized mailbox |
| n8n dispatch | Authenticate the request and return a correlated PENDING acknowledgment |
| Reconciliation | Match amount, account, reference and timing; handle ambiguous and duplicate evidence |

The ledger records evidence provenance and outcomes. Keep pending, expired, conflicting and unmatched states distinguishable. A workflow acknowledgment is a processing status. Financial verification requires trustworthy evidence under an approved policy.

[Security and Privacy](/Tashima-Tarsh/DISHA8.2/wiki/Security-and-Privacy) · [Payment Journey](/Tashima-Tarsh/DISHA8.2/wiki/Payment-Journey)