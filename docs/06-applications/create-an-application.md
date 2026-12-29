[Home](../../README.md) › [Applications](README.md) › Create an application

# Create an application

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Applications** tab > **Create Application** |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A[Click Create Application]
  A --> B[Enter the name and,<br/>if needed, a budget %]
  B --> C{Name is unique in<br/>the institution?}
  C -->|No| D[Name error]:::bad
  D --> B
  C -->|Yes| E{Budget % entered?}
  E -->|Yes| F{All applications<br/>at 100% or less?}
  F -->|No| G[Allocation error]:::bad
  G --> B
  F -->|Yes| H[Application created]:::ok
  E -->|No| I[No API key can be created<br/>until a budget is set]:::warn
  I --> H
  H --> J{Set up a<br/>service fallback?}
  J -->|Skip for now| K([Done])
  J -->|Configure fallbacks| L[Choose a primary and<br/>a fallback service]
  L --> M[Fallback saved]:::ok
  M --> K
  class S,K start
  class A,B,L step
  class C,E,F,J ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Fields

| Field | Required | Rule |
|---|---|---|
| **Application Name** | Yes | Up to 255 characters. Unique in the institution |
| **Description** | No | Up to 500 characters |
| **Domain** | No | For example, citizen-services.gov.in |
| **Budget Allocation** | No | A percentage of the institution's budget |

> [!IMPORTANT]
> You can create an application without a budget and add one later. But you cannot create an API key for it until it has one.

## Next

[Create an API key](../07-api-key-management/create-an-api-key.md) for the application.

---

← [Applications](README.md) &nbsp;|&nbsp; [Edit an application](edit-an-application.md) →
