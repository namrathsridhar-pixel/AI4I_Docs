[Home](../../README.md) › [Introduction](README.md) › End-to-end setup

# End-to-end setup

This is the full path from a new deployment to an application's first request. Follow it in order: each step needs the one before it.

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 26}}}}%%
flowchart TB
  subgraph AA["Adopter Admin"]
    direction TB
    A1[Register a model] --> A2[Create and activate a tier]
    A2 --> A3[Create a service:<br/>endpoint, price, tier]
    A3 --> A4[Publish the service]
    A4 --> A5[Create the institution]
  end
  subgraph IC["Institution contact"]
    direction TB
    B1[Open the email and<br/>set a password] --> B2[Institution becomes Active]:::ok
  end
  subgraph AB["Adopter Admin "]
    direction TB
    C1[Assign tier,<br/>budget and dates]
  end
  subgraph IA["Institution Admin"]
    direction TB
    D1[Create an application<br/>with a budget share] --> D2[Create an API key]
    D2 --> D3[Application sends<br/>its first request]:::ok
  end
  A5 --> B1
  B2 --> C1
  C1 --> D1
  class A1,A2,A3,A4,A5,B1,C1,D1,D2 step
  style AA fill:#F8FAFC,stroke:#94A3B8,color:#111827
  style IC fill:#F8FAFC,stroke:#94A3B8,color:#111827
  style AB fill:#F8FAFC,stroke:#94A3B8,color:#111827
  style IA fill:#F8FAFC,stroke:#94A3B8,color:#111827
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

| # | Step | Who | Page |
|---|---|---|---|
| 1 | Register a model | Adopter Admin | [Register a model](../02-model-management/register-a-model.md) |
| 2 | Create and activate a tier | Adopter Admin | [Create a tier](../03-tier-management/create-a-tier.md) |
| 3 | Create and publish a service | Adopter Admin | [Create a service](../04-service-management/create-a-service.md) |
| 4 | Create the institution | Adopter Admin | [Onboard an institution](../05-multi-tenancy/onboard-an-institution.md) |
| 5 | Set a password from the email | Institution contact | [Onboard an institution](../05-multi-tenancy/onboard-an-institution.md) |
| 6 | Assign a tier and budget | Adopter Admin | [Assign tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) |
| 7 | Create an application | Institution Admin | [Create an application](../06-applications/create-an-application.md) |
| 8 | Create an API key | Institution Admin | [Create an API key](../07-api-key-management/create-an-api-key.md) |

## After setup

- Follow usage and spending in the [Usage Dashboard](../11-usage-dashboard/README.md).
- Turn on [alerts](../12-alerts-and-notifications/README.md). Alert thresholds are off until you switch them on.
- Look into individual requests in the [Logs Dashboard](../13-logs-dashboard/README.md).

---

← [How access works](how-access-works.md) &nbsp;|&nbsp; [Roles and menu](roles-and-menu.md) →
