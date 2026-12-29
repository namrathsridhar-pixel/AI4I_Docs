[Home](../../README.md) › [Tier Management](README.md) › Create a tier

# Create a tier

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers > Create Tier** |
| **Before you start** | Decide the monthly quota for each task type, and the rate limit |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A[Open Catalog › Tiers]
  A --> B[Click Create Tier]
  B --> C[Enter name, rate limit<br/>and quotas]
  C --> D{Valid?}
  D -->|No| E[Errors shown next<br/>to each field]:::bad
  E --> C
  D -->|Yes| F[Tier created as Inactive]:::mute
  F --> G{Activate now?}
  G -->|No| H([Stays Inactive.<br/>Cannot be used yet])
  G -->|Yes| I[Click Activate and confirm]
  I --> J[Tier is Active]:::ok
  J --> K([Ready to map to services<br/>and assign to institutions])
  class S,H,K start
  class A,B,C,I step
  class D,G ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Fields

| Field | Required | Rule |
|---|---|---|
| **Tier Name** | Yes | 2-100 characters. Must be unique |
| **Description** | No | Who the tier is for |
| **Rate Limit (per minute)** | No | Requests per minute (RPM) for institutions on this tier, counted separately for each of their API keys. Leave blank to use the platform default |
| **Model Task Type** | Yes, at least one | Each task type can be added once |
| **Unit** | Filled in | Set by the task type, for example tokens for LLM |
| **Limit** | Yes | Monthly quota. A whole number from 1 to 100,000,000,000 |

Click **Add Quota** to cover another task type.

> [!IMPORTANT]
> Add every task type the tier will need before you create it. New task types cannot be added later.

## Next

Activate the tier, then [create a service](../04-service-management/create-a-service.md) and map it to this tier.

---

← [Tier Management](README.md) &nbsp;|&nbsp; [Edit a tier](edit-a-tier.md) →
