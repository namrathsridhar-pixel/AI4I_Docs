[Home](../../README.md) › [Model Management](README.md) › Model status

# Model status

A model is either **Active** or **Deprecated**. Deprecate a model when you no longer want to offer it.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Models**, in the **Actions** column |
| **Before you start** | All services of the model are unpublished |
| **Result** | The model can no longer be used for new services |

## Status meaning

| Status | What it means |
|---|---|
| **Active** | You can create services for the model and publish them |
| **Deprecated** | You cannot create or publish services for the model |

## Status changes

![Model status: a registered model is Active. It can be deprecated when none of its services is published, and activated again.](../assets/state-model.svg)

| From | To | When |
|---|---|---|
| New | Active | The model is registered |
| Active | Deprecated | None of its services is published |
| Deprecated | Active | Fewer than 5 versions of the model are active |

## Flow

![Deprecate a model: find it, make sure none of its services is published, turn off its switch and confirm.](../assets/flow-deprecate-a-model.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Find the model in **Catalog > Models**.
2. Turn off the switch in the **Actions** column.
3. Click **Confirm**.

To bring a model back, turn the switch on and click **Confirm**.

## Good to know

- After you activate a model, its services stay unpublished until you publish them again.
- A model that has no service shows **NA** instead of a switch. It is not available to anyone, so there is nothing to stop.

## If something goes wrong

| What you see | What to do |
|---|---|
| The switch is disabled | A service of this model is still published. [Unpublish](../04-service-management/service-status.md) it first |
| The model cannot be activated | Too many versions are active. Deprecate another version first |

## Next

Go to [Service status](../04-service-management/service-status.md), or back to [Model Management](README.md).

---

← [Model versioning](model-versioning.md) &nbsp;|&nbsp; [Tier Management](../03-tier-management/README.md) →
