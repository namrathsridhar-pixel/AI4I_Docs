[Home](../../README.md) › [Orchestrate Portal](README.md) › Authentication

# Authentication

## Flow

```mermaid
flowchart TB
  S([Open the portal]) --> A{Do you have<br/>an account?}
  A -->|No| B[Sign up]
  B --> C[Open the link in the<br/>verification email]
  C --> D{How do you<br/>sign in?}
  A -->|Yes| D
  A -->|Just looking| G[Sign in as Guest]
  D -->|Email and password| E{Correct, and account<br/>and institution active?}
  D -->|Google| E
  E -->|No| F[Sign-in refused]:::bad
  F --> D
  E -->|Yes| H{Your role?}
  G --> J
  H -->|Adopter Admin, Institution Admin,<br/>Usage Viewer| I([Usage Dashboard]):::ok
  H -->|Moderator, User| J([Home page with<br/>the available services]):::ok
  class S start
  class B,C,G step
  class A,D,E,H ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Sign up

Enter your full name, email and password, and accept the Terms of Service and Privacy Policy. Then open the link in the verification email. It is valid for 48 hours by default.

New accounts have the **User** role. An Institution Admin does not sign up: their account comes from [institution onboarding](../05-multi-tenancy/onboard-an-institution.md).

## Sign in

| Method | Notes |
|---|---|
| **Email and password** | For every account with a password |
| **Google** | If your deployment has it turned on. Uses your existing account when the email matches |
| **Guest** | One shared account with limited access: LLM, ASR, TTS and NMT by default, up to 10 requests for each service per hour |

## Sessions

- A session ends after a set time, not because of inactivity.
- Closing the browser ends the session.
- You can be signed in on more than one device.

## Sign out

Open the menu at the top right and click **Sign out**. This signs you out on all your devices.

---

← [Orchestrate Portal](README.md) &nbsp;|&nbsp; [Anonymous access](anonymous-access.md) →
