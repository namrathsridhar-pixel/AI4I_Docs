[Home](../../README.md) › [Service Management](README.md) › Service status

# Service status

A service is either **Unpublished** or **Published**. Institutions can use a service only while it is published.

| | |
|---|---|
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Services**, **Actions** column |
| **Prerequisites** | To publish a service, its model must be Active |
| **Outcome** | The service is published, unpublished or deleted |

## Status definitions

| Status | Available to institutions |
|---|---|
| **Unpublished** | No. Initial status of every new service |
| **Published** | Yes, for institutions on the mapped tiers |
| **Deleted** | No. Permanently removed |

## Status transitions

![Service status: a new service is Unpublished. Publish makes it available. Unpublish stops it. Only an unpublished service can be deleted.](../assets/state-service.svg)

| From | To | Condition |
|---|---|---|
| New | Unpublished | The service is created |
| Unpublished | Published | The service is published, and its model is Active |
| Published | Unpublished | The service is unpublished. New requests are rejected immediately |
| Unpublished | Deleted | The service is deleted |

To publish or unpublish a service, click the corresponding icon in the **Actions** column, then click **Confirm**.

## Process flow

The following flow applies to the deletion of a service.

![Delete a service: unpublish it first, then delete it. Deletion is permanent.](../assets/flow-delete-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the unpublish icon next to the service, then click **Confirm**.
2. Click the delete icon and confirm.

## Key points

- Unpublishing immediately ends access for every application that uses the service. A [service fallback](../06-applications/service-fallback.md) does not apply to an unpublished service.
- Deletion is irreversible. The name and Service ID cannot be reused.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The service cannot be published | The model is Deprecated. [Activate the model](../02-model-management/model-status.md) first |
| The service cannot be deleted | The service is Published. Unpublish it first (step 1) |

## Next step

See [Edit a service](edit-a-service.md) to update its configuration.

---

← [Service registry](service-registry.md) &nbsp;|&nbsp; [Edit a service](edit-a-service.md) →
