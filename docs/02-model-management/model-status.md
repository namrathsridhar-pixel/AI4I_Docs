[Home](../../README.md) › [Model Management](README.md) › Model status

# Model status

A model is either **Active** or **Deprecated**.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Models**, using the switch in the **Actions** column |

## Status meaning

| Status | What it means |
|---|---|
| **Active** | Services can be created for the model and published |
| **Deprecated** | No new services can be created for the model, and its existing services cannot be published |

## Status transitions

```mermaid
flowchart LR
  N([New model]) -->|Registration accepted| A([Active]):::ok
  A -->|Deprecate| D([Deprecated]):::mute
  D -->|Activate| A
  class N start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

| From | To | Condition |
|---|---|---|
| New | Active | Registration is accepted |
| Active | Deprecated | None of its services is published |
| Deprecated | Active | Fewer than 5 versions of the model are active (default limit) |

## Deprecate a model

```mermaid
flowchart TB
  S([Start]) --> A[Find the model in the list]
  A --> B{Any published<br/>service?}
  B -->|Yes| C[Switch is disabled.<br/>Unpublish its services first]:::warn
  C --> A
  B -->|No| D[Turn off the switch]
  D --> E{Confirm?}
  E -->|No| F([No change])
  E -->|Yes| G[Model is Deprecated]:::mute
  class S,F start
  class A,D step
  class B,E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

To bring a model back, turn the switch on and confirm. Its services stay unpublished until you publish them again.

> [!NOTE]
> A model with no services shows **NA** instead of a switch. It cannot be deprecated until it has at least one service.

---

← [Model versioning](model-versioning.md) &nbsp;|&nbsp; [Tier Management](../03-tier-management/README.md) →
