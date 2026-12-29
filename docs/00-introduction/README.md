[Home](../../README.md) › Introduction

# Introduction

AI4I Orchestrate is the control layer that allows a nation, state or organisation to run AI as a reliable, shared and governed service. It sits between AI models and AI-powered applications, and supports both LLM (large language) and NLP (language, speech and image) models. Institutions use AI in a controlled and accountable way, with centralised governance, operational visibility and consumption oversight across all institutions and applications.

| | Without AI4I Orchestrate | With AI4I Orchestrate |
|---|---|---|
| **Model provider** | Gives access to its model separately to each institution or application | The model is registered and published as a service one time. Every institution whose tier includes the service can use it |
| **Application** | Needs a separate integration and separate credentials for each model provider | Connects to one API with one API key. To use another model of the same task type, it changes only the Service ID |
| **Nation or organisation** | Cannot see in one place who uses AI, how much is used and what it costs | Decides which services each institution can use, sets its limits and budget, and tracks usage and spend in one dashboard |

## Where AI4I Orchestrate sits

![Where AI4I Orchestrate sits. AI model providers on the left publish AI services: sovereign LLMs, NLP, speech, vision and other AI services. AI-powered applications on the right consume them: government portals, enterprise applications, domain solutions, third-party apps and custom integrations. AI4I Orchestrate is the control layer between them, with a unified control plane and operational services. It returns operational metrics to providers, and usage, logs and metrics to applications. It runs on shared AI infrastructure: compute, storage, network, security, and cloud or on-premises.](../assets/pic-overview.svg)

AI4I Orchestrate has two levels of access. The **adopter** governs AI4I Orchestrate, and each **institution** uses it within the limits the adopter sets.

## Challenges it addresses

| Challenge | How AI4I Orchestrate addresses it |
|---|---|
| **Fragmented model ecosystem**<br/>Models and serving frameworks come from different providers, with no central registry | One [registry](../02-model-management/README.md) to find, compare and use the available models |
| **Duplicated integration effort**<br/>Teams repeat the same integration, authentication, logging and cost tracking for each model | One API, one [API key](../07-api-key-management/README.md) and shared logging and metering for all [task types](../09-ai-ml-model-types/README.md) |
| **No central governance or usage visibility**<br/>AI access and consumption are not controlled or reported in one place | Central [roles](../08-rbac/README.md), [tiers](../03-tier-management/README.md) and budgets, and one [Usage Dashboard](../11-usage-dashboard/README.md) |
| **High entry barriers**<br/>Each organisation must solve integration, governance and operations before it can use AI | Institutions are [onboarded](../05-multi-tenancy/README.md) to models that are already hosted, priced and governed |

## Functions

![The eight functions of AI4I Orchestrate. Set up: 1 Register AI models, 2 Onboard institutions, 3 Allocate budget, 4 Discover models. For every request and in operation: 5 Authenticate, 6 Route, 7 Meter, 8 Monitor.](../assets/pic-functions.svg)

### 1. Register AI models

A central registry of the hosted AI models, including LLMs: details, versions and status.

| Capability | What it provides |
|---|---|
| **[Model registry](../02-model-management/README.md)** | One registry for LLM and NLP models, covering [11 task types](../09-ai-ml-model-types/README.md) such as text generation, translation, speech recognition and text extraction. Each model has a version and a status: Active or Deprecated |
| **[Service publishing](../04-service-management/README.md)** | Each model is offered as a service with its own endpoint, price and allowed tiers. The Admin or a Moderator publishes and unpublishes it |

### 2. Onboard institutions

Each institution is onboarded as an isolated tenant, with its own users, data, applications and configuration.

| Capability | What it provides |
|---|---|
| **[Multi Tenancy](../05-multi-tenancy/README.md)** | Each institution has its own users, applications, API keys, budget, usage data and logs. No institution can see the data of another |
| **[Applications](../06-applications/README.md)** | Each institution creates its applications and gives each one its own API keys |
| **[Audit log](../05-multi-tenancy/audit-logs.md)** | A record of each change to the status of an institution: who made it, when, and the reason |

### 3. Allocate budget

The adopter assigns each institution a tier and a budget. Each institution then allocates its budget to its own applications.

| Capability | What it provides |
|---|---|
| **[Tiers](../03-tier-management/README.md)** | A monthly quota for each task type, and a limit on requests per minute for each institution |
| **[Budgets](how-access-works.md)** | A spending limit at three levels: institution, application and API key. When an API key has used its budget, its requests are blocked |
| **[Pricing](../04-service-management/create-a-service.md)** | A price for each service, per 1K or 1M units of its task type, such as tokens, characters, audio minutes or images. LLM services have separate prices for input, cached input and output tokens |

### 4. Discover models

Users explore the available models and test their output before an application is connected to them.

