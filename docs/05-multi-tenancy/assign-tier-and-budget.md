[Home](../../README.md) › [Multi Tenancy](README.md) › Assign tier and budget

# Assign tier and budget

An institution needs a tier and a budget before its applications can use any service.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Manage > Institutions**, then **Assign Tier** in the **Actions** column |
| **Before you start** | At least one active tier, with a published service mapped to it |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A{Does the institution<br/>have a tier?}
  A -->|No| B[Click Assign Tier]
  B --> C[Select a tier, budget<br/>and dates]
  C --> D[Click Assign]
  D --> E[Tier and budget apply]:::ok
  A -->|Yes| F[Click Manage Tier]
  F --> G{What do you<br/>want to change?}
  G -->|Tier| H[Select another<br/>active tier]
  G -->|Budget| I[Top up the budget]
  G -->|Dates| J[Extend the end date]
  H --> K[New limits apply now]:::ok
  I --> K2[New budget applies now]:::ok
  J --> K3[Budget period extended]:::ok
  class S start
  class B,C,D,F,H,I,J step
  class A,G ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Fields

| Field | Rule |
|---|---|
| **Tier** | One active tier |
| **Budget** | An amount in rupees |
| **Budget Effective From** | First day the budget can be used. Cannot be changed later |
| **Budget Effective To** | Last day the budget can be used. Can be moved later |

## Budget or quota?

| | Budget | Quota |
|---|---|---|
| **Limits** | Money spent | Units used, for each task type |
| **Set on** | Each institution | The tier |
| **Resets** | No. It is used up over the budget period | On the 1st of each month |
| **When it runs out** | All requests are blocked | Only that task type is blocked |

## Changing the tier

- The new tier's quota and rate limit apply immediately.
- The budget and the amount already spent do not change.
- Usage is counted separately for each tier. A new tier starts from zero. If the institution returns to an earlier tier in the same month, it continues from what it had already used there.

## Changing the budget

- A budget can be increased with a **top-up**.
- If the budget period has ended, requests are refused until the end date is extended.

> [!TIP]
> Turn on [budget and quota alerts](../12-alerts-and-notifications/configure-alerts.md) so institutions know before they run out.

---

← [Isolation](isolation.md) &nbsp;|&nbsp; [Audit logs](audit-logs.md) →
