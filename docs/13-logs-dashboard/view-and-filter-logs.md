[Home](../../README.md) › [Logs Dashboard](README.md) › View and filter logs

# View and filter logs

Use the request list to find one request, or a group of requests, by time, task type, status or any word in their details.

| | |
|---|---|
| **Who** | Adopter Admin and Moderator for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Logs** |

## On screen

![The Logs Dashboard: total, successful and failed requests, filters, and a list of requests.](../assets/screen-logs.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | Totals | Total, successful and failed requests in the selected time |
| 2 | **Search**, **Institution**, **Task Type**, **Status** | Narrow the list. **Institution** is for the Adopter Admin and Moderator |
| 3 | **Time range** | Last 1 hour, 24 hours, 7 days or 30 days, or your own start and end time |
| 4 | **Auto-refresh** | Keeps loading new requests while you watch |

**Reset** clears all filters. You can also search inside a column, using the box under its heading.

## Columns

| Shown at first | Turn on under **Columns** |
|---|---|
| Status, Timestamp, Task Type, URL, Institution | Status Code, Error, Model, Latency, Application, End User, Metadata, Method |

## Good to know

- The list opens on the last 30 minutes.
- If a request is missing, it may have been refused before it reached a service. Check the [error code](../08-rbac/resource-access.md) in the application.
- For chat requests, an application can send its own **end user** and **metadata** values. You can search for both here.

## Next

Click a request to [view its trace](view-traces.md).

---

← [Logs Dashboard](README.md) &nbsp;|&nbsp; [View traces](view-traces.md) →
