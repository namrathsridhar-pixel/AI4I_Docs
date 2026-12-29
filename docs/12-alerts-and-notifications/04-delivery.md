[Home](../../README.md) › [Alerts & Notifications](README.md) › Email delivery rules

# Email delivery rules

Before AI4I Orchestrate sends an email, it checks who should receive it and whether the same email was already sent.

![How emails are sent: when an event occurs or a threshold is reached, AI4I Orchestrate confirms that the alert has not already been sent, identifies the recipients and sends the email.](../assets/flow-how-emails-are-sent.svg)

*Each column identifies who performs the action.*

## Who receives an email

| Item | Institution Admins of the institution | Added recipients of the institution | Adopter Admin | Moderator |
|---|---|---|---|---|
| **Notification or metering alert, Global scope** | Always | Yes | If selected under **Recipient** | - |
| **Notification or metering alert, Institution scope** | If the institution is subscribed | If the institution is subscribed | - | - |
| **Monitoring alert** | - | - | If selected under **Recipient** | If selected under **Recipient** |

The subject shows the name of the item and the institution, for example *Tier Assigned — Department of Agriculture* or *Quota Threshold at 80% — Department of Agriculture*.

## When an email is sent again

A notification is sent once for each event. An alert is sent once for each threshold, and is sent again only under the following conditions.

| Item | Sent again when |
|---|---|
| **Quota Threshold**, **Quota Exhausted** | The quota resets on the first day of the month, and the value is reached again |
| **Budget Threshold**, **Budget Exhausted** | The budget amount or its effective dates change, and the value is reached again |
| **Monitoring alerts** | A higher threshold is reached, or the value recovers and reaches the threshold again after at least 30 minutes |

## How monitoring alerts are checked

| Parameter | Default value |
|---|---|
| Frequency | Every minute, for each service |
| Period | Last 5 minutes |
| Minimum number of requests in the period | 20 |

## Key points

- Email is the only delivery channel.
- Emails are not sent to users whose account or institution is suspended or deactivated.

## Related task

Return to [Alerts & Notifications](README.md).

---

← [Subscribe to alerts and notifications](03-subscribe.md) &nbsp;|&nbsp; [Logs Dashboard](../13-logs-dashboard/README.md) →
