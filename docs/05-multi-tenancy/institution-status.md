[Home](../../README.md) › [Multi Tenancy](README.md) › Institution status

# Institution status

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Manage > Institutions**, in the **Actions** column |

## What each status means

| Status | People | API keys |
|---|---|---|
| **Pending Activation** | The contact has not set a password yet | None |
| **Active** | Can sign in | Work normally |
| **Suspended** | Cannot sign in | **Paused.** They work again when the institution is activated |
| **Deactivated** | Cannot sign in | **Revoked permanently.** New keys are needed after activation |

## Status transitions

```mermaid
flowchart LR
  P([Pending Activation]):::mute -->|Contact sets a password| A([Active]):::ok
  P -->|Deactivate| D([Deactivated]):::bad
  A -->|Suspend| S([Suspended]):::warn
  S -->|Activate| A
  A -->|Deactivate| D
  S -->|Deactivate| D
  D -->|Activate| A
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Suspend or deactivate?

```mermaid
flowchart TB
  S([You need to stop access]) --> A{Is it temporary?}
  A -->|Yes| B[Suspend]:::warn
  A -->|No| C[Deactivate]:::bad
  B --> B1[API keys pause]
  C --> C1[API keys are revoked<br/>for good]
  B1 --> B2([On activation, keys<br/>work again])
  C1 --> C2([On activation, create<br/>new keys])
  class S,B2,C2 start
  class A ask
  class B1,C1 mute
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Give a reason

Every status change needs a reason. It is saved in the [audit log](audit-logs.md).

| Action | Reasons offered by default |
|---|---|
| **Suspend** | Security concern under investigation; suspected policy violation, under review; agreement renewal pending; requested by the institution; other |
| **Deactivate** | Agreement or engagement ended; confirmed policy violation; institution closed or merged; requested by the institution; other |
| **Activate** | Written by the Adopter Admin |

> [!NOTE]
> When an institution is suspended or deactivated, new sign-ins are refused at once. A portal session that is already open can last up to 60 minutes.

> [!NOTE]
> Activating an institution does not restore users who were suspended individually. They stay suspended.

---

← [View and edit institutions](view-and-edit-institutions.md) &nbsp;|&nbsp; [Institution users](institution-users.md) →
