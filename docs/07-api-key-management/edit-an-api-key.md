[Home](../../README.md) › [API Key Management](README.md) › Edit an API key

# Edit an API key

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys**, in the **Actions** column |

| To change | Use | Rule |
|---|---|---|
| Name or permissions | **Update API key** | At least one permission must stay selected |
| One key's budget | **Edit budget** | Cannot go below what the key has already spent |
| Several keys' budgets | **Bulk Update Budgets** | For the active keys of one application |
| Application or expiry | Cannot be changed | Create a new key instead |

```mermaid
flowchart TB
  S([Select an active key]) --> A{What do you<br/>want to change?}
  A -->|Name or permissions| B[Update API key]
  A -->|One budget| C[Edit budget]
  A -->|Several budgets| D[Bulk Update Budgets]
  B --> E{Valid?}
  C --> E
  D --> E
  E -->|No| F[Error shown]:::bad
  F --> A
  E -->|Yes| G[Saved. The key<br/>stays Active]:::ok
  class S start
  class B,C,D step
  class A,E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

The application keeps using the same key. Nothing needs to change on its side.

---

← [Create an API key](create-an-api-key.md) &nbsp;|&nbsp; [Rotate an API key](rotate-an-api-key.md) →
