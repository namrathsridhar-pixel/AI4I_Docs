[Home](../../README.md) › [Alerts & Notifications](README.md) › Subscribe

# Subscribe

Institution Admins choose which optional messages their institution receives, and who else should get them.

| | |
|---|---|
| **Who** | Institution Admin |
| **Where** | **Govern > Alerts & Notifications** |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A[Find a notification or alert]
  A --> B{How is it marked?}
  B -->|Mandatory| C[Always received.<br/>Cannot be turned off]:::mute
  B -->|Subscribed or Unsubscribed| D{Do you want it?}
  D -->|No| E([No emails sent])
  D -->|Yes| F[Subscribe]
  C --> G[Add other people<br/>in your institution]
  F --> G
  G --> H[Click Submit]
  H --> I[Applies from the<br/>next email]:::ok
  class S,E start
  class A,F,G,H step
  class B,D ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Who receives it

- Every Institution Admin of your institution gets each mandatory or subscribed item.
- Use **Also Notify In Your Org** to add other active users of your institution.
- Alert thresholds are set by the Adopter Admin. You can see them but not change them.

Filter by **Mandatory**, **Subscribed** or **Unsubscribed** to review your choices.

---

← [Configure](configure-alerts.md) &nbsp;|&nbsp; [How emails are sent](delivery.md) →
