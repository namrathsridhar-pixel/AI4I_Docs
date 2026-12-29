[Home](../../README.md) › Service Management

# Service Management

A service makes a registered model available. It connects the model to its endpoint, sets the price and decides which tiers can use it. One model can have several services, for example one for each machine it runs on.

| | |
|---|---|
| **Who** | Adopter Admin. Moderators can edit, publish, unpublish and delete |
| **Where** | **Catalog > Services** |
| **Before you start** | An active model and at least one active tier |

## What do you want to do?

| Task | Page |
|---|---|
| Offer a model to institutions | [Create a service](create-a-service.md) |
| Find a service or check its settings | [Service registry](service-registry.md) |
| Publish, unpublish or delete a service | [Service status](service-status.md) |
| Change the endpoint, price or tiers | [Edit a service](edit-a-service.md) |

## Service lifecycle

```mermaid
flowchart LR
  C([Create]) --> U([Unpublished]):::mute
  U -->|Publish| P([Published]):::ok
  P -->|Unpublish| U
  U -->|Delete| D([Deleted]):::bad
  class C start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

---

← [Tier status](../03-tier-management/tier-status.md) &nbsp;|&nbsp; [Create a service](create-a-service.md) →
