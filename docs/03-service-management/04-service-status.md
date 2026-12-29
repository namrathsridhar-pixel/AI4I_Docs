[Home](../../README.md) › [Service Management](README.md) › Service status

# Service status

A service is either **Unpublished** or **Published**. Institutions can use a service only while it is published and mapped to their tier. A status change applies to every institution that uses the service.

| | |
|---|---|
| **Objective** | Publish, unpublish or delete a service. |
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Services**, **Actions** column |
| **Prerequisites** | At least one service exists. To publish a service, its model must be Active. |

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
| Unpublished | Published | The Adopter Admin or a Moderator publishes the service. Its model is Active |
| Published | Unpublished | The service is unpublished. New requests are blocked immediately |
| Unpublished | Deleted | The service is deleted |

To publish or unpublish a service, click the publish or unpublish icon in the **Actions** column, then click **Confirm** in the confirmation dialog.

## Conditions

| Condition | If it is not met |
|---|---|
| To publish: the model of the service is **Active** | The service cannot be published. Activate the model first |
| For use after publication: the endpoint responds, and the mapped tier has a quota for the task type | The service is published, but requests fail or are blocked |
| To delete: the service is **Unpublished** | The service cannot be deleted. Unpublish it first |
| To delete a service of a tier that you plan to deactivate: the service is first [reassigned to another tier](../02-tier-management/02-edit-a-tier.md) | The service is deleted, but the tier cannot be deactivated |

## Process flow

The following flow applies to the deletion of a service.

![Delete a service: unpublish it first, then delete it. Deletion is permanent.](../assets/flow-delete-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Services** to open Services Management. If the service is **Published**, click the unpublish icon in its **Actions** column, then click **Confirm** in the confirmation dialog. If it is already **Unpublished**, continue with step 2.
2. Click the delete icon in the **Actions** column of the service. In the confirmation dialog, click **Confirm**.

> [!IMPORTANT]
> Unpublishing a service immediately stops access for institutions and their applications. They can use it again once it is published. Deletion cannot be undone.

## Key points

- A [service fallback](../05-applications/03-service-fallback.md) does not apply to an unpublished service.
- The name and Service ID of a deleted service cannot be reused.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The service cannot be published | The model is Deprecated. [Activate the model](../01-model-management/04-model-status.md) first |
| The service cannot be deleted | The service is Published. Unpublish it first (step 1) |

## Outcome and related task

| | |
|---|---|
| **Outcome** | Publishing makes the service available for access. Unpublishing stops access. A deleted service is removed permanently. |
| **Related task** | After a deletion, return to the [Service registry](02-service-registry.md). To update an existing service, continue to [Edit a service](03-edit-a-service.md). |

---

← [Edit a service](03-edit-a-service.md) &nbsp;|&nbsp; [Multi Tenancy](../04-multi-tenancy/README.md) →
