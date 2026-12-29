[Home](../../README.md) › [Usage Dashboard](README.md) › Applications

# Applications

The **Applications** tab reports the activity, request health and fallback usage of each application.

| | |
|---|---|
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Applications** tab |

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

## Next step

To investigate failed requests, open the [Logs Dashboard](../13-logs-dashboard/README.md).

---

← [Budget](budget.md) &nbsp;|&nbsp; [Alerts & Notifications](../12-alerts-and-notifications/README.md) →
