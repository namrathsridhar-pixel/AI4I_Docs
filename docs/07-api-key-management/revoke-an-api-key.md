[Home](../../README.md) › [API Key Management](README.md) › Revoke an API key

# Revoke an API key

Revoking stops a key immediately and permanently.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys**, then the revoke icon |

```mermaid
flowchart TB
  S([Select an active key]) --> A[Review the allocated,<br/>spent and unused budget]
  A --> B{Confirm?}
  B -->|No| C([Key stays Active])
  B -->|Yes| D[Key is Revoked]:::bad
  D --> E[Unused budget returns<br/>to the application]:::ok
  class S,C start
  class A step
  class B ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

- Requests with the key fail at once.
- A revoked key cannot be brought back. Create a new one if access is needed again.
- Revoking during a grace period stops both the old and the new key.
- Deactivating an institution revokes all of its keys automatically.

> [!TIP]
> If the application is still in use, [rotate](rotate-an-api-key.md) the key instead. Revoke only when access must end now.

---

← [Rotate an API key](rotate-an-api-key.md) &nbsp;|&nbsp; [RBAC](../08-rbac/README.md) →
