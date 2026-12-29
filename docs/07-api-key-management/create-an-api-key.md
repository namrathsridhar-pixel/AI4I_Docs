[Home](../../README.md) › [API Key Management](README.md) › Create an API key

# Create an API key

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys > Create API Key** |

## Before you start

All three must be in place:

1. The institution has a **tier**.
2. The institution's **budget period** has not ended.
3. The application has a **budget**.

## Flow

```mermaid
flowchart TB
  S([Start]) --> P{Tier, budget period and<br/>application budget in place?}
  P -->|No| P1[Set these up first]:::warn
  P1 --> P
  P -->|Yes| A[Click Create API Key]
  A --> B[Enter the name, application,<br/>permissions, budget and expiry]
  B --> C{Valid?}
  C -->|No| D[Errors shown]:::bad
  D --> B
  C -->|Yes| E[Key created as Active]:::ok
  E --> F[Full key shown once.<br/>Copy and store it securely]
  F --> G([The application can<br/>send requests])
  class S,G start
  class A,B,F step
  class P,C ask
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
| **Key Name** | Yes | Up to 100 characters |
| **Application** | Yes | Cannot be changed later |
| **Permissions** | Yes, at least one | The task types this key can call, such as LLM or ASR |
| **Budget Allocation** | Yes | A percentage of the application's budget, above 0%. Active keys of one application cannot exceed 100% together |
| **Expiry (Days)** | Yes | 1-365 |

> [!IMPORTANT]
> The full key is shown only once. If you lose it, [rotate](rotate-an-api-key.md) it to get a new one.

> [!NOTE]
> Permissions are set by task type, not by service. A key with LLM permission can call every published LLM service in the institution's tier.

---

← [API Key Management](README.md) &nbsp;|&nbsp; [Edit an API key](edit-an-api-key.md) →
