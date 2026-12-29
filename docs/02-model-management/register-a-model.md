[Home](../../README.md) › [Model Management](README.md) › Register a model

# Register a model

You register a model by uploading a JSON file that describes it.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Models > Create Model** |
| **Before you start** | The model is hosted, and you know its name, version, task type and license |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A[Open Catalog › Models]
  A --> B[Click Create Model]
  B --> C{Which kind<br/>of model?}
  C -->|Speech, text or image| D[Download the NLP sample JSON]
  C -->|Large language model| E[Download the LLM sample JSON]
  D --> F[Fill in the model details]
  E --> F
  F --> G[Upload the file]
  G --> H{File valid?}
  H -->|No| I[Errors shown.<br/>Correct the file]:::bad
  I --> G
  H -->|Yes| J[Review and click Create Model]
  J --> K{Accepted?}
  K -->|No| L[Name and version already<br/>exist, or too many<br/>active versions]:::bad
  L --> F
  K -->|Yes| M[Model registered as Active]:::ok
  M --> N([Next: create a service])
  class S,N start
  class A,B,D,E,F,G,J step
  class C,H,K ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Steps

1. Open **Catalog > Models** and click **Create Model**.
2. Choose the format and download its **Sample JSON**.
3. Fill in your model's details in the file.
4. Upload the file. If anything is wrong, the portal lists what to correct.
5. Review the details, then click **Create Model**.

The model appears in the list as **Active**.

## Two formats

| Format | Use it for | Specification | Served by |
|---|---|---|---|
| **NLP** | Translation, speech, OCR, entity recognition, language detection, diarization, transliteration | ULCA model specification | NVIDIA Triton |
| **LLM** | Large language models | OpenAI specification | vLLM or another OpenAI-compatible server |

## Required details

| Detail | Rule |
|---|---|
| Name | 5-100 characters, no spaces |
| Version | 1-20 characters. The name and version together must be new |
| Description | 25-1000 characters |
| Task type | One of the [supported types](../09-ai-ml-model-types/README.md) |
| Domain | One or more from the list, such as General, Education or Healthcare |
| License | From the list of supported licenses |
| Training dataset | A description of the data used |
| Submitter | The name of the person or organisation |

Supported languages are optional. The sample file shows every field your format needs, including the ones specific to NLP or LLM models.

> [!IMPORTANT]
> Check the details before you submit. A registered model cannot be edited in the portal. To correct one, register it again with a new version.

---

← [Model Management](README.md) &nbsp;|&nbsp; [View models](view-models.md) →
