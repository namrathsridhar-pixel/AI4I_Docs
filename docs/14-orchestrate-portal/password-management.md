[Home](../../README.md) › [Orchestrate Portal](README.md) › Password management

# Password management

## Password rules

8-64 characters, with at least one uppercase letter, one lowercase letter, one number and one special character. No spaces.

## Forgot your password

```mermaid
flowchart TB
  S([Forgot Password]) --> A[Enter your email]
  A --> B[Open the link<br/>in the email]
  B --> C{Link valid?}
  C -->|No| D[Request a new link]:::warn
  D --> A
  C -->|Yes| E[Set a new password]
  E --> F([Sign in]):::ok
  class S start
  class A,B,E step
  class C ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

- The link is valid for 30 minutes and works once.
- For security, the portal shows the same message whether or not the email has an account.
- Setting a new password signs you out on all devices.

## Change your password

1. Open the menu at the top right and click **Profile**.
2. Open the **Change Password** tab.
3. Enter your current password and the new one, then confirm it.
4. Click **Update Password**.

The new password must be different from the current one. Your other sessions are signed out.

> [!NOTE]
> Accounts created with Google have no Orchestrate password, so there is nothing to reset or change here. The guest account's password cannot be changed.

---

← [Anonymous access](anonymous-access.md) &nbsp;|&nbsp; [Profile](profile.md) →
