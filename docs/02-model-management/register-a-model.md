[Home](../../README.md) › [Model Management](README.md) › Register a model

# Register a model

You register a model by filling in a sample file and uploading it. AI4I Orchestrate checks the file and adds the model to the registry.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Models > Create Model** |
| **Before you start** | The model is hosted and running |
| **Result** | The model is in the registry as **Active** |

## Flow

![Register a model: open Create Model, download the sample file, fill it in and upload it, review it and create the model. AI4I Orchestrate checks the file, then the name and version.](../assets/flow-register-a-model.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open **Catalog > Models** and click **Create Model**.
2. Under **Upload Model Definition**, click **Sample JSON** for your kind of model.
3. Fill in the model's details in the file and save it. Then click **Browse** and select the file.
4. Check the details under **Review Model**, then click **Create Model**.

## Fields

![The Create Model panel: choose a format and download its sample, upload the JSON file, check the field requirements, review the model and create it.](../assets/screen-create-model.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | **Upload Model Definition** | Gives you a sample file. Use **NLP** for translation, speech, OCR and similar models. Use **LLM** for large language models |
| 2 | **Upload JSON File** | Takes your completed file. Only JSON files are accepted |
| 3 | **Field requirements** | Lists the required fields and their rules |
| 4 | **Review Model** | Shows the details that will be saved |

**The two formats**

| | NLP | LLM |
|---|---|---|
| **Specification** | ULCA | OpenAI |
| **Served by** | NVIDIA Triton | vLLM, or another OpenAI-compatible server |

**What the file must contain**

| Detail | Rule |
|---|---|
| Name | 5-100 characters. Letters, numbers, hyphens and slashes, no spaces |
| Version | 1-20 characters, for example v1 or v2.0 |
| Description | 25-1000 characters |
| Task type | One of the [supported types](../09-ai-ml-model-types/README.md) |
| Domain, license, training data, submitter | As shown in the sample file |
| Languages | Needed for translation and transliteration. Optional for others |

## Good to know

- A registered model cannot be edited. To correct it, register it again with a new version.
- If the same model runs on several machines, register it once. Then create one service for each machine.

## If something goes wrong

| What you see | What to do |
|---|---|
| Errors after you upload the file | Open **Field requirements**, correct the file and upload it again |
| The same name and version already exist | Use a new version |
| Too many active versions | [Deprecate](model-status.md) an old version first. The usual limit is 5 active versions of one model |

## Next

[Create a tier](../03-tier-management/create-a-tier.md) if you do not have one yet, then [create a service](../04-service-management/create-a-service.md) for the model.

---

← [Model Management](README.md) &nbsp;|&nbsp; [View models](view-models.md) →
