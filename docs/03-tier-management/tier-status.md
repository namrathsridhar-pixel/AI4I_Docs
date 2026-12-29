[Home](../../README.md) › [Tier Management](README.md) › Tier status

# Tier status

A tier must be **Active** before it can be mapped to a service or assigned to an institution. Deactivate a tier to withdraw it from use.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers**, **Actions** column |
| **Prerequisites** | The tier is not mapped to any service or assigned to any institution |
| **Outcome** | The tier is deactivated or deleted |

## Status definitions

| Status | Available for use | Definition |
|---|---|---|
| **Inactive** | No | Created and not yet activated |
| **Active** | Yes | Available for services and institutions |
| **Deactivated** | No | Withdrawn from use. Can be activated again or deleted |
| **Deleted** | No | Permanently removed |

## Status transitions

![Tier status: a new tier is Inactive. Activate makes it Active. It can be deactivated when nothing uses it, then activated again or deleted.](../assets/state-tier.svg)

| From | To | Condition |
|---|---|---|
| New | Inactive | The tier is created |
| Inactive or Deactivated | Active | The Adopter Admin activates the tier |
| Active | Deactivated | The tier is not mapped or assigned |
| Deactivated | Deleted | The Adopter Admin deletes the tier |

## Process flow

![Deactivate a tier: click Deactivate and confirm. Any mapped service or assigned institution must be removed first.](../assets/flow-deactivate-a-tier.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Unmap the tier from its services, and assign its institutions to another tier. The [edit screen](edit-a-tier.md) lists both.
2. Click the **Deactivate** icon, then click **Deactivate** to confirm.
3. If the tier is no longer required, click the **Delete** icon, then click **Delete** to confirm.

## Key points

- Deletion is irreversible.
- When a deactivated tier is activated, its quota usage for the current month is reset to zero.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The tier cannot be deactivated | A service or an institution still uses the tier. Repeat step 1 |
| The tier cannot be deleted | Only a deactivated tier can be deleted. Complete step 2 first |

## Next step

See [Assign tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) to assign an institution to another tier.

---

← [Edit a tier](edit-a-tier.md) &nbsp;|&nbsp; [Service Management](../04-service-management/README.md) →
