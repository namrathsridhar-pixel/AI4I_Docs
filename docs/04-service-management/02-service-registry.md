[Home](../../README.md) › [Service Management](README.md) › Service registry

# Service registry

The service registry lists every service in AI4I Orchestrate, for all institutions, with its task type, tiers, status and price.

| | |
|---|---|
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Services** |

## Screen reference

![Services Management, the service registry. A list of services with their task type, tiers, status, availability and actions.](../assets/screen-service-list.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Search** | Finds a service by name |
| 2 | **Status** and **Task Type** | Filter the list. The tiers of each service are shown in the **Tier** column |
| 3 | **Columns** | Adds columns: Status, Availability, Service ID, prices, Created At and Published On. Service Name, Task Type, Model Name, Tier and Actions are always shown |
| 4 | **Actions** | Edits, publishes, unpublishes or deletes a service |

Select a service to view its status, model, Service ID, endpoint, hardware, prices and tiers, whether an authentication token is configured, and when it was published, created and updated. The token itself is not shown. The service can also be published or unpublished here.

## Availability

| Value | Definition |
|---|---|
| **Online** | The endpoint is responding |
| **Offline** | The endpoint is not responding |
| — | The status is not known. Only monitored LLM servers report a status, so this does not mean that the service is offline |

## Key points

- Availability is informational. It does not change the status of the service.
- To find out whether a [service fallback](../06-applications/03-service-fallback.md) is possible, filter by **Task Type** and the **Published** status, then check the **Tier** column. At least two services must have the same tier.

## Related task

[Change the service status](04-service-status.md) or [edit the service](03-edit-a-service.md).

---

← [Create a service](01-create-a-service.md) &nbsp;|&nbsp; [Edit a service](03-edit-a-service.md) →
