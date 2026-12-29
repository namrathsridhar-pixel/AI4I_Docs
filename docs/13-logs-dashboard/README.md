[Home](../../README.md) › Logs Dashboard

# Logs Dashboard

The Logs Dashboard lists the API requests sent by the applications of **all institutions**, with the complete trace of each request. The Admin and Moderator see every institution. An Institution Admin sees only the requests of their own institution. Use it to investigate failed or slow requests.

| | |
|---|---|
| **Role** | Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs** |

## Investigation process

The following overview shows the complete investigation. The steps are described in [View and filter logs](view-and-filter-logs.md) and [View traces](view-traces.md).

![Investigate a request: set the time range, filter the list, open the request and read its trace. If the cause is not identified, refine the search.](../assets/flow-investigate-a-request.svg)

*Each column identifies who performs the action.*

## In this section

| Page | Purpose |
|---|---|
| [View and filter logs](view-and-filter-logs.md) | Find a request by time, institution, task type, status or keyword |
| [View traces](view-traces.md) | Analyse the status and duration of each processing stage |

## Key points

- The Usage Dashboard reports totals and trends. The Logs Dashboard reports individual requests.
- Requests blocked before they reach a service are not listed, for example when the API key is invalid or the budget is exhausted. The application receives a [response code](../08-rbac/resource-access.md#response-codes-for-blocked-requests).

---

← [Email delivery rules](../12-alerts-and-notifications/delivery.md) &nbsp;|&nbsp; [View and filter logs](view-and-filter-logs.md) →
