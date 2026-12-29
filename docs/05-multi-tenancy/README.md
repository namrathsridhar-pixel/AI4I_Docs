[Home](../../README.md) › Multi Tenancy

# Multi Tenancy

One Orchestrate deployment can serve many organisations. Each one is an **institution**, with its own users, applications, API keys, limits and data. The portal uses the word institution; some technical material uses tenant for the same thing.

| | |
|---|---|
| **Who** | Adopter Admin for all institutions. Institution Admin for their own |
| **Where** | Adopter Admin: **Manage > Institutions**. Institution Admin: **Manage > Institution** |

## What do you want to do?

| Task | Page |
|---|---|
| Add a new institution | [Onboard an institution](onboard-an-institution.md) |
| Find an institution or update its details | [View and edit institutions](view-and-edit-institutions.md) |
| Suspend, deactivate or activate | [Institution status](institution-status.md) |
| Add or manage people | [Institution users](institution-users.md) |
| Understand what is kept separate | [Isolation](isolation.md) |
| Set limits and spending | [Assign tier and budget](assign-tier-and-budget.md) |
| See who changed an institution's status | [Audit logs](audit-logs.md) |

## Institution lifecycle

```mermaid
flowchart LR
  C([Create]) --> P([Pending Activation]):::mute
  P -->|Contact sets<br/>a password| A([Active]):::ok
  A <-->|Suspend / Activate| S([Suspended]):::warn
  A -->|Deactivate| D([Deactivated]):::bad
  S -->|Deactivate| D
  D -->|Activate| A
  P -->|Deactivate| D
  class C start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

> [!NOTE]
> The **Default Institution** holds the adopter's own staff and people who sign up by themselves. It is always active and cannot be suspended, deactivated or renamed.

---

← [Edit a service](../04-service-management/edit-a-service.md) &nbsp;|&nbsp; [Onboard an institution](onboard-an-institution.md) →
