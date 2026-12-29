[Home](../../README.md) › [Introduction](README.md) › How access works

# How access works

Most rules in Orchestrate follow from one chain. Each step sets a limit for the step after it.

![The access chain from model to API key](../assets/access-chain.svg)

| Step | What it is | What it controls |
|---|---|---|
| **Model** | A hosted AI model registered on the platform | What can be offered |
| **Tier** | A named set of usage limits | Monthly quota per task type, and the rate limit in requests per minute (RPM) |
| **Service** | A model connected to its endpoint, with a price and one or more tiers | What can be called, and what it costs |
| **Institution** | An organisation with one tier and one budget | Which services it can use, and its total spend |
| **Application** | A solution built by the institution | Its share of the institution's budget |
| **API key** | The credential an application uses | Its share of the application's budget, and the task types it can call |

## When can an API key call a service?

All of these must be true:

1. The service is **published**.
2. The service is mapped to the **institution's tier**.
3. The key has **permission** for the service's task type.
4. The institution's budget period is current, and there is **budget** left.
5. There is **quota** left this month for that task type.

```mermaid
flowchart TB
  A([Request with an API key]) --> B{Key active?}
  B -->|No| X1[Refused]:::bad
  B -->|Yes| C{Permission for<br/>the task type?}
  C -->|No| X2[Refused]:::bad
  C -->|Yes| D{Budget and<br/>quota left?}
  D -->|No| X3[Refused]:::bad
  D -->|Yes| E{Service published and<br/>in the tier?}
  E -->|No| X4[Refused]:::bad
  E -->|Yes| F([Service responds]):::ok
  class A start
  class B,C,D,E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

> [!NOTE]
> Budget and quota are independent. Budget limits money and does not reset each month. Quota limits usage and resets on the 1st of each month.

---

← [Introduction](README.md) &nbsp;|&nbsp; [End-to-end setup](end-to-end-setup.md) →
