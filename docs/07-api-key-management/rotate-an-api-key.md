[Home](../../README.md) › [API Key Management](README.md) › Rotate an API key

# Rotate an API key

Rotating replaces a key with a new one. The old key keeps working for a grace period, so the application can switch without downtime.

Rotate keys on a regular schedule, or if you think one has been exposed.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys**, then the rotate icon |

## Flow

```mermaid
flowchart TB
  S([Select an active key]) --> P{Is an earlier rotation<br/>still in its grace period?}
  P -->|Yes| P1[Wait until it ends,<br/>or revoke the old key]:::warn
  P -->|No| A[Choose a grace period]
  A --> B[Click Rotate API Key]
  B --> C[New key shown once.<br/>Copy and store it securely]
  C --> D[Both keys work]:::ok
  D --> E[Update the application<br/>to use the new key]
  E --> F{Need more time,<br/>or finished early?}
  F -->|More time| G[Extend grace period]
  G --> E
  F -->|Finished early| H[Revoke old key]
  F -->|Neither| I[Grace period ends]
  H --> J[Old key stops.<br/>New key keeps working]:::ok
  I --> J
  class S start
  class A,B,C,E,G,H,I step
  class P,F ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Grace period

| | |
|---|---|
| **Options** | 1, 3, 7 or 14 days |
| **Limit** | Cannot run past the key's own expiry date |
| **To extend** | 24 hours, 48 hours, 7 days or a custom time |
| **Reminders** | Institution Admins get an email 10, 5 and 1 days before the old key stops |

## What stays the same

The new key keeps the same application, budget, permissions and expiry date.

> [!IMPORTANT]
> Two actions sound alike. **Revoke old key** stops only the old key. **Revoke API key** stops both the old and the new key.

---

← [Edit an API key](edit-an-api-key.md) &nbsp;|&nbsp; [Revoke an API key](revoke-an-api-key.md) →
