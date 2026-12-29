[Home](../../README.md) › [Model Management](README.md) › Model status

# Model status

A model is either **Active** or **Deprecated**. Deprecate a model to withdraw it from use in new services.

| | |
|---|---|
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Models**, **Actions** column |
| **Prerequisites** | All services of the model are unpublished |
| **Outcome** | The model is unavailable for new services |

## Status definitions

| Status | Definition |
|---|---|
| **Active** | Services can be created and published for the model |
| **Deprecated** | Services cannot be created or published for the model |

## Status transitions

![Model status: a registered model is Active. It can be deprecated when none of its services is published, and activated again.](../assets/state-model.svg)

| From | To | Condition |
|---|---|---|
| New | Active | The model is registered |
| Active | Deprecated | None of its services is published |
| Deprecated | Active | The model has fewer than five active versions (default limit) |

## Process flow

![Deprecate a model: locate it, confirm that none of its services is published, turn off its toggle and confirm.](../assets/flow-deprecate-a-model.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Locate the model in **Catalog > Models**.
2. Turn off the toggle in the **Actions** column.
3. Click **Confirm**.

To activate a deprecated model, turn on the toggle and click **Confirm**.

## Key points

- After activation, the services of the model remain unpublished until they are published again.
- A model without services displays **NA** instead of a toggle. It is not available to institutions.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The toggle is disabled | At least one service of the model is published. [Unpublish](../04-service-management/service-status.md) it first |
| The model cannot be activated | The limit of active versions is reached. Deprecate another version first |

## Next step

See [Service status](../04-service-management/service-status.md), or return to [Model Management](README.md).

---

← [Model versioning](model-versioning.md) &nbsp;|&nbsp; [Tier Management](../03-tier-management/README.md) →
