[Home](../../README.md) › [Alerts & Notifications](README.md) › Subscribe to alerts and notifications

# Subscribe to alerts and notifications

An Institution Admin manages which optional notifications **and** alerts their institution receives, and who else in the institution receives them. Both catalogs work in the same way.

| | |
|---|---|
| **Objective** | Subscribe to optional notifications and alerts, and add recipients to any of them. |
| **Role** | Institution Admin |
| **Navigation** | **Govern > Alerts & Notifications** |
| **Prerequisites** | Additional recipients are active users of the institution. |

## Conditions

| Condition | If it is not met |
|---|---|
| To subscribe or unsubscribe: the Adopter Admin set the item to Institution scope | The item is mandatory. It shows **Subscribed** and cannot be changed |
| To add recipients: the item is mandatory or subscribed | **Add people** is disabled |
| An additional recipient is an active user of the same institution | The user cannot be selected |

## Process flow

![Subscribe to notifications and alerts. Select the Notifications Catalog or the Alerts Catalog and find the item. If it is optional, subscribe. Add recipients if required, then submit.](../assets/flow-subscribe.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Govern**, click **Alerts & Notifications**. Select **Notifications Catalog** or **Alerts Catalog**. To find an item, use **Search by name** or the **Status** filter.
2. If the item is optional, click **Subscribe**, then click **Subscribe** in the confirmation dialog.
3. To add recipients, click **Add people** under **Also Notify In Your Org**, select the users, then click **Done**.
4. Click **Submit**. Repeat the steps in the other catalog if required.

## Screen reference

**Notifications Catalog**

![Alerts and Notifications for an Institution Admin, Notifications Catalog. Mandatory notifications show Subscribed. Optional notifications can be subscribed to. Recipients can be added to mandatory and subscribed notifications.](../assets/screen-subscribe-notifications.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Catalog tabs | Switch between **Notifications Catalog** and **Alerts Catalog** |
| 2 | **My emails** | **Subscribed** without an option to change: mandatory. **Subscribe**: optional and not subscribed |
| 3 | **Also Notify In Your Org** | Adds other active users of the institution as recipients |

**Alerts Catalog**

![Alerts and Notifications for an Institution Admin. Each item shows whether it is mandatory or subscribed, and lets the Institution Admin add recipients.](../assets/screen-alerts-subscribe.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **My emails** | The same as for notifications |
| 2 | **Also Notify In Your Org** | The same as for notifications |
| 3 | **Threshold Values** | The three values set by the Adopter Admin. The Institution Admin cannot change them |

## Change a subscription

| To | Do this |
|---|---|
| Unsubscribe from an optional item | Click **Subscribed**, click **Unsubscribe** in the confirmation dialog, then click **Submit**. The Institution Admins and the added recipients no longer receive the item |
| Change the added recipients | Click the number of recipients, for example **2 added**, change the selection, click **Done**, then click **Submit** |
| Review the current settings | Set the **Status** filter to **Mandatory**, **Subscribed** or **Unsubscribed** |

## Key points

- A subscription applies to the whole institution. Every active Institution Admin of the institution receives all mandatory and subscribed items, and does not need to be added.
- A new institution is not subscribed to any optional item.
- Added recipients are saved when the institution unsubscribes, and receive the item again after the next subscription.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An item cannot be unsubscribed | The item is mandatory for all institutions |
| **Add people** is disabled | The item is not subscribed. Subscribe to it first |
| A user is not listed as a recipient | The user is not active, or is an Institution Admin and already receives the item |
| An optional item is no longer received | The Adopter Admin changed its scope, which unsubscribes all institutions. Subscribe again |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The Institution Admins and the added recipients receive the mandatory and subscribed items by email. |
| **Related task** | Continue to [Email delivery rules](04-delivery.md). |

---

← [Configure alerts and notifications](02-configure-alerts.md) &nbsp;|&nbsp; [Email delivery rules](04-delivery.md) →
