[Home](../../README.md) › [Alerts & Notifications](README.md) › Alert and notification catalogue

# Alert and notification catalogue

The list is fixed by the platform. Admins choose who gets each item and when, but do not create new ones.

## Notifications

| Notification | Sent when | Default scope |
|---|---|---|
| **Tier Assigned** | An institution gets its first tier | Institution |
| **Tier Reassigned** | An institution moves to another tier | Global |
| **Budget Assigned** | An institution gets its first budget | Institution |
| **Budget Revised** | An institution's budget changes | Global |
| **Quota Limit Updated** | A tier's quota is changed. The email gives the date it applies | Global |
| **Quota Exhausted** | A monthly quota is fully used | Global |
| **Budget Exhausted** | A budget is fully used | Global |
| **Key Rotated** | An API key is rotated | Always global |
| **Grace Period Ending** | 10, 5 and 1 days before an old key stops | Always global |
| **API Key Expiring** | 10, 5 and 1 days before a key expires | Always global |

## Metering alerts

| Alert | Default thresholds |
|---|---|
| **Quota Threshold** | 70%, 80%, 90% of a task type's monthly quota |
| **Budget Threshold** | 70%, 80%, 90% of the institution's budget |

## Monitoring alerts

| Alert | Default thresholds |
|---|---|
| **4xx Error Rate** | 1%, 5%, 10% |
| **5xx Error Rate** | 1%, 5%, 10% |
| **P50 Latency** | 1s, 2s, 5s |
| **P95 Latency** | 2s, 5s, 10s |
| **P99 Latency** | 5s, 10s, 20s |

<details>
<summary>What do these measures mean?</summary>

- **4xx errors** are requests refused because of a problem on the caller's side.
- **5xx errors** are failures on the platform or model side.
- **P50, P95 and P99 latency** are the times within which 50%, 95% and 99% of requests finish.

</details>

## Global or institution scope?

| Scope | Who receives it |
|---|---|
| **Global** | Every Institution Admin, automatically. They cannot opt out |
| **Institution** | Only institutions that choose to subscribe |

---

← [Alerts & Notifications](README.md) &nbsp;|&nbsp; [Configure](configure-alerts.md) →
