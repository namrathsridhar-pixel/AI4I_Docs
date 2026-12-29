[Home](../../README.md) › [Usage Dashboard](README.md) › Applications

# Applications

The **Applications** tab reports the activity, request health and fallback usage of each application.

| | |
|---|---|
| **Objective** | Review the usage, request health and fallback usage of applications. |
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Applications** tab |
| **Prerequisites** | Adopter Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Click the **Applications** tab. **Total Applications** shows how many applications are registered, and **Active Applications** shows how many made requests in the selected period.
2. Review **Applications with Requests**, which shows how many applications made at least one request on each day.
3. Scroll down to **Applications** to see the institution, total requests, percentage of all requests and request health of each application. Use the search box or the **All Applications** filter to narrow the list.
4. Click an application to see its **Request Performance** and **API Key Performance**.

## Screen reference

![The Applications tab: total and active applications, applications with requests by day, and a table with requests and request health for each application.](../assets/screen-usage-applications.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Summary metrics | Registered applications, and applications with at least one request in the selected period |
| 2 | **Applications with Requests** | Number of active applications for each day |
| 3 | **Applications** | Requests, request health and fallback rate for each application |

**Top Applications by Requests** lists the 5 or 10 applications with the highest request volume.

## Application details

Select an application to display the following reports.

| Report | Content |
|---|---|
| **Request Performance** | Total, successful and fallback requests, and active API keys |
| **API Key Performance** | Requests, request health and budget status for each API key |

## Key points

- Filter the table by applications with requests, without requests, or with failed requests only.
- A high fallback rate indicates that the primary service is frequently unavailable. Review its availability in the [Service registry](../04-service-management/service-registry.md).

## Outcome and next step

| | |
|---|---|
| **Outcome** | The performance of each application and its API keys can be reviewed. |
| **Next** | Continue to the [Logs Dashboard](../13-logs-dashboard/README.md) to investigate failed requests. |

---

← [Budget](budget.md) &nbsp;|&nbsp; [Alerts & Notifications](../12-alerts-and-notifications/README.md) →
