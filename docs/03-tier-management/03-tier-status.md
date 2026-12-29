[Home](../../README.md) › [Tier Management](README.md) › Tier status

# Tier status

A tier must be **Active** before it can be mapped to a service or assigned to an institution. A tier that is no longer offered can be deactivated and then deleted.

| | |
|---|---|
| **Objective** | Deactivate, reactivate or delete a tier. |
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers**, **Actions** column |
| **Prerequisites** | At least one tier exists. To deactivate a tier, all its mappings and assignments are removed. |

## Status definitions

| Status | Available for use | Definition |
|---|---|---|
| **Inactive** | No | Created and not yet activated |
| **Active** | Yes | Available for services and institutions |
| **Deactivated** | No | No longer in use. Can be activated again or deleted |
| **Deleted** | No | Permanently removed |

## Status transitions

![Tier status: a new tier is Inactive. Activate makes it Active. It can be deactivated when it is not mapped or assigned, then activated again or deleted.](../assets/state-tier.svg)

| From | To | Condition |
|---|---|---|
| New | Inactive | The tier is created |
| Inactive or Deactivated | Active | The Adopter Admin activates the tier |
| Active | Deactivated | The tier is not mapped or assigned |
| Deactivated | Deleted | The Adopter Admin deletes the tier |

## Conditions

| Condition | If it is not met |
|---|---|
| To deactivate: the tier is not mapped to any service: published, unpublished or deleted | The tier cannot be deactivated. A service needs at least one tier, so select another tier for the service before you remove this one |
| To deactivate: the tier is not assigned to any institution, including suspended and deactivated institutions | The tier cannot be deactivated. Assign another tier to these institutions first |
| To delete: the tier status is **Deactivated** | The tier cannot be deleted. Deactivate it first. An **Inactive** tier must be activated, then deactivated, before it can be deleted |

## Process flow

![Deactivate a tier: move its services and institutions to another tier, then deactivate it. A Deactivated tier can be activated again, or deleted permanently.](../assets/flow-deactivate-a-tier.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Unmap the tier from every service it is linked to, and change its assignment for every institution that uses it. The [edit screen](02-edit-a-tier.md) lists both. A service needs at least one tier, so select another tier for the service before you remove this one.
2. Click the **Deactivate** icon in the **Actions** column of the tier. In the confirmation dialog, click **Deactivate**. The tier status changes to **Deactivated**.
3. To use the tier again, click the **Activate** icon in its **Actions** column. In the confirmation dialog, click **Activate**. The tier status changes to **Active**.
4. If the tier is no longer required, click the **Delete** icon in its **Actions** column. In the confirmation dialog, click **Delete**.

> [!IMPORTANT]
> Before you deactivate a tier, remove all of its mappings. Deletion cannot be undone.

## Key points

- When a deactivated tier is activated, its quota usage for the current month is reset to zero.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The tier cannot be deactivated | A service or an institution still uses the tier. Repeat step 1 |
| The tier cannot be deleted | Only a deactivated tier can be deleted. Complete step 2 first |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The tier status is updated, or the tier is deleted, depending on the action taken. |
| **Related task** | Continue to [Service Management](../04-service-management/README.md). |

---

← [Edit a tier](02-edit-a-tier.md) &nbsp;|&nbsp; [Service Management](../04-service-management/README.md) →
