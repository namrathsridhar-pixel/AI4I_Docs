[Home](../../README.md) › [Usage Dashboard](README.md) › Institutions

# Institutions

The **Institution** tab reports the number of requests, their success rate and the change over time (**Request Volume & Health**) across all institutions. An Institution Admin sees only their own institution, and also sees its fallback requests and the monthly quota usage of each task type.

| | |
|---|---|
| **Objective** | Review request activity across institutions, or for one institution. |
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | Adopter Admin and Usage Viewer: **Monitor > Usage > Institution** tab<br/>Institution Admin: **Monitor > Usage > Overview** tab |
| **Prerequisites** | Adopter Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Use the date range to set the period: **Today**, **Yesterday**, **Last 7 Days**, **Last 30 Days** or **Custom Range**.
2. Click the **Institution** tab (**Overview** for an Institution Admin) to review the total, successful and failed requests, and the average number of requests per second.
3. **Adopter Admin and Usage Viewer:** In **Usage Concentration**, review the institutions ranked by request volume. This shows which institutions account for the most usage. Switch between **Top 10** and **Top 25** to change how many are shown. To review a single institution, select it in the **Institution** filter. **Usage Concentration** is shown only for **All Institutions**.
4. **Institution Admin:** In **Request Outcomes**, click **How requests were served** to see how many requests were answered by the primary model and how many after a fallback.
5. In **Request Volume & Health**, review how many requests were successful and how many failed over the period. Point to a bar to see its exact numbers.
6. **Institution Admin:** Review the use of each quota in **Monthly Quota Utilisation**.

## Screen reference

### Adopter Admin and Usage Viewer

![The Institution tab in the Adopter view: total, successful and failed requests, average requests per second. Request Volume and Health shows successful and failed requests for each day. Usage Concentration ranks institutions by requests.](../assets/screen-usage-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Request metrics | Total, successful and failed requests, and average requests per second |
| 2 | **Usage Concentration** | The 10 or 25 institutions with the highest request volume, and the percentage of all requests that each one sends |
| 3 | **Request Volume & Health** | Successful and failed requests of all institutions over the selected period |

### Institution Admin

![The Overview tab for an Institution Admin: Request Activity, Request Outcomes with successful, failed and fallback requests, how requests were served, Request Volume and Health for each day, and monthly quota use for each task type.](../assets/screen-usage-my-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Request Activity** | Total requests, and average requests per second |
| 2 | **Request Outcomes** | Successful, failed and [fallback](../05-applications/03-service-fallback.md) requests, with their percentage of all requests |
| 3 | **How requests were served** | Successful and failed requests, divided into **Primary model** and **After fallback** |
| 4 | **Request Volume & Health** | Successful and failed requests of the institution over the selected period |
| 5 | **Monthly Quota Utilisation** | Quota, used amount and remaining amount of each task type in the current month |

## Request Volume & Health

The chart shows when requests were sent and how many of them failed. Each bar is the total number of requests in one interval: the green part is successful, and the red part is failed.

| Selected period | Each bar shows |
|---|---|
| One day | One hour |
| 2 to 31 days | One day |
| More than 31 days | One week |

| What the chart shows | What it can indicate | Next action |
|---|---|---|
| The red part grows while the total stays the same | A service has a problem | Review the failed requests in the [Logs Dashboard](../11-logs-dashboard/01-view-and-filter-logs.md) |
| The total rises quickly | Higher demand, or an application that sends repeated requests | Review the [Applications](05-applications.md) tab, and compare the usage with the quota |
| The total falls to zero | Requests are blocked before they reach a service, or an application has stopped | Check the budget, the quota and the status of the institution |

## Quota status

| Status | Quota used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% |
| **Not used yet** | No usage this month |

## Key points

- **Monthly Quota Utilisation** shows the current tier. If the tier changed during the month, select an earlier tier to see its usage. New requests count only against the current tier.
- In the institution view, a message at the top of the tab names each task type whose quota is nearing exhaustion or exhausted.
- Fallback requests are included in the total number of requests.
- Quota utilisation always refers to the current calendar month. The selected date range does not affect it.

## Outcome and related task

| | |
|---|---|
| **Outcome** | The request volume, success rate and quota usage of institutions can be reviewed. |
| **Related task** | Continue to the [Model](03-model.md) report. |

---

← [Key metrics](01-key-metrics.md) &nbsp;|&nbsp; [Model](03-model.md) →
