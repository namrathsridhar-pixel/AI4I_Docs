[Home](../../README.md) › [Model Management](README.md) › Register a model

# Register a model

Register a model by completing a JSON template and uploading it. AI4I Orchestrate validates the file and adds the model to the registry.

| | |
|---|---|
| **Objective** | Register a hosted model so that a service can be created for it. |
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Models > Register Model** |
| **Prerequisites** | The model is hosted and running on your servers. Hosting is managed outside AI4I Orchestrate. |

## Process flow

![Register a model: open Register Model, download the sample file, complete it and upload it, review it and register the model. AI4I Orchestrate checks the file, then the name and version.](../assets/flow-register-a-model.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Models** to open Model Management. Click **Register Model** to open the form.
2. Under **Upload Model Definition**, find the template for the model type and click its **Sample JSON** button. For a large language model, use the LLM template (OpenAI specification). For every other task type, use the NLP (natural language processing) template (ULCA specification). JSON is the structured text format of the file.
3. Enter the required model information in the downloaded JSON file, then save the file. Lines that start with `//` are help text and can stay in the file. Under **Upload JSON File**, click **Browse** and select the completed file. Expand **Field requirements** to check which fields are required. AI4I Orchestrate checks the file against the required schema and shows an error if any details need to be corrected. When the file passes, a message confirms that the JSON file was validated successfully.
4. Review the model details shown under **Review Model**, such as the model name, version and task type. Then click **Register Model**. The panel shows the data of the registered model. Click **Copy** to keep a record, or **Upload Another Model** to continue.

> [!NOTE]
> If the same model (same name and version) runs on more than one machine, register it only once. Then create one service for each machine, each with the endpoint of that machine. See [Create a service](../04-service-management/01-create-a-service.md).

## Screen reference

![The Register Model panel: choose a format and download its sample, upload the JSON file, check the field requirements, review the model and register it.](../assets/screen-register-model.svg)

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
| Task type | The [value in the model file](../09-ai-ml-model-types/README.md) of one of the supported task types, for example `nmt` |
| Domain | Required. At least one value in the list |
| License | Required. Allowed values are listed in the template |
| Training data | Required. The `description` within `trainingDataset` must be completed |
| Submitter | Required. The `name` within `submitter` has 3-50 characters |
| `classInstance` | Required for every task type except LLM. It must match the task type, for example `NMTTaskService` for `nmt`. The template lists all values |
| `schema` | Required to create a service for the model later. Complete `taskType` (the same as the task type), `model_name`, `request` and `response` |
| `adapterConfig` | LLM: `model_name` must be the exact name of the model on its server. Other task types: complete `version`, `inputs` and `outputs` |
| Languages | Optional. If they are included for translation, transliteration or LLM, complete every field of each language pair: code, name and script code of the source and the target |

## Key points

- A model cannot be edited after it is registered. To correct its details, register it again with a new version.
- Keep the structure of the template.
- An Adopter Admin or a Moderator can create a service for the model. Only an Adopter Admin can create a tier.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Errors are shown after the upload or after **Register Model** | Review **Field requirements** and correct the file. Then click **Clear & Upload New File** |
| The name and version are already registered | Enter a new version |
| The limit of active versions is reached | [Deprecate](04-model-status.md) an earlier version. The default limit is five active versions for each model |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The model appears in Model Management with its version, task type and **Active** status. |
| **Related task** | To make the model available to institutions, continue to [Create a tier](../03-tier-management/01-create-a-tier.md) and [Create a service](../04-service-management/01-create-a-service.md). |

---

← [Model Management](README.md) &nbsp;|&nbsp; [View models](02-view-models.md) →
