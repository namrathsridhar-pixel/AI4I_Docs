[Home](../../README.md) › [Model Management](README.md) › Model versioning

# Model versioning

To release a new version, register the model again with the **same name** and a **new version number**.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Models > Create Model** |

## How versions behave

- Each version has its own Model ID, its own row and its own services.
- Adding a version does not change the earlier ones. Several can be active together.
- By default, up to 5 versions of a model can be active at once.
- A new version needs its own service. That service has a new Service ID, so applications must switch to it.

## Moving from one version to the next

```mermaid
flowchart TB
  S([v1.0 is Active and in use]) --> A[Register v2.0 with the same name]
  A --> B{Accepted?}
  B -->|No| C[Version already exists,<br/>or 5 versions are active]:::bad
  C --> A
  B -->|Yes| D[v2.0 is Active.<br/>v1.0 is unchanged]:::ok
  D --> E[Create and publish<br/>a service for v2.0]
  E --> F[Applications switch to<br/>the new Service ID]
  F --> G{Retire v1.0?}
  G -->|No| H([Both versions stay available])
  G -->|Yes| I[Unpublish all v1.0 services]
  I --> J[Deprecate v1.0]
  J --> K([Only v2.0 is available])
  class S,H,K start
  class A,E,F,I,J step
  class B,G ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

> [!TIP]
> Keep both versions published while applications move over. Unpublish the old service only when nothing is calling it. The [Logs Dashboard](../13-logs-dashboard/README.md) shows which services are still in use.

---

← [View models](view-models.md) &nbsp;|&nbsp; [Model status](model-status.md) →
