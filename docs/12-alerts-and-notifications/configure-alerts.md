[Home](../../README.md) › [Alerts & Notifications](README.md) › Configure

# Configure

Choose which alerts are sent, at what level and to whom. Metering and monitoring each have their own tab.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Govern > Alerts & Notifications** |
| **Before you start** | You know which levels matter, for example 80% and 90% of a budget |
| **Result** | The right people get an email at the right time |

## Flow

![Configure notifications and usage alerts: set the scope, turn thresholds on, choose whether you get a copy, and submit.](../assets/flow-configure-metering-alerts.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open **Alerts & Notifications** and the **Metering** tab. Then choose **Notifications Catalog** or **Alerts Catalog**.
2. Set the **Scope** of each item: **Global** or **Institution**.
3. For alerts, turn on the thresholds you want and edit their values.
4. Tick **Adopter Admin** if you also want a copy. This is available for items with Global scope.
5. Click **Submit**.

## Fields

![Alerts and Notifications, Metering tab, Alerts Catalog. Each alert has a scope, a recipient option, three threshold values and a delivery channel.](../assets/screen-alerts-metering.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | Catalog | Switches between notifications and alerts |
| 2 | **Scope** | **Global** reaches every Institution Admin. **Institution** reaches only those who subscribe |
| 3 | **Recipient** | Sends a copy to the Adopter Admin |
| 4 | **Threshold Values** | Three levels for each alert. Each one is on or off. Whole percentages from 1 to 99, with no duplicates |

## Monitoring alerts

![Configure service performance alerts: turn on thresholds, choose recipients and submit. Both are needed for an alert to be sent.](../assets/flow-configure-monitoring-alerts.svg)

*Each column shows who acts. The blue numbers match the steps below.*

1. Open the **Monitoring** tab.
2. Turn on the thresholds you want and edit their values.
3. Choose who receives each alert: Adopter Admin, Moderator or both.
4. Click **Submit**.

![Alerts and Notifications, Monitoring tab. Each service performance alert has recipients and three threshold values.](../assets/screen-alerts-monitoring.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | **Recipient** | Nobody is selected at first |
| 2 | **Threshold Values** | A percentage for error rates, or seconds for latency |

## Good to know

- Each alert has three thresholds. You can change them, but not add more.
- When you move an item from Global to Institution, every institution is unsubscribed and must opt in again.
- **Key Rotated** is always Global. **Grace Period Ending** and **API Key Expiring** are sent automatically and are not listed here.

## If something goes wrong

| What you see | What to do |
|---|---|
| No alerts arrive | Check that at least one threshold is on. For monitoring alerts, check that a recipient is selected too |
| A value is refused | It is a duplicate or outside the allowed range |

## Next

See [How emails are sent](delivery.md) to understand when an alert is repeated.

---

← [Alert and notification catalogue](alert-catalogue.md) &nbsp;|&nbsp; [Subscribe](subscribe.md) →
