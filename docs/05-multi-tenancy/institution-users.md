[Home](../../README.md) › [Multi Tenancy](README.md) › Institution users

# Institution users

| | |
|---|---|
| **Who** | Institution Admin for their own institution. Adopter Admin for any |
| **Where** | Open the institution, then the **Users** tab |
| **Before you start** | The institution is Active |

## Add a user

```mermaid
flowchart TB
  S([Start]) --> A[Click Add User]
  A --> B[Enter email, name<br/>and role]
  B --> C{Valid and<br/>new email?}
  C -->|No| D[Errors shown]:::bad
  D --> B
  C -->|Yes| E[User is<br/>Pending Activation]:::mute
  E --> F[User sets a password<br/>from the email]
  F --> G[User is Active]:::ok
  class S start
  class A,B,F step
  class C ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

| Field | Required | Rule |
|---|---|---|
| **Email** | Yes | Must not belong to any existing user on the platform. Cannot be changed later |
| **Full Name** | Yes | 2-80 characters |
| **Role** | Yes | User or Institution Admin |
| **Phone Number** | No | - |
| **Terms and Privacy Policy** | Yes | Must be accepted |

The password link lasts 48 hours by default. Use **Resend setup link** if it expires.

## Find and manage users

Search the list, or filter by status or role.

| Action | Effect |
|---|---|
| **Edit** | Change username, name, phone number or role |
| **Suspend** | The user cannot sign in |
| **Activate** | The user can sign in again |
| **Delete** | Permanent. The email address can be used again for a new user |

## User status transitions

```mermaid
flowchart LR
  N([Added]) --> P([Pending Activation]):::mute
  P -->|Sets a password| A([Active]):::ok
  A -->|Suspend| S([Suspended]):::warn
  S -->|Activate| A
  P -->|Delete| D([Deleted]):::bad
  A -->|Delete| D
  S -->|Delete| D
  class N start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Safeguards

- The last active Institution Admin cannot be deleted or given a lower role.
- Institution Admins cannot suspend themselves.
- The institution's main contact keeps the Institution Admin role until the contact is changed.
- Suspending a user does not stop any API key. Keys belong to applications, not to people.

---

← [Institution status](institution-status.md) &nbsp;|&nbsp; [Isolation](isolation.md) →
