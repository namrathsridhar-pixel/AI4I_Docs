[Home](../../README.md) › [Service Management](README.md) › Service status

# Service status

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Services**, in the **Actions** column |

## Status meaning

| Status | Can institutions call it? |
|---|---|
| **Unpublished** | No. Every new service starts here |
| **Published** | Yes, if their tier includes it |
| **Deleted** | No. Removed permanently |

## Status transitions

```mermaid
flowchart LR
  N([New service]) --> U([Unpublished]):::mute
  U -->|Publish:<br/>its model is Active| P([Published]):::ok
  P -->|Unpublish| U
  U -->|Delete| D([Deleted]):::bad
  class N start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

| Action | Condition | Effect |
|---|---|---|
| **Publish** | The model is Active | Institutions on its tiers can call it |
| **Unpublish** | None | Calls are refused from the next request |
| **Delete** | The service is Unpublished | Permanent. Its name and Service ID cannot be used again |

Every action asks for confirmation.

## Delete a service

```mermaid
flowchart TB
  S([Start]) --> A[Click Delete and confirm]
  A --> B{Is it published?}
  B -->|Yes| C[Refused.<br/>Unpublish it first]:::warn
  C --> D[Unpublish and confirm]
  D --> A
  B -->|No| E[Service deleted]:::bad
  class S start
  class A,D step
  class B ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

> [!IMPORTANT]
> Unpublishing stops access at once for every application that uses the service. If an application has a [service fallback](../06-applications/service-fallback.md), the fallback does **not** take over for an unpublished service.

---

← [Service registry](service-registry.md) &nbsp;|&nbsp; [Edit a service](edit-a-service.md) →
