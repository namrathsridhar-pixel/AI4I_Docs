[Home](../../README.md) › Logs Dashboard

# Logs Dashboard

The Logs Dashboard lists the API requests sent by the applications of **all institutions**, with the complete trace of each request. The Adopter Admin and Moderator see every institution. An Institution Admin sees only the requests of their own institution. Use it to investigate failed or slow requests.

| | |
|---|---|
| **Role** | Adopter Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs** |

## Investigation process

The following overview shows the complete investigation. The steps are described in [View and filter logs](01-view-and-filter-logs.md) and [View traces](02-view-traces.md).

![Investigate a request: set the time range, filter the list, open the request and read its trace. If the cause is not identified, refine the search.](../assets/flow-investigate-a-request.svg)

*Each column identifies who performs the action.*

## In this section

| Page | Purpose |
|---|---|
| [View and filter logs](01-view-and-filter-logs.md) | Find a request by time, institution, task type, status or keyword |
| [View traces](02-view-traces.md) | Analyse the status and duration of each processing stage |

## Key points

- The Usage Dashboard reports totals and trends. The Logs Dashboard reports individual requests.
- Requests are not counted or listed if they are blocked because the API key is invalid, or because the rate limit, budget or quota is reached. Requests that fail a later check are counted as **failed**: an invalid request format (`400`), a service that is not mapped to the tier (`403`), or a service that does not exist or is not published (`404`). In each case, the application receives a [response code](../07-rbac/04-resource-access.md#response-codes-for-blocked-requests).

---

← [Email delivery rules](../10-alerts-and-notifications/04-delivery.md) &nbsp;|&nbsp; [View and filter logs](01-view-and-filter-logs.md) →
