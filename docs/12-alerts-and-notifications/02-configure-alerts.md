[Home](../../README.md) › [Alerts & Notifications](README.md) › Configure alerts and notifications

# Configure alerts and notifications

The Adopter Admin sets who receives each notification and alert, and at which values alerts are sent. The settings apply to all institutions. Notifications and metering alerts are configured on the **Metering** tab, and monitoring alerts on the **Monitoring** tab.

| | |
|---|---|
| **Objective** | Set the scope and recipient of each notification and alert, and the threshold values of each alert. |
| **Role** | Adopter Admin |
| **Navigation** | **Govern > Alerts & Notifications** |
| **Prerequisites** | It is decided which items are mandatory for all institutions, which items the Adopter Admin receives, and the three threshold values of each alert. |

## Conditions

| Condition | If it is not met |
|---|---|
| To change the scope: the item is not **Key Rotated** | An error is shown. The scope of this item is always Global |
| To send a copy to the Adopter Admin: the scope of the item is **Global** | The **Recipient** checkbox is disabled |
| For an item with Institution scope: the institution is subscribed | The institution does not receive the item |
| For a monitoring alert: a recipient is selected | The alert is not sent. No recipient is selected by default |
| The three threshold values of an alert are different from each other. Metering alerts: whole percentages from 1 to 99. Error rates: greater than 0, up to 100%. Latency: greater than 0 seconds. Error rates and latency can have decimals | An error is shown, and the values cannot be applied |
| Email is configured for the deployment | No notification or alert is sent |

## Process flow

![Configure notifications and metering alerts. Select the Notifications Catalog or the Alerts Catalog, set the scope and the copy to the Adopter Admin, change the threshold values for alerts only, and submit. If an item changed from Global to Institution scope, submit again in the confirmation dialog.](../assets/flow-configure-metering-alerts.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

Use these steps for both notifications and metering alerts.

1. In the left navigation, under **Govern**, click **Alerts & Notifications**. On the **Metering** tab, select **Notifications Catalog** or **Alerts Catalog**. To find an item, use **Search by name** or the **Scope** filter.
2. Set the **Scope** of the item. Select **Global** to make it mandatory for every institution, or **Institution** to let each institution subscribe.
3. Under **Recipient**, select the checkbox to send a copy to the Adopter Admin. This is available only for items with Global scope.
4. **Alerts only:** To change the threshold values, click the **Edit thresholds** icon. Enter the three values, then click **Apply**.
5. Click **Submit**. The number on the button shows how many items were changed. If an item changed from Global to Institution scope, review the confirmation dialog and click **Submit** again.

To clear the changes instead of saving them, click **Discard changes**. Submit the changes of one catalog before you leave the page. Each catalog has its own **Submit** button.

## Screen reference

**Notifications Catalog**

![Alerts and Notifications, Metering tab, Notifications Catalog. Each notification has a scope, a checkbox that sends a copy to the Adopter Admin, and a delivery channel.](../assets/screen-alerts-notifications.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Catalog tabs | Switch between **Notifications Catalog** and **Alerts Catalog** |
| 2 | **Scope** | **Global**: mandatory for every institution. **Institution**: received only by institutions that subscribe |
| 3 | **Recipient** | Sends a copy to the Adopter Admin. Disabled for Institution scope |
| 4 | **Delivery Channel** | Email. Cannot be changed |

**Alerts Catalog**

![Alerts and Notifications, Metering tab, Alerts Catalog. Each alert has a scope, a recipient option, three threshold values and a delivery channel.](../assets/screen-alerts-metering.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Catalog tabs | Switch between **Notifications Catalog** and **Alerts Catalog** |
| 2 | **Scope** | The same as for notifications |
| 3 | **Recipient** | The same as for notifications |
| 4 | **Threshold Values** | The three values at which the alert is sent. Click the **Edit thresholds** icon to change them |

## Configure monitoring alerts

![Configure service performance alerts: change the threshold values if required, select recipients and submit. A recipient is required for an alert to be sent.](../assets/flow-configure-monitoring-alerts.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

1. Select the **Monitoring** tab. To find an alert, use **Search by name**.
2. To change the threshold values of an alert, click the **Edit thresholds** icon. Enter the three values, then click **Apply**.
3. Under **Recipient**, select **Adopter Admin**, **Moderator** or both. Every active user with a selected role receives the alert.
4. Click **Submit**.

![Alerts and Notifications, Monitoring tab. Each service performance alert has recipients and three threshold values.](../assets/screen-alerts-monitoring.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Recipient** | Adopter Admin, Moderator or both. **None** is shown until a recipient is selected |
| 2 | **Threshold Values** | The three values at which the alert is sent. Percentage for error rates, seconds for latency |

## Effect of a scope change

| Change | Effect |
|---|---|
| **Global to Institution** | Every institution is unsubscribed and must subscribe again to receive the item. The copy to the Adopter Admin is turned off. The additional recipients of each institution are saved |
| **Institution to Global** | Every institution receives the item, including institutions that were not subscribed. The copy to the Adopter Admin becomes available |

## Key points

- The Institution Admins of an institution always receive its Global items. The **Recipient** checkbox only adds a copy for the Adopter Admin.
- Each alert has three thresholds. Only their values can be changed. Thresholds cannot be added, removed or turned off.
- **Grace Period Ending** and **API Key Expiring** are sent automatically and are not listed on this page.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An institution does not receive a notification or metering alert | Check its scope. For Institution scope, the Institution Admin must [subscribe](03-subscribe.md). Also confirm that email is configured for the deployment |
| The Adopter Admin does not receive a copy | Select the checkbox under **Recipient** and click **Submit**. The checkbox is available only for Global scope |
| A monitoring alert is not received | Select a recipient on the **Monitoring** tab |
| An error is shown for a threshold value | The value is a duplicate, or outside the range listed under [Conditions](#conditions) |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The settings are saved and apply to all institutions from the next email. |
| **Related task** | Continue to [Subscribe to alerts and notifications](03-subscribe.md) for the tasks of the Institution Admin, or to [Email delivery rules](04-delivery.md). |

---

← [Alert and notification catalogue](01-alert-catalogue.md) &nbsp;|&nbsp; [Subscribe to alerts and notifications](03-subscribe.md) →
