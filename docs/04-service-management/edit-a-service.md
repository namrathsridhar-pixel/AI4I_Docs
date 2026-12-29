[Home](../../README.md) › [Service Management](README.md) › Edit a service

# Edit a service

You can edit a service while it is published. Institutions do not lose access while you edit.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Services**, then the edit icon |

| Can be changed | Cannot be changed |
|---|---|
| Description, endpoint, authentication token, hardware description, unit size, prices, tiers | Service name, Service ID, task type, model |

```mermaid
flowchart TB
  S([Start]) --> A[Click Edit]
  A --> B[Change the settings]
  B --> C[Click Save Changes]
  C --> D{Endpoint changed?}
  D -->|No| G[Saved]:::ok
  D -->|Yes| E{New endpoint<br/>responds?}
  E -->|Yes| G
  E -->|No| F[Error shown.<br/>Not saved]:::bad
  F --> B
  class S start
  class A,B,C step
  class D,E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## When changes apply

- **Price:** from the moment you save. Earlier requests keep the old price and are never recalculated.
- **Tiers:** from the next request. Institutions on a tier you remove can no longer call the service.
- **Endpoint:** from the next request, after the platform has tested it.

---

← [Service status](service-status.md) &nbsp;|&nbsp; [Multi Tenancy](../05-multi-tenancy/README.md) →
