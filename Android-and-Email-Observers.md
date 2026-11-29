# Android and email observers

The receiver-side design uses an authorized Android device for enrollment, heartbeat, reconnect and transaction-scoped observations. The Android APK, cloud agent and ReDroid integration are candidate components. The payer uses an existing UPI app.

Email can provide supporting payment references and amounts from an authorized mailbox. Limit collection to the relevant transaction and preserve the source and time of each observation.

| Validation | Evidence required |
|---|---|
| APK build | Successful build for the exact source commit |
| Cloud integration contract | Passing mocked enrollment, status and connectivity tests |
| Live runtime | Independently verified device identity, connectivity, display, heartbeat and recovery |
| Payment evidence | Correlation with the intended order and independent review of provenance |

A device icon, screen image or payment notification alone cannot establish bank settlement. Keep mailbox contents, device credentials and payment records private.

[Agentic Pay](/Tashima-Tarsh/DISHA8.2/wiki/Agentic-Pay) · [Production and CI](/Tashima-Tarsh/DISHA8.2/wiki/Production-and-CI)