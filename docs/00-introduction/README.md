[Home](../../README.md) › Introduction

# Introduction

AI4I Orchestrate is the control layer that allows a nation, state or organisation to run AI as a reliable, shared and governed service. It sits between AI models and the applications that use them, and supports both LLM (large language) and NLP (language, speech and image) models.

It has two levels of access. The **adopter** governs AI4I Orchestrate: it registers the models, onboards institutions and sets their limits. Each **institution** connects its applications to the models within those limits.

## Where AI4I Orchestrate sits

![Where AI4I Orchestrate sits. AI model providers on the left publish AI services: sovereign LLMs, NLP, speech, vision and language detection. AI-powered applications on the right consume them: government portals, enterprise applications, domain solutions, third-party apps and custom integrations. AI4I Orchestrate is the control layer between them, with a unified control plane and operational services. It returns operational metrics to providers, and usage, logs and metrics to applications. It runs on shared AI infrastructure: compute, storage, network, security, and cloud or on-premises.](../assets/pic-overview.svg)

## What changes

| | Without AI4I Orchestrate | With AI4I Orchestrate |
|---|---|---|
| **Model provider** | Gives access to its model separately to each institution or application | The model is registered and published as a service one time. Every institution whose tier includes the service can use it |
| **Application** | Needs a separate integration and separate credentials for each model provider | Connects to one API with one API key. To use another model of the same task type, it changes only the Service ID |
| **Nation or organisation** | Cannot see in one place who uses AI, how much is used and what it costs | Decides which services each institution can use, sets its limits and budget, and tracks usage and spend in one dashboard |

## Functions

![The eight functions of AI4I Orchestrate. Set up: 1 Register AI models, 2 Onboard institutions, 3 Allocate budget, 4 Discover models. For every request and in operation: 5 Authenticate, 6 Route, 7 Meter, 8 Monitor.](../assets/pic-functions.svg)

| Function | Read more |
|---|---|
| **1. Register AI models** | [Models](../02-model-management/README.md) &nbsp;·&nbsp; [Services](../04-service-management/README.md) |
| **2. Onboard institutions** | [Multi Tenancy](../05-multi-tenancy/README.md) &nbsp;·&nbsp; [Applications](../06-applications/README.md) |
| **3. Allocate budget** | [Tiers](../03-tier-management/README.md) &nbsp;·&nbsp; [Budget](../05-multi-tenancy/02-assign-tier-and-budget.md) |
| **4. Discover models** | [Playground](../14-orchestrate-portal/05-playground.md) |
| **5. Authenticate** | [API keys](../07-api-key-management/README.md) &nbsp;·&nbsp; [Roles](../08-rbac/README.md) |
| **6. Route** | [How access works](01-how-access-works.md) &nbsp;·&nbsp; [Service fallback](../06-applications/03-service-fallback.md) |
| **7. Meter** | [Usage Dashboard](../11-usage-dashboard/README.md) |
| **8. Monitor** | [Logs](../13-logs-dashboard/README.md) &nbsp;·&nbsp; [Alerts & Notifications](../12-alerts-and-notifications/README.md) &nbsp;·&nbsp; [Platform monitoring](../14-orchestrate-portal/07-platform-monitoring.md) |

## In this section

| Page | Purpose |
|---|---|
| [How access works](01-how-access-works.md) | Understand the access model and the limits that apply to each request |
| [Roles and navigation](02-roles-and-menu.md) | Identify each role and its menu |
| [Readiness checklist](03-before-you-begin.md) | Confirm the prerequisites before setup |
| [End-to-end setup](04-end-to-end-setup.md) | Follow the full sequence, from model registration to the first request |
| [Dependencies](05-dependencies.md) | See what each component requires, and the effect of a change |
| [Key terms](06-key-terms.md) | Look up the definition of a term |
| [Troubleshooting](07-troubleshooting.md) | Find an issue and its resolution |
| [Documentation conventions](08-documentation-conventions.md) | Interpret the flowcharts, screens and page structure |

---

[How access works](01-how-access-works.md) →
