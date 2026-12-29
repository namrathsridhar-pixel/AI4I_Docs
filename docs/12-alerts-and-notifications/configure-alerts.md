[Home](../../README.md) › [Alerts & Notifications](README.md) › Configure

# Configure

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Govern > Alerts & Notifications** |

## Flow

```mermaid
flowchart TB
  S([Start]) --> A{Which area?}
  A -->|Metering| B{Which tab?}
  B -->|Notifications Catalog| C[Set the scope]
  B -->|Alerts Catalog| D[Set the scope]
  D --> E[Turn thresholds on<br/>and edit their values]
  C --> F[Choose whether you<br/>also get a copy]
  E --> F
  A -->|Monitoring| G[Turn thresholds on<br/>and edit their values]
  G --> H[Choose who receives it]
  F --> I[Click Submit]
  H --> I
  I --> J{Any item moved from<br/>Global to Institution?}
  J -->|Yes| K[Confirm: every institution<br/>is unsubscribed]:::warn
  J -->|No| L[Saved]:::ok
  K --> L
  class S start
  class C,D,E,F,G,H,I step
  class A,B,J ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Thresholds

- Each alert has three thresholds. You can edit each value and switch it on or off, but not add more.
- Quota and budget thresholds are whole percentages from 1 to 99, with no duplicates.
- An alert is sent only for thresholds that are on.

## Recipients

| Area | Who can receive it | Default |
|---|---|---|
| **Metering, global scope** | Institution Admins always. The Adopter Admin's copy is optional | Adopter copy is off |
| **Metering, institution scope** | Institutions that subscribe | No Adopter copy |
| **Monitoring** | Adopter Admin, Moderator or both | None selected |

> [!IMPORTANT]
> A monitoring alert needs both a threshold that is on **and** a recipient. Without both, nothing is sent.

## Scope

- Moving an item from Global to Institution unsubscribes every institution. Each one must opt in again.
- **Key Rotated** is always global.
- **Grace Period Ending** and **API Key Expiring** are sent automatically and are not shown on this page.

Search by name or filter by scope to find an item. Email is the only delivery channel.

---

← [Alert and notification catalogue](alert-catalogue.md) &nbsp;|&nbsp; [Subscribe](subscribe.md) →
