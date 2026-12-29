[Home](../../README.md) › [Alerts & Notifications](README.md) › Alert and notification catalogue

# Alert and notification catalogue

Every alert and notification the platform can send. The list is fixed. You choose who receives each one and when. Account emails, such as password links, are sent separately.

| | |
|---|---|
| **Who** | Adopter Admin, Institution Admin |
| **Where** | **Govern > Alerts & Notifications** |

## Notifications

| Notification | Sent when | Scope at first |
|---|---|---|
| **Tier Assigned** | An institution gets its first tier | Institution |
| **Tier Reassigned** | An institution moves to another tier | Global |
| **Budget Assigned** | An institution gets its first budget | Institution |
| **Budget Revised** | An institution's budget changes | Global |
| **Quota Limit Updated** | A tier's quota changes. The email gives the start date | Global |
| **Quota Exhausted** | A monthly quota is used up | Global |
| **Budget Exhausted** | A budget is used up | Global |
| **Key Rotated** | An API key is rotated | Always Global |
| **Grace Period Ending** | 10, 5 and 1 days before an old key stops | Always Global |
| **API Key Expiring** | 10, 5 and 1 days before a key expires | Always Global |

## Metering alerts

| Alert | Thresholds | Measured against |
|---|---|---|
| **Quota Threshold** | 70%, 80%, 90% | The monthly quota of a task type |
| **Budget Threshold** | 70%, 80%, 90% | The institution's budget |

## Monitoring alerts

| Alert | Thresholds | What it measures |
|---|---|---|
| **4xx Error Rate** | 1%, 5%, 10% | Requests refused because of a problem on the caller's side |
| **5xx Error Rate** | 1%, 5%, 10% | Requests that failed on the platform or model side |
| **P50 Latency** | 1s, 2s, 5s | Half of all requests finish within this time |
| **P95 Latency** | 2s, 5s, 10s | 95% of requests finish within this time |
| **P99 Latency** | 5s, 10s, 20s | 99% of requests finish within this time |

## Scope

| Scope | Who receives it |
|---|---|
| **Global** | Every Institution Admin, automatically |
| **Institution** | Only institutions that subscribe |

## Good to know

The thresholds above are the starting values. The Adopter Admin can change them.

## Next

[Configure](configure-alerts.md) thresholds and recipients, or [subscribe](subscribe.md) your institution.

---

← [Alerts & Notifications](README.md) &nbsp;|&nbsp; [Configure](configure-alerts.md) →
