[Home](../../README.md) › [Service Management](README.md) › Service status

# Service status

A service is **Unpublished** or **Published**. Institutions can use it only while it is published.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Services**, in the **Actions** column |
| **Before you start** | To publish a service, its model must be Active |
| **Result** | Institutions can use the service, or access stops |

## Status meaning

| Status | Can institutions use it? |
|---|---|
| **Unpublished** | No. Every new service starts here |
| **Published** | Yes, if their tier includes it |
| **Deleted** | No. It is removed for good |

## Status changes

![Service status: a new service is Unpublished. Publish makes it available. Unpublish stops it. Only an unpublished service can be deleted.](../assets/state-service.svg)

| From | To | When |
|---|---|---|
| New | Unpublished | The service is created |
| Unpublished | Published | You publish it, and its model is Active |
| Published | Unpublished | You unpublish it. New requests are refused at once |
| Unpublished | Deleted | You delete it |

## Flow

This is the flow to delete a service. To publish or unpublish, click the icon and then **Confirm**.

![Delete a service: unpublish it first, then delete it. Deletion is permanent.](../assets/flow-delete-a-service.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the unpublish icon next to the service, then click **Confirm**.
2. Click the delete icon and confirm.

## Good to know

- Unpublishing stops access at once for every application that uses the service. A [service fallback](../06-applications/service-fallback.md) does not take over for an unpublished service.
- Deleting cannot be undone. The name and Service ID cannot be used again.

## If something goes wrong

| What you see | What to do |
|---|---|
| The service cannot be published | Its model is Deprecated. [Activate the model](../02-model-management/model-status.md) first |
| The service cannot be deleted | It is still published. Unpublish it first (step 1) |

## Next

[Edit a service](edit-a-service.md) if you only need to change its settings.

---

← [Service registry](service-registry.md) &nbsp;|&nbsp; [Edit a service](edit-a-service.md) →
