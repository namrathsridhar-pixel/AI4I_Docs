![AI4I Orchestrate functional documentation. The control layer for running AI as a reliable, shared and governed service.](docs/assets/hero.svg)

AI4I Orchestrate is the control layer that allows a nation, state or organisation to run AI as a reliable, shared and governed service. It sits between AI models and the applications that use them, and supports both LLM (large language) and NLP (language, speech and image) models.

## Where AI4I Orchestrate sits

![Where AI4I Orchestrate sits. AI model providers on the left publish AI services: sovereign LLMs, NLP, speech, vision and language detection. AI-powered applications on the right consume them: government portals, enterprise applications, domain solutions, third-party apps and custom integrations. AI4I Orchestrate is the control layer between them, with a unified control plane and operational services. It returns operational metrics to providers, and usage, logs and metrics to applications. It runs on shared AI infrastructure: compute, storage, network, security, and cloud or on-premises.](docs/assets/pic-overview.svg)

See its [eight functions](docs/00-introduction/README.md#functions), from the registration of models to monitoring.

## Functional flow

The six steps show how AI4I Orchestrate is set up and used, in order. Select a step to open it.

[![Step 1: Understand AI4I Orchestrate. Its functions, how access works, roles and key terms.](docs/assets/step-1.svg)](docs/00-introduction/README.md)

[Introduction](docs/00-introduction/README.md) &nbsp;·&nbsp; [How access works](docs/00-introduction/how-access-works.md) &nbsp;·&nbsp; [Roles and navigation](docs/00-introduction/roles-and-menu.md) &nbsp;·&nbsp; [Key terms](docs/00-introduction/key-terms.md)

[![Step 2: Plan and prepare. Readiness checklist and end-to-end setup.](docs/assets/step-2.svg)](docs/00-introduction/before-you-begin.md)

[Readiness checklist](docs/00-introduction/before-you-begin.md) &nbsp;·&nbsp; [End-to-end setup](docs/00-introduction/end-to-end-setup.md) &nbsp;·&nbsp; [Dependencies](docs/00-introduction/dependencies.md)

[![Step 3: Set up models, tiers and services. Register models, configure tiers, and create and publish services.](docs/assets/step-3.svg)](docs/02-model-management/README.md)

[Register a model](docs/02-model-management/register-a-model.md) &nbsp;·&nbsp; [Create a tier](docs/03-tier-management/create-a-tier.md) &nbsp;·&nbsp; [Create a service](docs/04-service-management/create-a-service.md)

[![Step 4: Onboard institutions. Create institutions, assign tiers and budgets, and manage users and roles.](docs/assets/step-4.svg)](docs/05-multi-tenancy/README.md)

[Onboard an institution](docs/05-multi-tenancy/onboard-an-institution.md) &nbsp;·&nbsp; [Assign tier and budget](docs/05-multi-tenancy/assign-tier-and-budget.md) &nbsp;·&nbsp; [Institution users](docs/05-multi-tenancy/institution-users.md) &nbsp;·&nbsp; [Roles and permissions](docs/08-rbac/README.md)

[![Step 5: Onboard applications. Create applications, issue API keys and configure service fallbacks.](docs/assets/step-5.svg)](docs/06-applications/README.md)

[Create an application](docs/06-applications/create-an-application.md) &nbsp;·&nbsp; [Create an API key](docs/07-api-key-management/create-an-api-key.md) &nbsp;·&nbsp; [Send a test request](docs/07-api-key-management/send-a-test-request.md) &nbsp;·&nbsp; [Service fallback](docs/06-applications/service-fallback.md)

[![Step 6: Monitor and track. Track usage, budgets and requests across institutions and applications.](docs/assets/step-6.svg)](docs/11-usage-dashboard/README.md)

[Usage Dashboard](docs/11-usage-dashboard/README.md) &nbsp;·&nbsp; [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) &nbsp;·&nbsp; [Logs Dashboard](docs/13-logs-dashboard/README.md)

## Manage and maintain

After setup, use these pages for day-to-day operations. To resolve an issue, see [Troubleshooting](docs/00-introduction/troubleshooting.md).

| Area | Tasks |
|---|---|
| **Institutions** | [Suspend, reactivate or deactivate](docs/05-multi-tenancy/institution-status.md) &nbsp;·&nbsp; [Change tier or budget](docs/05-multi-tenancy/assign-tier-and-budget.md#change-an-assignment) &nbsp;·&nbsp; [Manage users](docs/05-multi-tenancy/institution-users.md) |
| **Applications** | [Adjust budgets](docs/06-applications/edit-an-application.md) &nbsp;·&nbsp; [Configure service fallbacks](docs/06-applications/service-fallback.md) |
| **API keys** | [Edit](docs/07-api-key-management/edit-an-api-key.md) &nbsp;·&nbsp; [Rotate](docs/07-api-key-management/rotate-an-api-key.md) &nbsp;·&nbsp; [Revoke](docs/07-api-key-management/revoke-an-api-key.md) |
| **Tiers** | [Edit, or schedule a quota change](docs/03-tier-management/edit-a-tier.md) &nbsp;·&nbsp; [Deactivate or delete](docs/03-tier-management/tier-status.md) |
| **Models** | [Release a new version](docs/02-model-management/model-versioning.md) &nbsp;·&nbsp; [Deprecate or reactivate](docs/02-model-management/model-status.md) |
| **Services** | [Edit](docs/04-service-management/edit-a-service.md) &nbsp;·&nbsp; [Unpublish or delete](docs/04-service-management/service-status.md) |
| **Roles and profile** | [Change a role](docs/08-rbac/assign-roles.md) &nbsp;·&nbsp; [Update a profile](docs/14-orchestrate-portal/profile.md) &nbsp;·&nbsp; [Change a password](docs/14-orchestrate-portal/password-management.md) |

## Documentation by role

| Role | Recommended reading |
|---|---|
| **Admin** | [Readiness checklist](docs/00-introduction/before-you-begin.md) → [End-to-end setup](docs/00-introduction/end-to-end-setup.md) → [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) |
| **Moderator** | [Model Management](docs/02-model-management/README.md) → [Service Management](docs/04-service-management/README.md) → [Logs Dashboard](docs/13-logs-dashboard/README.md) |
| **Institution Admin** | [Account activation](docs/05-multi-tenancy/onboard-an-institution.md#procedure) → [Applications](docs/06-applications/README.md) → [API Key Management](docs/07-api-key-management/README.md) |
| **Usage Viewer** | [Usage Dashboard](docs/11-usage-dashboard/README.md) |
| **User** | [Playground](docs/14-orchestrate-portal/playground.md) → [Profile](docs/14-orchestrate-portal/profile.md) |

## Sections by function

| Function | Sections |
|---|---|
| **Register AI models** | [Model Hosting](docs/01-model-hosting/README.md) &nbsp;·&nbsp; [Model Management](docs/02-model-management/README.md) &nbsp;·&nbsp; [Service Management](docs/04-service-management/README.md) &nbsp;·&nbsp; [AI/ML Model types](docs/09-ai-ml-model-types/README.md) |
| **Onboard institutions** | [Multi Tenancy](docs/05-multi-tenancy/README.md) &nbsp;·&nbsp; [Applications](docs/06-applications/README.md) |
| **Allocate budget** | [Tier Management](docs/03-tier-management/README.md) |
| **Discover models** | [Orchestrate Portal](docs/14-orchestrate-portal/README.md) |
| **Authenticate** | [API Key Management](docs/07-api-key-management/README.md) &nbsp;·&nbsp; [RBAC](docs/08-rbac/README.md) |
| **Route** | [Model Inferencing and Serving](docs/10-model-inferencing-and-serving/README.md) |
| **Meter** | [Usage Dashboard](docs/11-usage-dashboard/README.md) |
| **Monitor** | [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) &nbsp;·&nbsp; [Logs Dashboard](docs/13-logs-dashboard/README.md) |

See the [full table of contents](SUMMARY.md) for every page, and [Documentation conventions](docs/00-introduction/documentation-conventions.md) for the flowchart legend and page structure.
