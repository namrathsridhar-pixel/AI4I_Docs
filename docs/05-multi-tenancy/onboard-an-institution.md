[Home](../../README.md) › [Multi Tenancy](README.md) › Onboard an institution

# Onboard an institution

| | |
|---|---|
| **Who** | Adopter Admin, then the institution's contact |
| **Where** | **Manage > Institutions > Create Institution** |
| **Before you start** | The organisation's name, and its contact's name and email address |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A[Adopter Admin clicks<br/>Create Institution]
  A --> B[Adopter Admin enters the<br/>organisation and contact]
  B --> C{Valid?}
  C -->|No| D[Errors shown]:::bad
  D --> B
  C -->|Yes| E[Institution created as<br/>Pending Activation]:::mute
  E --> F[Contact receives the<br/>password email]
  F --> G{Link still valid?}
  G -->|No| H[A new link is sent.<br/>The old one stops working]:::warn
  H --> F
  G -->|Yes| I[Contact sets a password]
  I --> J[Institution and contact<br/>are Active]:::ok
  J --> K([Next: assign a tier<br/>and budget])
  class S,K start
  class A,B,F,I step
  class C,G ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Steps

1. Click **Create Institution**.
2. Enter the details below and click **Create Institution**.
3. The contact receives an email with a **Set Your Password** link.
4. The contact opens the link and sets a password.
5. The institution becomes **Active**, and the contact can sign in as its Institution Admin.

| Field | Required | Rule |
|---|---|---|
| **Organisation** | Yes | 2-100 characters. Must be unique |
| **Contact Name** | Yes | 2-80 characters. Becomes the first Institution Admin |
| **Email** | Yes | Must not belong to any existing user on the platform |
| **Phone Number** | No | - |
| **Terms and Privacy Policy** | Yes | Must be accepted |

## The password link

- It is valid for **48 hours** by default and works once.
- If it expires, the Adopter Admin uses **Resend Verification Email**, or the contact uses **Resend setup link** on the expired page.
- Sending a new link cancels the old one.
- If the email address was wrong, use **Correct email** while the institution is still pending. The new address gets a new link.

## Next

[Assign a tier and budget](assign-tier-and-budget.md). Until then, the institution cannot create API keys.

---

← [Multi Tenancy](README.md) &nbsp;|&nbsp; [View and edit institutions](view-and-edit-institutions.md) →
