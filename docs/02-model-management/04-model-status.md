[Home](../../README.md) › [Model Management](README.md) › Model status

# Model status

A model is either **Active** or **Deprecated**. A deprecated model cannot be selected for new services. The status applies to the whole platform, for all institutions.

| | |
|---|---|
| **Objective** | Check the status of a model, deprecate it, or reactivate a deprecated model. |
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Models**, **Actions** column |
| **Prerequisites** | At least one model is registered. |

## Status definitions

| Status | Definition |
|---|---|
| **Active** | Services can be created and published for the model |
| **Deprecated** | Services cannot be created or published for the model |

## Status transitions

![Model status: a new model is Active. It can be deprecated when none of its services is published, and activated again.](../assets/state-model.svg)

| From | To | Condition |
|---|---|---|
| New | Active | The model is registered |
| Active | Deprecated | The model has at least one service, and none of its services is published |
| Deprecated | Active | The model has fewer than five active versions (default limit) |

## Conditions

| Condition | If it is not met |
|---|---|
| To deprecate: the model has at least one service | The model shows **NA** instead of a toggle |
| To deprecate: none of its services is published | The toggle is disabled. Unpublish the services first |
| To reactivate: the model has fewer than five active versions (default limit) | The model cannot be activated. Deprecate another version first |

## Process flow

![Deprecate a model. If the model has no service, NA is shown and it cannot be deprecated. If a service is published, the toggle is disabled until the service is unpublished. Otherwise, click the Deprecate model toggle and confirm.](../assets/flow-deprecate-a-model.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Models** to open Model Management. In the model list, review the name, version, task type and status of each model. Use the search and filters to find a model. To see the status, click **Columns** and select **Status**.
2. Click the **Deprecate model** toggle in the **Actions** column of the model.
3. In the confirmation dialog, click **Confirm**.

To reactivate a deprecated model, click the **Activate model** toggle next to it, then click **Confirm** in the confirmation dialog.

> [!IMPORTANT]
> A model cannot be deprecated while any of its services is published. Unpublish every service linked to the model first. A deprecated model cannot be selected for new services.

## Key points

- After activation, the services of the model remain unpublished until they are published again.
- An Active model without services shows **NA** instead of a toggle. It is not available to institutions. A Deprecated model always has the **Activate model** toggle.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The toggle is disabled | At least one service of the model is published. [Unpublish](../04-service-management/04-service-status.md) it first |
| The model cannot be activated | The limit of active versions is reached. Deprecate another version first |

## Outcome and related task

| | |
|---|---|
| **Outcome** | Model Management shows the updated status of the model as **Deprecated** or **Active**. |
| **Related task** | Continue to [Service status](../04-service-management/04-service-status.md). |

---

← [Model versioning](03-model-versioning.md) &nbsp;|&nbsp; [Tier Management](../03-tier-management/README.md) →
