[Home](../../README.md) › [Alerts & Notifications](README.md) › Configure alerts and notifications

# Configure alerts and notifications

Define the scope, thresholds and recipients of each alert and notification. Metering and monitoring are configured on separate tabs.

| | |
|---|---|
| **Objective** | Define which alerts and notifications are sent, at what threshold and to whom. |
| **Role** | Adopter Admin |
| **Navigation** | **Govern > Alerts & Notifications** |
| **Prerequisites** | The required thresholds are decided, for example 80% and 90% of a budget. |

## Conditions

| Condition | If it is not met |
|---|---|
| For an alert with configurable thresholds: at least one threshold is enabled | The alert is never sent. All configurable thresholds are disabled by default |
| For a monitoring alert: a recipient is selected | The alert is never sent. No recipient is selected by default |
| Threshold values are unique, and between 1 and 99 for metering alerts | An error is shown, and the values are not applied |
| Email is configured for the deployment | No alert or notification is sent |

## Process flow

![Configure notifications and usage alerts: set the scope, enable thresholds, select whether the Adopter Admin receives a copy, and submit.](../assets/flow-configure-metering-alerts.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open **Alerts & Notifications** and select the **Metering** tab. Select **Notifications Catalog** or **Alerts Catalog**.
2. Set the **Scope** of each item to **Global** or **Institution**.
3. For an alert, click the **Edit thresholds** icon. Enable the required thresholds, set their values, then click **Apply**.
4. Under **Recipient**, select **Adopter Admin** to receive a copy. This option applies to items with Global scope.
5. Click **Submit**. If an item changed to Institution scope, click **Submit** again in the confirmation dialog.

## Field reference

![Alerts and Notifications, Metering tab, Alerts Catalog. Each alert has a scope, a recipient option, three threshold values and a delivery channel.](../assets/screen-alerts-metering.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Catalog tabs | Switch between notifications and alerts |
| 2 | **Scope** | **Global**: all Institution Admins. **Institution**: subscribed institutions only |
| 3 | **Recipient** | Sends a copy to the Adopter Admin |
| 4 | **Threshold Values** | Three thresholds for each alert, enabled or disabled separately. Unique whole percentages from 1 to 99 |

## Monitoring alerts

![Configure service performance alerts: enable thresholds, select recipients and submit. Both are required for an alert to be sent.](../assets/flow-configure-monitoring-alerts.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

1. Select the **Monitoring** tab.
2. Click the **Edit thresholds** icon of an alert. Enable the required thresholds, set their values, then click **Apply**.
3. Select the recipients of each alert: Adopter Admin, Moderator or both.
4. Click **Submit**.

![Alerts and Notifications, Monitoring tab. Each service performance alert has recipients and three threshold values.](../assets/screen-alerts-monitoring.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Recipient** | No recipient is selected by default |
| 2 | **Threshold Values** | Percentage for error rates, seconds for latency |

## Key points

- Each alert has three thresholds. Their values can be changed, but thresholds cannot be added.
- Changing an item from Global to Institution scope unsubscribes all institutions. Each institution must subscribe again.
- The scope of **Key Rotated** is fixed. **Grace Period Ending** and **API Key Expiring** are sent automatically and are not listed on this page.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Alerts are not received | Confirm that at least one threshold is enabled. For monitoring alerts, confirm that a recipient is also selected |
| An error is shown for a threshold value | The value is a duplicate or outside the allowed range |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The selected recipients are notified by email when an event occurs or a threshold is reached. |
| **Next** | Continue to [Email delivery rules](delivery.md). |

---

← [Alert and notification catalogue](alert-catalogue.md) &nbsp;|&nbsp; [Subscribe to notifications](subscribe.md) →
