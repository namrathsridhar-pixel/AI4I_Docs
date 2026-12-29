[Home](../../README.md) › [Tier Management](README.md) › Tier status

# Tier status

A tier must be **Active** before it can be used. Deactivate a tier when you no longer want to offer it.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers**, in the **Actions** column |
| **Before you start** | No service and no institution uses the tier |
| **Result** | The tier is out of use, or deleted |

## Status meaning

| Status | Can it be used? | What it means |
|---|---|---|
| **Inactive** | No | Created, but not activated yet |
| **Active** | Yes | Available for services and institutions |
| **Deactivated** | No | Taken out of use. It can be activated again or deleted |
| **Deleted** | No | Removed for good |

## Status changes

![Tier status: a new tier is Inactive. Activate makes it Active. It can be deactivated when nothing uses it, then activated again or deleted.](../assets/state-tier.svg)

| From | To | When |
|---|---|---|
| New | Inactive | The tier is created |
| Inactive or Deactivated | Active | You click **Activate** |
| Active | Deactivated | No service and no institution uses it |
| Deactivated | Deleted | You click **Delete** |

## Flow

![Deactivate a tier: click Deactivate and confirm. If a service or an institution uses it, move them to another tier first.](../assets/flow-deactivate-a-tier.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Remove the tier from its services, and move its institutions to another tier. The [edit screen](edit-a-tier.md) lists them.
2. Click the **Deactivate** icon, then click **Deactivate** to confirm.
3. If you no longer need the tier, click the **Delete** icon, then click **Delete** to confirm.

## Good to know

- Deleting a tier cannot be undone.
- When you activate a deactivated tier, its quota use for the current month starts again from zero.

## If something goes wrong

| What you see | What to do |
|---|---|
| The tier cannot be deactivated | A service or an institution still uses it. Repeat step 1 |
| The tier cannot be deleted | It is not Deactivated yet. Deactivate it first |

## Next

Go to [Assign tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) to move an institution to another tier.

---

← [Edit a tier](edit-a-tier.md) &nbsp;|&nbsp; [Service Management](../04-service-management/README.md) →
