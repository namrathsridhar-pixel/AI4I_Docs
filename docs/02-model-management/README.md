[Home](../../README.md) › Model Management

# Model Management

The model registry is the list of every AI model the platform knows about. A model must be registered here before it can be offered as a service.

| | |
|---|---|
| **Who** | Adopter Admin and Moderator. Institution Admins can view |
| **Where** | **Catalog > Models** |
| **Before you start** | The model is already hosted and running |

## What do you want to do?

| Task | Page |
|---|---|
| Add a model to the platform | [Register a model](register-a-model.md) |
| Find a model or check its details | [View models](view-models.md) |
| Release a new version of a model | [Model versioning](model-versioning.md) |
| Retire a model, or bring it back | [Model status](model-status.md) |

## Model lifecycle

```mermaid
flowchart LR
  S([Register]) --> A([Active]):::ok
  A -->|Deprecate:<br/>no published service uses it| D([Deprecated]):::mute
  D -->|Activate| A
  class S start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

Registering a model does not make it available to institutions. Next, [create a service](../04-service-management/create-a-service.md) for it.

---

← [Model Hosting](../01-model-hosting/README.md) &nbsp;|&nbsp; [Register a model](register-a-model.md) →
