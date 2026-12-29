[Home](../../README.md) › [Applications](README.md) › Service fallback

# Service fallback

A service fallback keeps an application running when its main service has a problem. You choose a primary service and a backup, and requests move to the backup automatically.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Applications** tab, then **Service fallbacks** |

## How it works

```mermaid
flowchart TB
  A([Request]) --> B[Primary service]
  B --> C{Did it respond?}
  C -->|Yes| D([Response returned]):::ok
  C -->|Timed out, unreachable<br/>or server error| E[Fallback service]
  E --> F{Did it respond?}
  F -->|Yes| D
  F -->|No| G([Error returned]):::bad
  class A start
  class B,E step
  class C,F ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

The fallback applies to every API key of the application. No change is needed in the application itself.

## Rules for a pair

Both services must be:

- published
- included in the institution's tier
- of the same model task type.

> [!NOTE]
> If the fallback uses a different model, the portal warns that output may differ. Choose one whose output suits your application.

## When a fallback is not used

- The request itself was wrong, for example a missing field.
- The primary service was unpublished or removed from the tier.

If a saved fallback is no longer available, the portal marks it. Remove or replace it before saving other changes.

To see how often fallbacks are used, open [Usage Dashboard > Applications](../11-usage-dashboard/applications.md).

---

← [Edit an application](edit-an-application.md) &nbsp;|&nbsp; [API Key Management](../07-api-key-management/README.md) →
