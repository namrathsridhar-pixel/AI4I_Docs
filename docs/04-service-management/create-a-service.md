[Home](../../README.md) › [Service Management](README.md) › Create a service

# Create a service

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Services > Create Service** |
| **Before you start** | The model is registered and Active. At least one tier is Active. The platform can reach the model's endpoint |

> [!NOTE]
> The **Create Service** button is hidden until there is an active tier.

## Flow

```mermaid
flowchart TB
  S([Start]) --> T{Is there an<br/>active tier?}
  T -->|No| T1[Create and activate a tier]:::warn
  T1 --> T
  T -->|Yes| A[Click Create Service]
  A --> B[Choose the task type,<br/>then the model]
  B --> C[Enter the Service ID<br/>and endpoint]
  C --> D[Set the unit size and price]
  D --> E[Select one or more tiers]
  E --> F[Click Create Service]
  F --> G{Endpoint responds and<br/>Service ID is new?}
  G -->|No| H[Error shown.<br/>Nothing is saved]:::bad
  H --> C
  G -->|Yes| I[Service created<br/>as Unpublished]:::mute
  I --> J{Publish now?}
  J -->|No| K([Publish it later])
  J -->|Yes| L[Publish and confirm]
  L --> M[Service is Published]:::ok
  class S,K start
  class A,B,C,D,E,F,L step
  class T,G,J ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Fields

**Model and identity**

| Field | Required | Rule |
|---|---|---|
| **Model Task Type** | Yes | Choose this first. It filters the list of models |
| **Model Name** | Yes | Only active models are listed |
| **Model ID**, **Model Submission Date** | Filled in | - |
| **Service Name** | Yes, except for LLM | Letters, numbers, hyphens and slashes. Must be unique |
| **Service ID** | Yes | Starts with the model name; you complete it. Must be unique. Cannot be changed later |
| **Service Description** | No | 25-1000 characters |

**Deployment**

| Field | Required | Rule |
|---|---|---|
| **Endpoint** | Yes | The address where the model is hosted, starting with `http://` or `https://`. For LLM, enter the base address without `/v1/chat/completions` |
| **Authentication Token** | No | Needed only if the endpoint requires one. Stored encrypted and never shown again |
| **Hardware Description** | No | For example, NVIDIA RTX 3090 |

**Pricing and access**

| Field | Required | Rule |
|---|---|---|
| **Unit Type** | Filled in | Set by the task type |
| **Unit Size** | Yes | 1,000 or 1,000,000 units |
| **Price** | Yes | LLM has three prices: input tokens, cached input tokens and output tokens. Other types have one. A price can be zero |
| **Currency** | Yes | INR |
| **Tier** | Yes, one or more | Only active tiers are listed |

> [!TIP]
> Ask your implementation team for the exact endpoint address of each model. The platform tests the endpoint before it saves the service.

## How the price is applied

Charge = units used ÷ unit size × price.

**Example.** A translation service costs ₹20 for each 1,000,000 characters. A request with 50,000 characters costs ₹1.

## Next

[Publish the service](service-status.md) so institutions on its tiers can use it.

---

← [Service Management](README.md) &nbsp;|&nbsp; [Service registry](service-registry.md) →
