[Home](../../README.md) › [Model Management](README.md) › View models

# View models

The model list shows every model in the registry, with its version, status, task type and provider.

| | |
|---|---|
| **Objective** | View the models in the registry. |
| **Role** | Adopter Admin, Moderator, Institution Admin (view only) |
| **Navigation** | **Catalog > Models** |
| **Prerequisites** | At least one model is registered. |

## Procedure

1. In the left navigation, under **Catalog**, click **Models** to open Model Management.
2. Review each model, including its name, version, task type and provider name. Use the search box and the **Status** and **Task type** filters to find a model, and **Columns** to choose which columns are shown.
3. Click a model to see its complete details.

> [!NOTE]
> For the Institution Admin, this view is read-only.

## Screen reference

![Model Management. A list of models with search, filters, columns and actions.](../assets/screen-model-list.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Search** | Finds a model by name |
| 2 | **Status** and **Task type** | Filter the list |
| 3 | **Columns** | Selects the columns to see |
| 4 | **Actions** | Deprecates or activates a model. **NA** indicates an Active model without a service |

Select a model to view its Model ID, version, status, task type, description, license, source, languages, domain, training dataset, adapter configuration and schema. The Adopter Admin and Moderator can also click **Create Service** or change the status here. For the Institution Admin, the panel is marked **Read-only**.

## Key points

- Each version of a model is listed in a separate row.
- The **Status**, **Created At** and **No. of Services** columns are hidden by default. Select them under **Columns**.
- An Active model without a service shows **NA** in the **Actions** column. The number of services is shown in **No. of Services**.

## Outcome and related task

| | |
|---|---|
| **Outcome** | The details of the models can be reviewed. |
| **Related task** | Adopter Admin and Moderator: continue to [Model versioning](03-model-versioning.md) or [Model status](04-model-status.md). Institution Admin: contact the Adopter Admin about a change to a model. |

---

← [Register a model](01-register-a-model.md) &nbsp;|&nbsp; [Model versioning](03-model-versioning.md) →
