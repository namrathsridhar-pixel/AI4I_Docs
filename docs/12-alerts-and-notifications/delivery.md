[Home](../../README.md) › [Alerts & Notifications](README.md) › How emails are sent

# How emails are sent

## Flow

```mermaid
flowchart TB
  S([Something changes,<br/>or usage is checked]) --> A{Event happened or<br/>threshold reached?}
  A -->|No| B([No email]):::mute
  A -->|Yes| C{Already sent for<br/>this threshold?}
  C -->|Yes| B2([No repeat email]):::mute
  C -->|No| D[Find the recipients from<br/>scope and subscriptions]
  D --> E{Anyone to send to?}
  E -->|No| B3([No email]):::mute
  E -->|Yes| F[Email sent using the<br/>standard template]:::ok
  class S start
  class D step
  class A,C,E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## When an alert can be sent again

| Alert | Sent once per threshold, until |
|---|---|
| **Quota** | The quota resets on the 1st of the month |
| **Budget** | The budget or its dates change |
| **Monitoring** | A higher threshold is crossed, or the value recovers and then crosses again at least 30 minutes later |

## How monitoring alerts are checked

- Every minute, for each service separately.
- Over the last 5 minutes of requests.
- Only when the service had at least 20 requests in that time.

These are default settings and can be changed for your deployment.

> [!NOTE]
> People whose account or institution is suspended or deactivated do not receive emails.

---

← [Subscribe](subscribe.md) &nbsp;|&nbsp; [Logs Dashboard](../13-logs-dashboard/README.md) →
