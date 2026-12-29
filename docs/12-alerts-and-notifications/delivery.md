[Home](../../README.md) › [Alerts & Notifications](README.md) › How emails are sent

# How emails are sent

Before it sends an email, AI4I Orchestrate checks three things: whether something happened, whether you were already told, and who should know.

![How emails are sent: when an event happens or a threshold is reached, AI4I Orchestrate checks that it has not been sent already, finds the recipients and sends the email.](../assets/flow-how-emails-are-sent.svg)

*Each column shows who acts.*

## When an alert is sent again

| Alert | Sent once for each threshold, until |
|---|---|
| **Quota** | The quota starts again on the 1st of the month |
| **Budget** | The budget or its dates change |
| **Monitoring** | A higher threshold is reached, or the value recovers and goes over the level again at least 30 minutes later |

## How monitoring alerts are checked

| Setting | Value |
|---|---|
| How often | Every minute, for each service |
| Period | The last 5 minutes of requests |
| Smallest number of requests | 20 in that period |

These values can be different in your deployment.

## Good to know

- Email is the only way messages are sent.
- People whose account or institution is suspended or deactivated do not receive emails.

## Next

Go back to [Alerts & Notifications](README.md).

---

← [Subscribe](subscribe.md) &nbsp;|&nbsp; [Logs Dashboard](../13-logs-dashboard/README.md) →