| Capability | What it provides |
|---|---|
| **[Playground](../14-orchestrate-portal/playground.md)** | Users test each published service in the browser. These tests do not use any budget |
| **[Anonymous and guest access](../14-orchestrate-portal/anonymous-access.md)** | Selected services can be explored without a personal account, with a limited number of requests per hour |

### 5. Authenticate

The identity behind each request is verified, and its permissions and budget are checked.

| Capability | What it provides |
|---|---|
| **[API keys](../07-api-key-management/README.md)** | Each application authenticates with its own key. The key has permissions for selected task types, a budget and an expiry of up to 365 days. It can be rotated without downtime, or revoked immediately |
| **[Role-based access control](../08-rbac/README.md)** | Five predefined roles define what each user can see and do: Admin, Moderator, Usage Viewer, Institution Admin and User |
| **[Sign-in](../14-orchestrate-portal/authentication.md)** | Email and password, or single sign-on with a Google account if it is enabled for the deployment |

### 6. Route

Each request is sent to the selected model, within the tier and rate limit of the institution.

| Capability | What it provides |
|---|---|
| **[Request checks](how-access-works.md)** | The rate limit, quota and budget are checked before a request reaches a model. Requests above a limit are blocked |
| **[Service fallback](../06-applications/service-fallback.md)** | If a service is unavailable, its requests are sent to the fallback selected for the application: another published service of the same task type in the same tier. No change is required in the application |
| **[OpenAI-compatible API](../09-ai-ml-model-types/README.md#openai-compatible-endpoints)** | LLM and speech services accept requests in the OpenAI format. An existing application changes only the URL, the API key and the model name |

### 7. Meter

The usage of every request is recorded: who used which model, and how many tokens, characters, audio minutes or images were consumed.

| Capability | What it provides |
|---|---|
| **[Usage Dashboard](../11-usage-dashboard/README.md)** | Requests, success rate, consumption and spend across all institutions, with details for each institution, model, application and API key. An Institution Admin sees the same areas for their own institution |
| **[Usage alerts](../12-alerts-and-notifications/README.md)** | An email when a quota or budget reaches 70%, 80% or 90% (default values), and when it is exhausted |

### 8. Monitor

The health and performance of services are tracked through central dashboards.

| Capability | What it provides |
|---|---|
| **[Platform monitoring](../14-orchestrate-portal/platform-monitoring.md)** | Two Grafana dashboards for the Admin. One shows the latency, error rate and payload size of LLM requests. The other shows the CPU, memory and disk usage of each service |
| **[Logs and traces](../13-logs-dashboard/README.md)** | A searchable list of requests, with the status and duration of each processing stage. The Admin and Moderator see all institutions, and an Institution Admin sees their own |
| **[Alerts and notifications](../12-alerts-and-notifications/README.md)** | An email when the error rate or latency of a service reaches a threshold, when a tier, budget, quota or API key changes, and before an API key expires |

## Who adopts it

| Adopter | How AI4I Orchestrate is used |
|---|---|
| **AI infrastructure and service providers** | Host models on own, rented or external capacity and offer them to institutions, so that institutions do not need their own GPUs |
| **AI service aggregators** | Bring models from many external providers together behind one catalogue and one API |
| **Government programme owners** | Ministries, departments and agencies use AI in the programmes and citizen services they manage |
| **Multi-team enterprises** | Many teams use AI independently, with central governance and cost attribution |

## Outcomes for the adopter

| Outcome | Description |
|---|---|
| **Sustainability** | Budgets, spend and consumption are tracked across institutions, which supports cost control |
| **Growing AI ecosystem** | New model providers, models, institutions and applications are onboarded with minimal integration effort |
| **Inclusive AI access** | Institutions across sectors, languages and use cases use a broad range of models through one common layer |

## Design principles

| Principle | Description |
|---|---|
| **Microservices and API-first** | AI capabilities are available through standard APIs. Models and task types are modular and can be combined |
| **Interoperability** | Different models, serving frameworks and environments are supported. NLP models follow the ULCA specification, and LLMs follow the OpenAI specification |
| **Scalability by design** | The same approach applies as models, applications and institutions are added |
| **Context neutrality** | Operations are independent of the business context of each application |
| **Digital Public Good** | Designed for use across sectors, in line with Digital Public Good principles |

## In this section

| Page | Purpose |
|---|---|
| [How access works](how-access-works.md) | Understand the access model and the limits that apply to each request |
| [Roles and navigation](roles-and-menu.md) | Identify each role and its menu |
| [Readiness checklist](before-you-begin.md) | Confirm the prerequisites before setup |
| [End-to-end setup](end-to-end-setup.md) | Follow the full sequence, from model registration to the first request |
| [Dependencies](dependencies.md) | See what each component requires, and the effect of a change |
| [Key terms](key-terms.md) | Look up the definition of a term |
| [Troubleshooting](troubleshooting.md) | Find an issue and its resolution |
| [Documentation conventions](documentation-conventions.md) | Interpret the flowcharts, screens and page structure |

---

[How access works](how-access-works.md) →
