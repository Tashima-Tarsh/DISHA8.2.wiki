# Platform architecture

```mermaid
flowchart TD
  A["Customers and operators"] --> B["CloudFront and S3 website"]
  A --> C["Application Load Balancer"]
  C --> D["ECS checkout"]
  C --> E["ECS Agentic Pay"]
  E --> F["ECS n8n workflow"]
  D --> G["PostgreSQL orders and records"]
  E --> G
  F --> H["Workflow storage and coordination"]
  I["Browser and authorized observer channels"] --> E
```

| Build context | Responsibility |
|---|---|
| [Checkout and workflow](https://github.com/Tashima-Tarsh/DISHA8.2/tree/main/releases/checkout-workflow) | Checkout backend, bundled frontend, migrations and n8n workflow |
| [Agentic Pay](https://github.com/Tashima-Tarsh/DISHA8.2/tree/main/releases/agentic) | Evidence orchestration, reconciliation and runtime tests |
| [Website](https://github.com/Tashima-Tarsh/DISHA8.2/tree/main/releases/website) | Public website and portal frontend; includes candidate Android observer source |

The build contexts ship independently. Check which frontend is served before changing shared UI. Current production n8n runs in regular mode; queue mode is covered in CI. Observer design and Android runtime availability are tracked independently.

[Production and CI](/Tashima-Tarsh/DISHA8.2/wiki/Production-and-CI) · [Android and Email Observers](/Tashima-Tarsh/DISHA8.2/wiki/Android-and-Email-Observers)