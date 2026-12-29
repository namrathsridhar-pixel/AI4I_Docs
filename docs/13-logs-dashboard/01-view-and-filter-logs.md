[Home](../../README.md) › [Logs Dashboard](README.md) › View and filter logs

# View and filter logs

The request list shows the requests of all institutions and can be searched and filtered by time, institution, task type, status and keyword. An Institution Admin sees only the requests of their own institution.

| | |
|---|---|
| **Objective** | Review request logs and find a specific request. |
| **Role** | Adopter Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs** |
| **Prerequisites** | At least one request has been made. For an Institution Admin, the request used an API key of the institution. |

## Procedure

1. In the left navigation, under **Monitor**, click **Logs** to open the Logs Dashboard.
2. Review the total, successful and failed requests at the top of the page.
3. To find a request, use **Search**, **Institution**, **Task Type**, **Status**, **Time range**, or the **Start Time** and **End Time**. Click **Reset** to clear the filters.
4. To choose which columns the request list shows, click **Columns**. To keep the list up to date automatically, turn on **Auto-refresh**.
5. Click a request in the list to open its trace.

## Screen reference

![The Logs Dashboard: total, successful and failed requests, filters, and a list of requests.](../assets/screen-logs.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Request totals | Total, successful and failed requests in the selected period |
| 2 | **Search**, **Institution**, **Task Type**, **Status** | Filter the list. **Institution** is shown to the Adopter Admin and Moderator |
| 3 | **Time range** | Last 1 hour, 24 hours, 7 days or 30 days, or a custom start and end time |
| 4 | **Auto-refresh** | Off by default. Loads new requests about every 40 seconds while the end time is the present. If the start or end time was changed, click the refresh icon (**Refresh now**) first |

**Reset** clears all filters. Most columns also have a search field under the heading. For Timestamp, Task Type and Institution, use the filters above the list. The Latency field searches only the rows on the current page.

## Columns

| Shown by default | Available under **Columns** |
|---|---|
| Status, Timestamp, Task Type, URL, Institution | Status Code, Error (Adopter Admin and Moderator only), Model, Latency (ms), Application, End User, Metadata, Method |

## Key points

- The default time range is the last 30 minutes.
- For chat requests, applications can send **end user** and **metadata** values. Both values are searchable.
- Point to a failed status icon to see the status code. An Institution Admin uses the **Status Code** column to identify the cause.
- **Status Code** accepts several codes, for example `429, 504`. **End User** needs the exact value. If **Too many results** is shown, select a shorter time range or a more specific keyword.
- The **Institution** filter lists active institutions only. To see the requests of a suspended or deactivated institution, select **All**.
- A request that is not listed may have been blocked because of an invalid key or a limit. Review the [response code](../08-rbac/04-resource-access.md#response-codes-for-blocked-requests) received by the application.

## Outcome and related task

| | |
|---|---|
| **Outcome** | Requests can be reviewed and filtered to find a specific request. |
| **Related task** | Continue to [View traces](02-view-traces.md). |

---

← [Logs Dashboard](README.md) &nbsp;|&nbsp; [View traces](02-view-traces.md) →
