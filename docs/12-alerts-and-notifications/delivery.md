[Home](../../README.md) › [Alerts & Notifications](README.md) › Email delivery rules

# Email delivery rules

AI4I Orchestrate checks the events and thresholds of each institution and each service before it sends an email, so that the same alert is not sent twice.

![How emails are sent: when an event occurs or a threshold is reached, AI4I Orchestrate confirms that the alert has not already been sent, identifies the recipients and sends the email.](../assets/flow-how-emails-are-sent.svg)

*Each column identifies who performs the action.*

## Repeat conditions

An alert is sent once for each threshold. It is sent again only under the following conditions.

| Alert | Condition for a repeated alert |
|---|---|
| **Quota** | The quota resets on the first day of the month |
| **Budget** | The budget amount or its effective dates change |
| **Monitoring** | A higher threshold is reached, or the metric recovers and exceeds the threshold again after at least 30 minutes |

## How monitoring alerts are checked

| Parameter | Default value |
|---|---|
| Frequency | Every minute, for each service |
| Period | Last 5 minutes |
| Minimum number of requests in the period | 20 |

## Key points

- Email is the only delivery channel.
- Emails are not sent to users whose account or institution is suspended or deactivated.

## Next step

Return to [Alerts & Notifications](README.md).

---

← [Subscribe to notifications](subscribe.md) &nbsp;|&nbsp; [Logs Dashboard](../13-logs-dashboard/README.md) →
