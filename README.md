![AI4I Orchestrate functional documentation. The control layer for running AI as reliable and governed infrastructure.](docs/assets/hero.svg)

AI4I Orchestrate enables a nation, state or organisation to run AI as reliable and governed infrastructure. It operates between AI models and the applications that use them. An **adopter** hosts the models and governs their use. **Institutions** consume those models in their applications, within defined limits on access, usage and spending.

## Platform overview

![AI4I Orchestrate sits between applications and AI models. Applications send requests with an API key. AI4I Orchestrate verifies access and limits, routes the request to the published model service, and records usage and spending.](docs/assets/pic-platform.svg)

## Implementation path

Complete the six steps in order. Select a step to open it.

[![Step 1: Understand the platform. Architecture, access model, roles and terminology.](docs/assets/step-1.svg)](docs/00-introduction/README.md)

[Introduction](docs/00-introduction/README.md) &nbsp;·&nbsp; [How access works](docs/00-introduction/how-access-works.md) &nbsp;·&nbsp; [Roles and navigation](docs/00-introduction/roles-and-menu.md) &nbsp;·&nbsp; [Key terms](docs/00-introduction/key-terms.md)

[![Step 2: Prepare the implementation. Prerequisites, readiness checklist and the end-to-end sequence.](docs/assets/step-2.svg)](docs/00-introduction/before-you-begin.md)

[Readiness checklist](docs/00-introduction/before-you-begin.md) &nbsp;·&nbsp; [End-to-end setup](docs/00-introduction/end-to-end-setup.md)

[![Step 3: Configure the AI service catalogue. Register models, define tiers and publish priced services.](docs/assets/step-3.svg)](docs/02-model-management/README.md)

[Register a model](docs/02-model-management/register-a-model.md) &nbsp;·&nbsp; [Create a tier](docs/03-tier-management/create-a-tier.md) &nbsp;·&nbsp; [Create a service](docs/04-service-management/create-a-service.md)

[![Step 4: Onboard institutions. Create institutions, assign tiers and budgets, and manage users and roles.](docs/assets/step-4.svg)](docs/05-multi-tenancy/README.md)

[Onboard an institution](docs/05-multi-tenancy/onboard-an-institution.md) &nbsp;·&nbsp; [Assign tier and budget](docs/05-multi-tenancy/assign-tier-and-budget.md) &nbsp;·&nbsp; [Institution users](docs/05-multi-tenancy/institution-users.md) &nbsp;·&nbsp; [Roles and permissions](docs/08-rbac/README.md)

[![Step 5: Enable applications. Create applications, issue API keys and configure service fallbacks.](docs/assets/step-5.svg)](docs/06-applications/README.md)

[Create an application](docs/06-applications/create-an-application.md) &nbsp;·&nbsp; [Create an API key](docs/07-api-key-management/create-an-api-key.md) &nbsp;·&nbsp; [Service fallback](docs/06-applications/service-fallback.md)

[![Step 6: Monitor and govern. Track usage and spending, configure alerts and analyse requests.](docs/assets/step-6.svg)](docs/11-usage-dashboard/README.md)

[Usage Dashboard](docs/11-usage-dashboard/README.md) &nbsp;·&nbsp; [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) &nbsp;·&nbsp; [Logs Dashboard](docs/13-logs-dashboard/README.md)

## Documentation by role

| Role | Responsibility | Recommended reading |
|---|---|---|
| **Executive or programme sponsor** | Oversight of the implementation | [Introduction](docs/00-introduction/README.md) → [How access works](docs/00-introduction/how-access-works.md) → [Usage Dashboard](docs/11-usage-dashboard/README.md) |
| **Adopter Admin** | Platform governance and operations | [Readiness checklist](docs/00-introduction/before-you-begin.md) → [End-to-end setup](docs/00-introduction/end-to-end-setup.md) → [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) |
| **Moderator** | Model and service administration | [Model Management](docs/02-model-management/README.md) → [Service Management](docs/04-service-management/README.md) → [Logs Dashboard](docs/13-logs-dashboard/README.md) |
| **Institution Admin** | Institution, application and API key administration | [Account activation](docs/05-multi-tenancy/onboard-an-institution.md#procedure) → [Applications](docs/06-applications/README.md) → [API Key Management](docs/07-api-key-management/README.md) |
| **Usage Viewer** | Usage and spending analysis | [Usage Dashboard](docs/11-usage-dashboard/README.md) |

## All sections

| No. | Section | Scope |
|---|---|---|
| 1 | [Model Hosting](docs/01-model-hosting/README.md) | Serving frameworks and hosting guidance |
| 2 | [Model Management](docs/02-model-management/README.md) | Model registration, versioning and status |
| 3 | [Tier Management](docs/03-tier-management/README.md) | Usage limits: quota and rate limit |
| 4 | [Service Management](docs/04-service-management/README.md) | Priced services, tier mapping and publication |
| 5 | [Multi Tenancy](docs/05-multi-tenancy/README.md) | Institution onboarding, users, isolation, budgets and audit logs |
| 6 | [Applications](docs/06-applications/README.md) | Application registration, budget allocation and service fallback |
| 7 | [API Key Management](docs/07-api-key-management/README.md) | API key creation, rotation and revocation |
| 8 | [RBAC](docs/08-rbac/README.md) | Roles, permissions and access control |
| 9 | [AI/ML Model types](docs/09-ai-ml-model-types/README.md) | Supported task types and their units |
| 10 | [Model Inferencing and Serving](docs/10-model-inferencing-and-serving/README.md) | API gateway, authentication and configuration |
| 11 | [Usage Dashboard](docs/11-usage-dashboard/README.md) | Usage, performance and spending reports |
| 12 | [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) | Thresholds, recipients and email delivery |
| 13 | [Logs Dashboard](docs/13-logs-dashboard/README.md) | Request logs and traces |
| 14 | [Orchestrate Portal](docs/14-orchestrate-portal/README.md) | Sign-in, profile, playground, guides and monitoring |

See the [full table of contents](SUMMARY.md) for every page, and [Documentation conventions](docs/00-introduction/documentation-conventions.md) for the flowchart legend and page structure.
