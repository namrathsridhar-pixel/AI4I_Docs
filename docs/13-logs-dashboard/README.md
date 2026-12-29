[Home](../../README.md) › Logs Dashboard

# Logs Dashboard

The Logs Dashboard lists the requests sent to services and shows what happened to each one. Use it to find out why a request failed or was slow.

| | |
|---|---|
| **Who** | Adopter Admin and Moderator for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Logs** |

![Investigate a request: set the time range, filter the list, open the request and read its trace. If you do not find the cause, search again.](../assets/flow-investigate-a-request.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## In this section

| Page | What it helps you do |
|---|---|
| [View and filter logs](view-and-filter-logs.md) | Find the request you are looking for |
| [View traces](view-traces.md) | See each step of a request, how long it took and where it failed |

## Good to know

- The Usage Dashboard shows totals and trends. The Logs Dashboard shows single requests.
- A request that is refused before it reaches a service is not listed, for example when the API key is invalid or the budget is used up. The application gets an [error code](../08-rbac/resource-access.md) instead.

---

← [How emails are sent](../12-alerts-and-notifications/delivery.md) &nbsp;|&nbsp; [View and filter logs](view-and-filter-logs.md) →
