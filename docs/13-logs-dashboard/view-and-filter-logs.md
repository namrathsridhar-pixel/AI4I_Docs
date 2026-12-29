[Home](../../README.md) › [Logs Dashboard](README.md) › View and filter logs

# View and filter logs

The request list can be searched and filtered by time, institution, task type, status and keyword.

| | |
|---|---|
| **Role** | Adopter Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs** |

## Screen reference

![The Logs Dashboard: total, successful and failed requests, filters, and a list of requests.](../assets/screen-logs.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Request totals | Total, successful and failed requests in the selected period |
| 2 | **Search**, **Institution**, **Task Type**, **Status** | Filter the list. **Institution** is displayed to the Adopter Admin and Moderator |
| 3 | **Time range** | Last 1 hour, 24 hours, 7 days or 30 days, or a custom start and end time |
| 4 | **Auto-refresh** | Loads new requests automatically |

**Reset** clears all filters. Each column also has its own search field.

## Columns

| Displayed by default | Available under **Columns** |
|---|---|
| Status, Timestamp, Task Type, URL, Institution | Status Code, Error, Model, Latency, Application, End User, Metadata, Method |

## Key points

- The default time range is the last 30 minutes.
- For chat requests, applications can send **end user** and **metadata** values. Both values are searchable.
- A request that is not listed may have been rejected before it reached a service. Review the [response code](../08-rbac/resource-access.md#response-codes-for-rejected-requests) received by the application.

## Next step

Select a request to [view its trace](view-traces.md).

---

← [Logs Dashboard](README.md) &nbsp;|&nbsp; [View traces](view-traces.md) →
