[Home](../../README.md) › [Applications](README.md) › Edit an application

# Edit an application

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Applications** tab, in the **Actions** column |

## Flow

```mermaid
flowchart TB
  S([Open the Applications tab]) --> A{What do you<br/>want to change?}
  A -->|Details| B[Edit name, description<br/>or domain]
  A -->|One budget| C[Edit budget:<br/>enter a new %]
  A -->|Several budgets| D[Bulk Update Budgets:<br/>edit the rows you need]
  A -->|Backup service| E[Service fallbacks:<br/>add, change or remove]
  B --> V{Valid?}
  C --> V
  D --> V
  E --> V
  V -->|Yes| Z[Changes saved]:::ok
  V -->|No| X[Error shown.<br/>Correct it and try again]:::bad
  class S start
  class B,C,D,E step
  class A,V ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

| Change | What is checked |
|---|---|
| Details | The name is unique in the institution |
| Budget | The value is within the allowed range |
| Service fallbacks | Both services are selected and [allowed](service-fallback.md) |

## Edit the budget

The screen shows four figures before you change anything:

| Figure | Meaning |
|---|---|
| **Allocated** | The application's current share |
| **Consumed** | What it has already spent |
| **Remaining (Institution)** | What the institution has not yet allocated |
| **Allowed Range** | The lowest and highest values you can enter |

An application's budget cannot go below:

- what it has already spent, or
- what has already been given to its API keys.

To change several applications at once, use **Bulk Update Budgets**. Only the rows you change are saved.

---

← [Create an application](create-an-application.md) &nbsp;|&nbsp; [Service fallback](service-fallback.md) →
