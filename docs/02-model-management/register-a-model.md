[Home](../../README.md) › [Model Management](README.md) › Register a model

# Register a model

Register a model by completing a JSON template and uploading it. AI4I Orchestrate validates the file and adds the model to the registry.

| | |
|---|---|
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Models > Create Model** |
| **Prerequisites** | The model is hosted and running |
| **Outcome** | The model is registered with **Active** status |

## Process flow

![Register a model: open Create Model, download the sample file, complete it and upload it, review it and create the model. AI4I Orchestrate checks the file, then the name and version.](../assets/flow-register-a-model.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open **Catalog > Models** and click **Create Model**.
2. Under **Upload Model Definition**, click **Sample JSON** for the model category: NLP or LLM.
3. Complete the model details in the file and save it. Click **Browse** and select the file.
4. Verify the details under **Review Model**, then click **Create Model**.

## Field reference

![The Create Model panel: choose a format and download its sample, upload the JSON file, check the field requirements, review the model and create it.](../assets/screen-create-model.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Upload Model Definition** | Provides the JSON template. Select **LLM** for large language models and **NLP** for all other task types |
| 2 | **Upload JSON File** | Accepts the completed file. JSON format only |
| 3 | **Field requirements** | Lists the required fields and their validation rules |
| 4 | **Review Model** | Displays the validated details before submission |

**Model categories**

| | NLP | LLM |
|---|---|---|
| **Specification** | ULCA | OpenAI |
| **Serving framework** | NVIDIA Triton | vLLM, or another OpenAI-compatible server |

**File contents**

| Field | Validation rule |
|---|---|
| Name | 5-100 characters. Letters, numbers, hyphens and forward slashes. Spaces are not permitted |
| Version | 1-20 characters, for example v1 or v2.0 |
| Description | 25-1000 characters |
| Task type | One of the [supported task types](../09-ai-ml-model-types/README.md) |
| Domain, license, training data, submitter | Required. Permitted values are listed in the template |
| Languages | Required for translation and transliteration. Optional for other task types |

## Key points

- A registered model cannot be edited. To correct its details, register it again with a new version.
- When a model runs on multiple machines, register it once and create one service for each machine.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Validation errors are displayed after the upload | Review **Field requirements**, correct the file and upload it again |
| The name and version are already registered | Specify a new version |
| The limit of active versions is reached | [Deprecate](model-status.md) an earlier version. The default limit is five active versions for each model |

## Next step

[Create a tier](../03-tier-management/create-a-tier.md) if none exists, then [create a service](../04-service-management/create-a-service.md) for the model.

---

← [Model Management](README.md) &nbsp;|&nbsp; [View models](view-models.md) →
