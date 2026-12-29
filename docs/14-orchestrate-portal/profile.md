[Home](../../README.md) › [Orchestrate Portal](README.md) › Profile

# Profile

Open the menu at the top right and click **Profile**.

| Action | Notes |
|---|---|
| **View** | Your username, name, email, phone number and timezone |
| **Edit** | Full name, phone number and timezone. Username and email cannot be changed |
| **Change password** | See [Password management](password-management.md) |
| **Delete account** | Removes your own account permanently |

## Delete your account

```mermaid
flowchart LR
  S([Delete Account]) --> A{Are you the only<br/>Institution Admin?}
  A -->|Yes| B[Make someone else<br/>an admin first]:::warn
  A -->|No| C[Read and tick each<br/>confirmation]
  C --> D[Account deleted]:::bad
  class S start
  class C step
  class A ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

- Adopter Admins and guests cannot delete their account here.
- The email address can be used again for a new account.

---

← [Password management](password-management.md) &nbsp;|&nbsp; [Playground](playground.md) →
