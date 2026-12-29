[Home](../../README.md) › [Usage Dashboard](README.md) › Applications

# Applications

This tab shows which applications are active and how well their requests work.

| | |
|---|---|
| **Who** | Adopter Admin and Usage Viewer for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Usage > Applications** tab |

## On screen

![The Applications tab: total and active applications, applications with requests by day, and a table with requests and request health for each application.](../assets/screen-usage-applications.svg)

*Illustration with sample data.*

| # | On screen | What it means |
|---|---|---|
| 1 | Summary cards | Applications registered now, and those with at least one request in the period |
| 2 | **Applications with Requests** | How many applications were active each day |
| 3 | **Applications** | Requests, success and fallback use for each application |

**Top Applications by Requests** shows the 5 or 10 busiest applications.

## Look into one application

Click an application to see:

| Section | What it shows |
|---|---|
| **Request Performance** | Total, successful and fallback requests, and active API keys |
| **API Key Performance** | Requests, success and budget status for each key |

## Good to know

- Use the filter to list only applications with requests, without requests, or with only failed requests.
- A high fallback rate means the main service is often unavailable. Check it in the [service registry](../04-service-management/service-registry.md).

## Next

To see why requests fail, open the [Logs Dashboard](../13-logs-dashboard/README.md).

---

← [Budget](budget.md) &nbsp;|&nbsp; [Alerts & Notifications](../12-alerts-and-notifications/README.md) →
