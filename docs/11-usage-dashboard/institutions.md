[Home](../../README.md) › [Usage Dashboard](README.md) › Institutions

# Institutions

The **Institution** tab reports request volume and success rate across all institutions. For one institution, it also reports fallback requests and the monthly quota usage of each task type. An Institution Admin sees only their own institution.

| | |
|---|---|
| **Objective** | Review request activity across institutions, or for one institution. |
| **Role** | Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Institution** tab |
| **Prerequisites** | Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Use the date range to set the period: **Today**, **Yesterday**, **Last 7 Days**, **Last 30 Days** or **Custom Range**.
2. Click the **Institution** tab to review **Total Requests**, **Successful Requests**, **Failed Requests** and **Average Requests per Second**.
3. **Admin and Usage Viewer:** In **Usage Concentration**, review the institutions ranked by request volume. This shows which institutions account for the most usage. Switch between **Top 10** and **Top 25** to change how many are shown. To review a single institution, select it in the **Institution** filter.
4. **Institution Admin:** Review **Fallback Requests** and their result, then the use of each quota in **Monthly Quota Utilisation**. Only the data of your own institution is shown.

## Adopter view

![The Institution tab in the Adopter view: total, successful and failed requests, average requests per second, and Usage Concentration ranking institutions by requests.](../assets/screen-usage-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Request metrics | Total, successful and failed requests, and average requests per second |
| 2 | **Usage Concentration** | The 10 or 25 institutions with the highest request volume |

**Request Volume & Health** shows successful and failed requests over the selected period. To review one institution, select it in the **Institution** filter.

## Institution view

![The Usage Dashboard for an Institution Admin: total, successful, failed and fallback requests, average requests per second, and monthly quota use for each task type.](../assets/screen-usage-my-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Fallback metrics | Requests routed to a [fallback service](../06-applications/service-fallback.md), and their result |
| 2 | **Monthly Quota Utilisation** | Quota used in the current month for each task type |

**Quota status**

| Status | Quota used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% |

## Key points

- In the institution view, this tab can be labelled **Overview**.
- Fallback requests are included in the total number of requests.
- Quota utilisation always refers to the current calendar month. The selected date range does not affect it.

## Outcome and next step

| | |
|---|---|
| **Outcome** | The request volume, success rate and quota usage of institutions can be reviewed. |
| **Next** | Continue to the [Model](model.md) report. |

---

← [Key metrics](key-metrics.md) &nbsp;|&nbsp; [Model](model.md) →
