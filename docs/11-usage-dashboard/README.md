[Home](../../README.md) › Usage Dashboard

# Usage Dashboard

The Usage Dashboard shows how much the platform is used, how well requests are served and how budgets are being spent.

| | |
|---|---|
| **Who** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: their own |
| **Where** | **Monitor > Usage** |

## Two views

**Adopter Admin and Usage Viewer**

![Layout of the usage dashboard for the Adopter Admin](../assets/usage-dashboard-adopter.svg)

**Institution Admin**

![Layout of the usage dashboard for the Institution Admin](../assets/usage-dashboard-institution.svg)

*Sample layouts. Your portal shows live figures.*

## What each part answers

| Part | Question it answers | Adopter view | Institution view |
|---|---|---|---|
| [Key metrics](key-metrics.md) | How is the platform growing? | Yes | - |
| [Institutions](institutions.md) | Who is using it, and are requests succeeding? | **Institution** tab | **Overview** tab |
| [Model](model.md) | Which models are used most? | Yes | Yes |
| [Budget](budget.md) | Who is spending, and who is close to the limit? | Yes | Yes |
| [Applications](applications.md) | Which applications are active and healthy? | Yes | Yes |

## Drill down

```mermaid
flowchart LR
  A[Budget tab]:::step --> B[Institution] --> C[Application] --> D[API keys]
  E[Model tab]:::step --> F[Model] --> G[Services and tokens]
  H[Applications tab]:::step --> I[Application] --> J[Request performance<br/>and API keys]
  class B,C,D,F,G,I,J mute
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Filters

| Filter | Options |
|---|---|
| **Date range** | Today (default), Yesterday, Last 7 Days, Last 30 Days, Custom Range |
| **Institution** | All institutions, or one. Adopter view only |

## What is counted

- Requests made with an API key are counted.
- Trying a service in the Playground is free and is not counted.
- Requests refused before they reach a service, for example because of an invalid key or a used-up budget, are not counted.

---

← [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) &nbsp;|&nbsp; [Key metrics](key-metrics.md) →
