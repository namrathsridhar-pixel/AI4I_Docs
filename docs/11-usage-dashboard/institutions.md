[Home](../../README.md) › [Usage Dashboard](README.md) › Institutions

# Institutions

The **Institution** tab reports the number of requests, their success rate and the change over time (**Request Volume & Health**) across all institutions. For one institution, it also reports fallback requests and the monthly quota usage of each task type. An Institution Admin sees only their own institution.

| | |
|---|---|
| **Objective** | Review request activity across institutions, or for one institution. |
| **Role** | Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Institution** tab |
| **Prerequisites** | Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Use the date range to set the period: **Today**, **Yesterday**, **Last 7 Days**, **Last 30 Days** or **Custom Range**.
2. Click the **Institution** tab to review **Total Requests**, **Successful Requests**, **Failed Requests** and **Average Requests per Second**.
3. In **Request Volume & Health**, review how many requests were successful and how many failed over the period. Point to a bar to see its exact numbers.
4. **Admin and Usage Viewer:** In **Usage Concentration**, review the institutions ranked by request volume. This shows which institutions account for the most usage. Switch between **Top 10** and **Top 25** to change how many are shown. To review a single institution, select it in the **Institution** filter.
5. **Institution Admin:** Review **Fallback Requests** and their result, then the use of each quota in **Monthly Quota Utilisation**. Only the data of your own institution is shown.

## Adopter view

![The Institution tab in the Adopter view: total, successful and failed requests, average requests per second. Request Volume and Health shows successful and failed requests for each day. Usage Concentration ranks institutions by requests.](../assets/screen-usage-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Request metrics | Total, successful and failed requests, and average requests per second |
| 2 | **Request Volume & Health** | Successful and failed requests of all institutions over the selected period |
| 3 | **Usage Concentration** | The 10 or 25 institutions with the highest request volume, and the percentage of all requests that each one sends |

## Institution view

![The Usage Dashboard for an Institution Admin: total, successful, failed and fallback requests, average requests per second. Request Volume and Health shows successful and failed requests for each day. Monthly quota use is shown for each task type.](../assets/screen-usage-my-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Fallback metrics | Requests routed to a [fallback service](../06-applications/service-fallback.md), and their result |
| 2 | **Request Volume & Health** | Successful and failed requests of the institution over the selected period |
| 3 | **Monthly Quota Utilisation** | Quota used in the current month for each task type |

## Request Volume & Health

The chart shows when requests were sent and how many of them failed. Each bar is the total number of requests in one interval: the green part is successful, and the red part is failed.

| Selected period | Each bar shows |
|---|---|
| One day | One hour |
| 2 to 31 days | One day |
| More than 31 days | One week |

| What the chart shows | What it can indicate | Next action |
|---|---|---|
| The red part grows while the total stays the same | A service has a problem | Review the failed requests in the [Logs Dashboard](../13-logs-dashboard/view-and-filter-logs.md) |
| The total rises quickly | Higher demand, or an application that sends repeated requests | Review the [Applications](applications.md) tab, and compare the usage with the quota |
| The total falls to zero | Requests are blocked before they reach a service, or an application has stopped | Check the budget, the quota and the status of the institution |

## Quota status

| Status | Quota used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% |

## Key points

- In the institution view, this tab can be labelled **Overview**.
- In the institution view, a message at the top of the tab names each task type whose quota is nearing exhaustion or exhausted.
- Fallback requests are included in the total number of requests.
- Quota utilisation always refers to the current calendar month. The selected date range does not affect it.

## Outcome and next step

| | |
|---|---|
| **Outcome** | The request volume, success rate and quota usage of institutions can be reviewed. |
| **Next** | Continue to the [Model](model.md) report. |

---

← [Key metrics](key-metrics.md) &nbsp;|&nbsp; [Model](model.md) →
