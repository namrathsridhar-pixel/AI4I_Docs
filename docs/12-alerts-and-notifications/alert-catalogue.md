[Home](../../README.md) › [Alerts & Notifications](README.md) › Alert and notification catalogue

# Alert and notification catalogue

The catalogue lists every alert and notification that the platform sends, for all institutions. The entries are predefined. Scope, threshold values and recipients are configurable.

| | |
|---|---|
| **Role** | Admin, Institution Admin |
| **Navigation** | **Govern > Alerts & Notifications** |

## Notifications

| Notification | Trigger | Default scope |
|---|---|---|
| **Tier Assigned** | An institution is assigned its first tier | Institution |
| **Tier Reassigned** | An institution is assigned a different tier | Global |
| **Budget Assigned** | An institution is assigned its first budget | Institution |
| **Budget Revised** | The budget of an institution changes | Global |
| **Quota Limit Updated** | The quota of a tier changes. The email states the effective date | Global |
| **Quota Exhausted** | 100% of a monthly quota is used | Global |
| **Budget Exhausted** | 100% of a budget is used | Global |
| **Key Rotated** | An API key is rotated | Global (fixed) |
| **Grace Period Ending** | 10, 5 and 1 days before the old key stops after a rotation | Global (fixed) |
| **API Key Expiring** | 10, 5 and 1 days before an API key expires | Global (fixed) |

## Metering alerts

| Alert | Default thresholds | Basis |
|---|---|---|
| **Quota Threshold** | 70%, 80%, 90% | Monthly quota of a task type |
| **Budget Threshold** | 70%, 80%, 90% | Budget of the institution |

## Monitoring alerts

| Alert | Default thresholds | Metric |
|---|---|---|
| **4xx Error Rate** | 1%, 5%, 10% | Requests that failed because of an error in the request |
| **5xx Error Rate** | 1%, 5%, 10% | Requests failed because of a platform or model error |
| **P50 Latency** | 1s, 2s, 5s | Response time within which 50% of requests are completed |
| **P95 Latency** | 2s, 5s, 10s | Response time within which 95% of requests are completed |
| **P99 Latency** | 5s, 10s, 20s | Response time within which 99% of requests are completed |

## Scope definitions

| Scope | Recipients |
|---|---|
| **Global** | The Institution Admins of the institution that the event concerns. The subscription is mandatory for every institution |
| **Institution** | The Institution Admins of the institution that the event concerns, if the institution is subscribed |

An institution receives only its own alerts and notifications. Monitoring alerts have no scope. They are sent to the selected recipients: Admin, Moderator or both.

## Key points

Account emails, such as activation and password reset links, are not part of this catalogue.

## Next step

[Configure alerts and notifications](configure-alerts.md), or [subscribe to notifications](subscribe.md).

---

← [Alerts & Notifications](README.md) &nbsp;|&nbsp; [Configure alerts and notifications](configure-alerts.md) →
