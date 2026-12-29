[Home](../../README.md) › [Usage Dashboard](README.md) › Budget

# Budget

Shows how much has been allocated, spent and left at each level.

```mermaid
flowchart LR
  A[All institutions<br/>Adopter view only] --> B[One institution] --> C[One application] --> D[Its API keys]
  class A,B,C,D step
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

| Section | What it shows | Changes with the date range? |
|---|---|---|
| **Budget Overview** | Allocated, spent to date and remaining | No |
| **Budget Risk** | How many institutions, applications or keys are in each status | No |
| **Spending Activity** | Total spend, average per day and highest day | Yes |
| **Budget Utilisation** | A table with one row for each institution, application or key | Only the **Spend in Period** column |

## Budget status

| Status | Budget used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% or more |
| **No Budget** | No current budget |

The 80% level is the default and can be changed for your deployment.

---

← [Model](model.md) &nbsp;|&nbsp; [Applications](applications.md) →
