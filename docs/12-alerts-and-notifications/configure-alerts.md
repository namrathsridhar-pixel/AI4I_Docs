[Home](../../README.md) › [Alerts & Notifications](README.md) › Configure alerts and notifications

# Configure alerts and notifications

Define the scope, threshold values and recipients of each alert and notification. The settings apply to all institutions. Metering and monitoring are configured on separate tabs.

| | |
|---|---|
| **Objective** | Define at what threshold values alerts are sent, and who receives each alert and notification. |
| **Role** | Admin |
| **Navigation** | **Govern > Alerts & Notifications** |
| **Prerequisites** | The three threshold values of each alert are decided, for example 70%, 80% and 90% of a budget. |

## Conditions

| Condition | If it is not met |
|---|---|
| For a monitoring alert: a recipient is selected | The alert is not sent. No recipient is selected by default |
| For an item with Institution scope: the institution is subscribed | The institution does not receive the item |
| The three threshold values of an alert are different from each other. Metering alerts: whole percentages from 1 to 99. Error rates: greater than 0, up to 100%. Latency: greater than 0 seconds. Error rates and latency can have decimals | An error is shown, and the values are not applied |
| Email is configured for the deployment | No alert or notification is sent |

## Process flow

![Configure notifications and usage alerts: set the scope, change the threshold values if required, select whether the Admin receives a copy, and submit. If an item changed to Institution scope, submit again in the confirmation dialog.](../assets/flow-configure-metering-alerts.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open **Alerts & Notifications** and select the **Metering** tab. Select **Notifications Catalog** or **Alerts Catalog**.
2. Set the **Scope** to **Global** or **Institution** for each item whose scope can be changed. To find an item, use **Search by name** or the **Scope** filter.
3. To change the threshold values of an alert, click the **Edit thresholds** icon. Enter the new values, then click **Apply**.
4. Under **Recipient**, select **Admin** to receive a copy. This option applies to items with Global scope.
5. Click **Submit**. The number shows how many items were changed. If an item changed to Institution scope, review the confirmation dialog and click **Submit** again. To clear the changes instead of saving them, click **Discard changes**.

## Field reference

![Alerts and Notifications, Metering tab, Alerts Catalog. Each alert has a scope, a recipient option, three threshold values and a delivery channel.](../assets/screen-alerts-metering.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Catalog tabs | Switch between notifications and alerts |
| 2 | **Scope** | **Global**: all Institution Admins. **Institution**: subscribed institutions only |
| 3 | **Recipient** | Sends a copy to the Admin |
| 4 | **Threshold Values** | The three values at which the alert is sent. Whole percentages from 1 to 99, each different |

## Monitoring alerts

![Configure service performance alerts: change the threshold values if required, select recipients and submit. A recipient is required for an alert to be sent.](../assets/flow-configure-monitoring-alerts.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

1. Select the **Monitoring** tab.
2. To change the threshold values of an alert, click the **Edit thresholds** icon. Enter the new values, then click **Apply**.
3. Select the recipients of each alert: Admin, Moderator or both.
4. Click **Submit**.

![Alerts and Notifications, Monitoring tab. Each service performance alert has recipients and three threshold values.](../assets/screen-alerts-monitoring.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Recipient** | No recipient is selected by default |
| 2 | **Threshold Values** | The three values at which the alert is sent. Percentage for error rates, seconds for latency |

## Key points

- Each alert has three thresholds. Only their values can be changed. Thresholds cannot be added, removed or turned off.
- Changing an item from Global to Institution scope unsubscribes all institutions. Each institution must subscribe again.
- The scope of **Key Rotated** is fixed. **Grace Period Ending** and **API Key Expiring** are sent automatically and are not listed on this page.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Alerts are not received | For a monitoring alert, confirm that a recipient is selected. For an item with Institution scope, confirm that the institution is subscribed. Also confirm that email is configured for the deployment |
| An error is shown for a threshold value | The value is a duplicate, or outside the range listed under [Conditions](#conditions) |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The selected recipients are notified by email when an event occurs or a threshold is reached. |
| **Next** | Continue to [Email delivery rules](delivery.md). |

---

← [Alert and notification catalogue](alert-catalogue.md) &nbsp;|&nbsp; [Subscribe to notifications](subscribe.md) →
