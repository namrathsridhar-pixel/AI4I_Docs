[Home](../../README.md) › [Alerts & Notifications](README.md) › Alert and notification catalogue

# Alert and notification catalogue

The catalogue lists every notification and alert that AI4I Orchestrate sends, for all institutions. The entries are predefined. Entries cannot be added or removed.

| | |
|---|---|
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Govern > Alerts & Notifications** |

## Notifications

| Notification | Sent when | Default scope | Scope can be changed |
|---|---|---|---|
| **Tier Assigned** | An institution is assigned its first tier | Institution | Yes |
| **Tier Reassigned** | An institution is moved to a different tier | Global | Yes |
| **Budget Assigned** | An institution is assigned its first budget | Institution | Yes |
| **Budget Revised** | The budget amount of an institution changes | Global | Yes |
| **Quota Limit Updated** | The quota of the institution's tier changes | Global | Yes |
| **Quota Exhausted** | 100% of a monthly quota is used, and new requests for that task type are blocked | Global | Yes |
| **Budget Exhausted** | 100% of the budget is spent, and new requests are blocked | Global | Yes |
| **Key Rotated** | An API key of the institution is rotated | Global | No |
| **Grace Period Ending** | 10, 5 and 1 days before the old key stops after a rotation | Global | No |
| **API Key Expiring** | 10, 5 and 1 days before an API key expires | Global | No |

**Grace Period Ending** and **API Key Expiring** are always sent. They are listed for the Institution Admin, but not for the Adopter Admin, because they have no settings to change.

## Metering alerts

| Alert | Sent when | Default threshold values | Default scope | Scope can be changed |
|---|---|---|---|---|
| **Quota Threshold** | The usage of a task type reaches a percentage of its monthly quota | 70%, 80%, 90% | Global | Yes |
| **Budget Threshold** | The spend of the institution reaches a percentage of its budget | 70%, 80%, 90% | Global | Yes |

## Monitoring alerts

Monitoring alerts are checked for each service and concern the whole platform. They have no scope, and institutions do not receive them.

| Alert | Default threshold values | Measured value |
|---|---|---|
| **4xx Error Rate** | 1%, 5%, 10% | Requests that failed because of an error in the request |
| **5xx Error Rate** | 1%, 5%, 10% | Requests that failed because of a platform or model error |
| **P50 Latency** | 1s, 2s, 5s | Response time within which 50% of requests are completed |
| **P95 Latency** | 2s, 5s, 10s | Response time within which 95% of requests are completed |
| **P99 Latency** | 5s, 10s, 20s | Response time within which 99% of requests are completed |

## Scope definitions

The scope applies to notifications and metering alerts in the same way. It defines whether an institution can choose to receive an item.

| Scope | For the institution | Copy to the Adopter Admin |
|---|---|---|
| **Global** | Mandatory. Every institution receives the item about its own events and cannot unsubscribe | Available. Not selected by default |
| **Institution** | Optional. An institution receives the item only if its Institution Admin subscribes. New institutions are not subscribed | Not available |

## Key points

Account emails, such as activation and password reset links, are not part of this catalogue.

## Related task

[Configure alerts and notifications](02-configure-alerts.md) as Adopter Admin, or [subscribe to alerts and notifications](03-subscribe.md) as Institution Admin.

---

← [Alerts & Notifications](README.md) &nbsp;|&nbsp; [Configure alerts and notifications](02-configure-alerts.md) →
