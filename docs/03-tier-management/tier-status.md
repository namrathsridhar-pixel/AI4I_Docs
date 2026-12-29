[Home](../../README.md) › [Tier Management](README.md) › Tier status

# Tier status

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers**, in the **Actions** column |

## Status meaning

| Status | Can be mapped or assigned? | What it means |
|---|---|---|
| **Inactive** | No | Created but not yet made available |
| **Active** | Yes | In use, or ready to use |
| **Deactivated** | No | Taken out of use. Can be activated again or deleted |
| **Deleted** | No | Removed permanently |

## Status transitions

```mermaid
flowchart LR
  N([New tier]) --> I([Inactive]):::mute
  I -->|Activate| A([Active]):::ok
  A -->|Deactivate:<br/>nothing uses it| D([Deactivated]):::warn
  D -->|Activate| A
  D -->|Delete| X([Deleted]):::bad
  class N start
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

Every change asks for confirmation.

## Deactivate a tier

A tier can be deactivated only when no service and no institution uses it.

```mermaid
flowchart TB
  S([Start]) --> A[Click Deactivate]
  A --> B{Used by a service<br/>or an institution?}
  B -->|Yes| C[Cannot deactivate]:::warn
  C --> D[Move its services and<br/>institutions to another tier]
  D --> A
  B -->|No| E[Confirm]
  E --> F[Tier is Deactivated]:::warn
  F --> G{What next?}
  G -->|Bring it back| H[Activate]:::ok
  G -->|Remove it| I[Delete permanently]:::bad
  class S start
  class A,D,E step
  class B,G ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

> [!NOTE]
> Activating a deactivated tier sets its quota usage for the current month back to zero.

> [!IMPORTANT]
> Only a deactivated tier can be deleted, and deletion cannot be undone.

---

← [Edit a tier](edit-a-tier.md) &nbsp;|&nbsp; [Service Management](../04-service-management/README.md) →
