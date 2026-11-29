# End-to-end payment journey

```mermaid
flowchart TD
  A["Merchant creates order"] --> B["Checkout shows UPI ID, QR or link"]
  B --> C["Payer uses existing UPI app"]
  C --> D["Payer bank sends via UPI to receiving bank"]
  C -. "Browser return" .-> E["Transaction-scoped payer observation"]
  D -. "Authorized notification" .-> F["Receiver or email observation"]
  E --> G["Agentic Pay correlates evidence"]
  F --> G
  G --> H{"Evidence decision"}
  H -->|"Supporting evidence matched"| I["Record evidence outcome"]
  H -->|"Missing, conflicting or ambiguous"| J["Pending or review"]
  I --> K["Ledger, status and receipt"]
  J --> K
```

The order binds the amount, receiving account and reference. The payer completes payment in the UPI app. Browser return and authorized observations can support reconciliation. Supporting evidence alone does not establish independently verified bank settlement.

[Agentic Pay](/Tashima-Tarsh/DISHA8.2/wiki/Agentic-Pay) · [Android and Email Observers](/Tashima-Tarsh/DISHA8.2/wiki/Android-and-Email-Observers)