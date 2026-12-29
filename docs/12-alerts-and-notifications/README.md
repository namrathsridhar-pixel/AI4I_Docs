[Home](../../README.md) › Alerts & Notifications

# Alerts & Notifications

AI4I Orchestrate sends emails about events and limits. **Notifications** report an event, such as a new tier, a changed budget or a rotated API key. **Alerts** report that a value has reached a threshold, such as 80% of a budget or a high error rate. The Adopter Admin configures both for all institutions. Each Institution Admin manages both for their own institution.

| | |
|---|---|
| **Role** | Adopter Admin: configure for all institutions. Institution Admin: subscribe and add recipients for their own institution |
| **Navigation** | **Govern > Alerts & Notifications** |

## Categories

| Category | Sent when | Example | Recipients |
|---|---|---|---|
| **Notification** | An event occurs in an institution | A tier is assigned | The institution, and the Adopter Admin if selected |
| **Metering alert** | The usage of an institution reaches a percentage of its quota or budget | 80% of the budget is spent | The institution, and the Adopter Admin if selected |
| **Monitoring alert** | The error rate or latency of a service reaches a threshold | The error rate reaches 5% | The Adopter Admin, the Moderators or both |

## Available settings

| Setting | Notifications | Metering alerts | Monitoring alerts |
|---|---|---|---|
| **Scope**: Global or Institution | Yes | Yes | - |
| **Recipient** | Copy to the Adopter Admin | Copy to the Adopter Admin | Adopter Admin, Moderator or both |
| **Threshold Values** | - | Three percentages | Three percentages or durations |
| **Subscription** by the institution | Yes, for Institution scope | Yes, for Institution scope | - |
| **Additional recipients** in the institution | Yes | Yes | - |
| **Delivery Channel** | Email | Email | Email |

## In this section

| Page | Purpose |
|---|---|
| [Alert and notification catalogue](01-alert-catalogue.md) | Review every notification and alert, when it is sent, and its default settings |
| [Configure alerts and notifications](02-configure-alerts.md) | Adopter Admin: set the scope, recipients and threshold values for all institutions |
| [Subscribe to alerts and notifications](03-subscribe.md) | Institution Admin: manage the subscriptions and recipients of one institution |
| [Email delivery rules](04-delivery.md) | Understand who receives an email, and when it is sent again |

## Key points

- An institution receives only its own notifications and alerts.
- Each alert has three predefined thresholds. The Adopter Admin can change the value of each threshold. Thresholds cannot be added, removed or turned off.

---

← [Applications](../11-usage-dashboard/05-applications.md) &nbsp;|&nbsp; [Alert and notification catalogue](01-alert-catalogue.md) →
