[Home](../../README.md) › Introduction

# Introduction

AI4I Orchestrate is the control layer that allows a nation, state or organisation to run AI as a reliable, shared and governed service. It sits between AI models and the applications that use them. Institutions can use AI in a controlled and accountable way, while the adopter keeps central control of access, usage and spending.

AI4I Orchestrate has two levels of access. The **adopter** governs the platform, and each **institution** uses it within the limits the adopter sets.

![AI4I Orchestrate sits between applications and AI models. Applications send requests with an API key. AI4I Orchestrate checks access and limits, routes the request to the published model service, and records usage and spending.](../assets/pic-platform.svg)

## Capabilities

### Centralised governance

| Capability | What the platform provides |
|---|---|
| **[Model registry](../02-model-management/README.md)** | One registry for the models of [11 task types](../09-ai-ml-model-types/README.md), including LLM, translation, speech and OCR. Each model has a version and a status: Active or Deprecated |
| **[Service publishing](../04-service-management/README.md)** | Each model is offered as a service with its own endpoint, price and allowed tiers. The Admin or a Moderator publishes and unpublishes it |
| **[Multi Tenancy](../05-multi-tenancy/README.md)** | Each institution has its own users, applications, API keys, budget, usage data and logs. No institution can see the data of another |
| **[Role-based access control](../08-rbac/README.md)** | Five predefined roles define what each user can see and do: Admin, Moderator, Usage Viewer, Institution Admin and User |
| **[API keys](../07-api-key-management/README.md)** | Each application authenticates with its own key. The key has permissions for selected task types, a budget and an expiry of up to 365 days. It can be rotated without downtime, or revoked immediately |

### Usage limits and availability

| Capability | What the platform provides |
|---|---|
| **[Tiers](../03-tier-management/README.md)** | A monthly quota for each task type, and a limit on requests per minute for each institution. Requests above a limit are blocked |
| **[Service fallback](../06-applications/service-fallback.md)** | If a service is unavailable, requests are sent to a second service of the same task type. No change is required in the application |

### Consumption oversight

| Capability | What the platform provides |
|---|---|
| **[Pricing](../04-service-management/create-a-service.md)** | A price for each service, per 1K or 1M units. LLM services have separate prices for input, cached input and output tokens |
| **[Budgets](how-access-works.md)** | A spending limit at three levels: institution, application and API key. When a budget is exhausted, requests are blocked |
| **[Usage Dashboard](../11-usage-dashboard/README.md)** | Requests, success rate, consumption and spend across all institutions, with details for each institution, model, application and API key |

### Operational visibility

| Capability | What the platform provides |
|---|---|
| **[Alerts and notifications](../12-alerts-and-notifications/README.md)** | Emails when a quota or budget reaches 70%, 80% or 90% (default values), when error rate or latency exceeds a threshold, and when a tier, budget or API key changes |
| **[Logs and traces](../13-logs-dashboard/README.md)** | A searchable list of the requests of all institutions, with the status and duration of each processing stage |
| **[Platform monitoring](../14-orchestrate-portal/platform-monitoring.md)** | Grafana dashboards for the whole platform: latency, error rate, payload size, and CPU, memory and disk usage by service |
| **[Audit log](../05-multi-tenancy/audit-logs.md)** | A record of each change to the status of an institution: who made it, when, and the reason |

## In this section

| Page | Purpose |
|---|---|
| [How access works](how-access-works.md) | Understand the access model and the limits that apply to each request |
| [Roles and navigation](roles-and-menu.md) | Identify each role and its menu |
| [Readiness checklist](before-you-begin.md) | Confirm the prerequisites for implementation |
| [End-to-end setup](end-to-end-setup.md) | Follow the full sequence, from model registration to the first request |
| [Dependencies](dependencies.md) | See what each component requires, and the effect of a change |
| [Key terms](key-terms.md) | Look up the definition of a term |
| [Troubleshooting](troubleshooting.md) | Find an issue and its resolution |
| [Documentation conventions](documentation-conventions.md) | Interpret the flowcharts, screens and page structure |

---

[How access works](how-access-works.md) →
