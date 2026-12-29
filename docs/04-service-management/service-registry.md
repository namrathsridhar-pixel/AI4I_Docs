[Home](../../README.md) › [Service Management](README.md) › Service registry

# Service registry

The service registry lists every service on the platform, for all institutions, with its task type, tiers, status and price.

| | |
|---|---|
| **Role** | Admin, Moderator |
| **Navigation** | **Catalog > Services** |

## Screen reference

![Services Management, the service registry. A list of services with their task type, tiers, status, availability and actions.](../assets/screen-service-list.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Search** | Finds a service by name |
| 2 | **Status**, **Task Type** and **Tier** | Filter the list |
| 3 | **Columns** | Selects the columns to see: status, availability, Service ID, prices, creation date and publication date |
| 4 | **Actions** | Edits, publishes, unpublishes or deletes a service |

Select a service to view its complete configuration.

## Availability

| Value | Definition |
|---|---|
| **Online** | The endpoint is responding |
| **Offline** | The endpoint is not responding |
| — | The endpoint is not monitored in this deployment |

## Key points

- Availability is informational. It does not change the status of the service.
- To find out whether a [service fallback](../06-applications/service-fallback.md) is possible, filter by **Tier**, **Task Type** and the **Published** status. At least two services must be listed.

## Next step

[Change the service status](service-status.md) or [edit the service](edit-a-service.md).

---

← [Create a service](create-a-service.md) &nbsp;|&nbsp; [Service status](service-status.md) →
