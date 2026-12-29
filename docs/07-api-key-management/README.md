[Home](../../README.md) › API Key Management

# API Key Management

An API key lets one application call services. It identifies the application, limits what it can call and sets how much it can spend.

| | |
|---|---|
| **Who** | Institution Admin for their own institution. Adopter Admin for all |
| **Where** | **Manage > API Keys** |

## What do you want to do?

| Task | Page |
|---|---|
| Give an application access | [Create an API key](create-an-api-key.md) |
| Rename it, or change its permissions or budget | [Edit an API key](edit-an-api-key.md) |
| Replace a key without downtime | [Rotate an API key](rotate-an-api-key.md) |
| Stop a key for good | [Revoke an API key](revoke-an-api-key.md) |

## Key status

| Status | Meaning |
|---|---|
| **Active** | The key can send requests |
| **Inactive** | The key has expired, or its institution is suspended |
| **Revoked** | The key has been stopped permanently |

```mermaid
flowchart LR
  C([Create]) --> A([Active]):::ok
  A -->|Expires| I1([Inactive]):::mute
  A -->|Institution suspended| I2([Inactive]):::warn
  I2 -->|Institution activated| A
  A -->|Revoke, or institution<br/>deactivated| R([Revoked]):::bad
  class C start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Find a key

Search by key name, or filter by application, permission or status. Keys are shown with only their first and last four characters.

---

← [Service fallback](../06-applications/service-fallback.md) &nbsp;|&nbsp; [Create an API key](create-an-api-key.md) →
