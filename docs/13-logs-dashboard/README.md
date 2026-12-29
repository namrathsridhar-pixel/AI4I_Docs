[Home](../../README.md) › Logs Dashboard

![Implementation path, step 6 of 6: Monitor and govern.](../assets/strip-6.svg)

# Logs Dashboard

The Logs Dashboard lists the requests processed by each service, with the complete trace of each request. Use it to investigate failed or slow requests.

| | |
|---|---|
| **Role** | Adopter Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs** |

## Investigation process

![Investigate a request: set the time range, filter the list, open the request and read its trace. If the cause is not identified, refine the search.](../assets/flow-investigate-a-request.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## In this section

| Page | Purpose |
|---|---|
| [View and filter logs](view-and-filter-logs.md) | Locate a request |
| [View traces](view-traces.md) | Analyse the status and duration of each processing stage |

## Key points

- The Usage Dashboard reports totals and trends. The Logs Dashboard reports individual requests.
- Requests rejected before they reach a service are not listed, for example when the API key is invalid or the budget is exhausted. The application receives a [response code](../08-rbac/resource-access.md#response-codes-for-rejected-requests).

---

← [Email delivery rules](../12-alerts-and-notifications/delivery.md) &nbsp;|&nbsp; [View and filter logs](view-and-filter-logs.md) →
