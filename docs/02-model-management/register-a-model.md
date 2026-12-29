[Home](../../README.md) › [Model Management](README.md) › Register a model

# Register a model

Register a model by completing a JSON template and uploading it. AI4I Orchestrate validates the file and adds the model to the registry.

| | |
|---|---|
| **Objective** | Register a hosted model so that a service can be created for it. |
| **Role** | Admin, Moderator |
| **Navigation** | **Catalog > Models > Create Model** |
| **Prerequisites** | The model is hosted and running on your infrastructure. Hosting is managed outside AI4I Orchestrate. |

## Process flow

![Register a model: open Create Model, download the sample file, complete it and upload it, review it and create the model. AI4I Orchestrate checks the file, then the name and version.](../assets/flow-register-a-model.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Models** to open Model Management. Click **Create Model** to open the form.
2. Under **Upload Model Definition**, find the template for the model type and click its **Sample JSON** button. For a large language model, use the LLM template (OpenAI specification). For every other task type, use the NLP (natural language processing) template (ULCA specification). JSON is the structured text format of the file.
3. Enter the required model information in the downloaded JSON file, then save the file. Under **Upload JSON File**, click **Browse** and select the completed file. Expand **Field requirements** to check which fields are required. The platform checks the file against the required schema and shows an error if any details need to be corrected. When the file passes, a message confirms that the JSON file was validated successfully.
4. Review the model details shown under **Review Model**, such as the model name, version and task type. Then click **Create Model**.

> [!NOTE]
> If the same model (same name and version) runs on more than one machine, register it only once. Then create one service for each machine, each with the endpoint of that machine. See [Create a service](../04-service-management/create-a-service.md).

## Field reference

![The Create Model panel: choose a format and download its sample, upload the JSON file, check the field requirements, review the model and create it.](../assets/screen-create-model.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Upload Model Definition** | Provides the JSON template. Select **LLM** for large language models and **NLP** for all other task types |
| 2 | **Upload JSON File** | Accepts the completed file. JSON format only |
| 3 | **Field requirements** | Shows which fields are required |
| 4 | **Review Model** | Shows the validated details before submission |

**Model categories**

| | NLP | LLM |
|---|---|---|
| **Specification** | ULCA | OpenAI |
| **Serving framework** | NVIDIA Triton | vLLM, or another OpenAI-compatible server |

**File contents**

| Field | Requirement |
|---|---|
| Name | 5-100 characters. Letters, numbers, hyphens and forward slashes. Spaces are not allowed |
| Version | 1-20 characters, for example v1 or v2.0 |
| Description | 25-1000 characters |
| Task type | One of the [supported task types](../09-ai-ml-model-types/README.md) |
| Domain | Required. At least one value in the list |
| License | Required. Allowed values are listed in the template |
| Training data | Required. The `description` within `trainingDataset` must be completed |
| Submitter | Required. The `name` within `submitter` must be completed |
| Languages | Required for translation and transliteration. Optional for other task types |

## Key points

- A registered model cannot be edited. To correct its details, register it again with a new version.
- Keep the structure of the template. If the file includes the optional `adapterConfig` section, complete its `inputs` and `outputs`. If it includes the optional `schema` section, complete its `model_name`.
- Only the Admin can create a tier or a service. A Moderator informs the Admin when the model is registered.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Validation errors are shown after the upload | Review **Field requirements**, correct the file and upload it again |
| The name and version are already registered | Enter a new version |
| The limit of active versions is reached | [Deprecate](model-status.md) an earlier version. The default limit is five active versions for each model |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The model appears in Model Management with its version, task type and **Active** status. |
| **Next** | To make the model available to institutions, continue to [Create a tier](../03-tier-management/create-a-tier.md) and [Create a service](../04-service-management/create-a-service.md). |

---

← [Model Management](README.md) &nbsp;|&nbsp; [View models](view-models.md) →
