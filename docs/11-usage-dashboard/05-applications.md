[Home](../../README.md) › [Usage Dashboard](README.md) › Applications

# Applications

The **Applications** tab reports the activity, request health and fallback usage of each application, across all institutions. An Institution Admin sees only the applications of their own institution.

| | |
|---|---|
| **Objective** | Review the usage, request health and fallback usage of applications. |
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Applications** tab |
| **Prerequisites** | Adopter Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Click the **Applications** tab. **Total Applications** shows how many applications exist, and **Active Applications** shows how many made requests in the selected period.
2. Review **Applications with Requests**, which shows how many applications made at least one request. For one day, each bar is one hour. For up to 31 days, each bar is one day. For a longer period, each bar is one week. The last bar can cover only a part of its period.
3. In **Top Applications by Requests**, review the applications with the highest request volume. Switch between **Top 5** and **Top 10** to change how many are shown.
4. Scroll down to **Applications** to see the institution, total requests, percentage of all requests and request health of each application. Use the search box or the **All Applications** filter to narrow the list.
5. Click an application to see its **Request Performance**, **Request Activity** and **API Key Performance**.

## Screen reference

![The Applications tab: total and active applications, applications with requests by day, the top applications by requests, and a table with requests and request health for each application.](../assets/screen-usage-applications.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Summary metrics | Existing applications, and applications with at least one request in the selected period |
| 2 | **Applications with Requests** | Number of applications with at least one request, by hour, day or week |
| 3 | **Top Applications by Requests** | The 5 or 10 applications with the highest request volume, and their percentage of all requests |
| 4 | **Applications** | Requests, request health and fallback rate for each application |

## Application details

Select an application to see the following reports.

| Report | Content |
|---|---|
| **Request Performance** | Total, successful and fallback requests, and **Active API Keys**: the current keys with at least one request in the selected period |
| **Request Activity** | Successful and failed requests of the application over the selected period, shown in the same way as [Request Volume & Health](02-institutions.md#request-volume--health) |
| **API Key Performance** | Requests, request health and budget status for each API key. Use **Search API Keys**, **Request Activity** or **Budget Status** to narrow the list. The budget status is based on the total spend, not on the selected period |

## Key points

- Filter the table by applications with requests, without requests, or with failed requests only.
- **Only failed requests** next to an application means that none of its requests succeeded in the period. Investigate these applications first. **Created after period** means that the application did not exist in the selected period.
- Revoked and expired API keys are also listed, with a badge, if they were used in the period.
- A high fallback rate indicates that the primary service is frequently unavailable. The Adopter Admin or a Moderator can review its availability in the [Service registry](../04-service-management/02-service-registry.md).

## Outcome and related task

| | |
|---|---|
| **Outcome** | The performance of each application and its API keys can be reviewed. |
| **Related task** | Adopter Admin and Institution Admin: continue to the [Logs Dashboard](../13-logs-dashboard/README.md) to investigate failed requests. Usage Viewer: give the Adopter Admin the names of the institution and application, and the time period. |

---

← [Budget](04-budget.md) &nbsp;|&nbsp; [Alerts & Notifications](../12-alerts-and-notifications/README.md) →
