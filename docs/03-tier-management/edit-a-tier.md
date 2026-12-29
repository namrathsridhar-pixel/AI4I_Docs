[Home](../../README.md) › [Tier Management](README.md) › Edit a tier

# Edit a tier

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers**, then the edit icon |

## What changes, and when

| Change | Takes effect |
|---|---|
| Name or description | Immediately |
| Rate limit | Immediately. Clear the field to return to the platform default |
| Quota | On the **1st of next month** |
| Task types | Cannot be added after the tier is created |

## Schedule a quota change

```mermaid
flowchart TB
  S([Start]) --> A[Open the tier for editing]
  A --> B[Click Schedule a change<br/>next to the quota]
  B --> C[Enter the new limit]
  C --> D[Click Confirm Schedule]
  D --> E[Change is pending.<br/>Current quota still applies]:::mute
  E --> F{Changed your mind<br/>before the 1st?}
  F -->|Set another value| C
  F -->|Cancel it| G([Current quota stays])
  F -->|No| H[New quota applies on the 1st]:::ok
  class S,G start
  class A,B,C,D step
  class F ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

- If you schedule more than one change, the last value applies.
- Changing one task type does not affect the others.
- Institutions on the tier are told about the change by [email](../12-alerts-and-notifications/alert-catalogue.md).

**Example.** A tier allows 1,000,000 translation characters a month. On the 10th, the Adopter Admin schedules 500,000. Institutions keep the full 1,000,000 until the end of the month. On the 1st, their usage resets and the new limit of 500,000 applies.

## Move services and institutions to another tier

The edit screen also lists the services mapped to the tier and the institutions assigned to it.

- Use **Reassign Tier** to move a service.
- Use **Change Tier** to move an institution.

---

← [Create a tier](create-a-tier.md) &nbsp;|&nbsp; [Tier status](tier-status.md) →
