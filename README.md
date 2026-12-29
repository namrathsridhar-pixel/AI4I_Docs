![AI4I Orchestrate functional documentation. The control layer for running AI as a reliable, shared and governed service.](docs/assets/hero.svg)

AI4I Orchestrate is the control layer that allows a nation, state or organisation to run AI as a reliable, shared and governed service. It sits between AI models and the applications that use them, and supports both LLM (large language) and NLP (language, speech and image) models.

## Where AI4I Orchestrate sits

![Where AI4I Orchestrate sits. AI model providers on the left publish AI services: sovereign LLMs, NLP, speech, vision and language detection. AI-powered applications on the right consume them: government portals, enterprise applications, domain solutions, third-party apps and custom integrations. AI4I Orchestrate is the control layer between them, with a unified control plane and operational services. It returns operational metrics to providers, and usage, logs and metrics to applications. It runs on shared AI infrastructure: compute, storage, network, security, and cloud or on-premises.](docs/assets/pic-overview.svg)

See its [eight functions](docs/00-introduction/README.md#functions), from the registration of models to monitoring.

## Functional flow

The six steps show how AI4I Orchestrate is set up and used, in order. Select a step to open it.

[![Step 1: Understand AI4I Orchestrate. Its functions, how access works, roles and key terms.](docs/assets/step-1.svg)](docs/00-introduction/README.md)

[Introduction](docs/00-introduction/README.md) &nbsp;·&nbsp; [How access works](docs/00-introduction/01-how-access-works.md) &nbsp;·&nbsp; [Roles and navigation](docs/00-introduction/02-roles-and-menu.md) &nbsp;·&nbsp; [Key terms](docs/00-introduction/06-key-terms.md)

[![Step 2: Plan and prepare. Readiness checklist and end-to-end setup.](docs/assets/step-2.svg)](docs/00-introduction/03-before-you-begin.md)

[Readiness checklist](docs/00-introduction/03-before-you-begin.md) &nbsp;·&nbsp; [End-to-end setup](docs/00-introduction/04-end-to-end-setup.md) &nbsp;·&nbsp; [Dependencies](docs/00-introduction/05-dependencies.md)

[![Step 3: Set up models, tiers and services. Register models, configure tiers, and create and publish services.](docs/assets/step-3.svg)](docs/02-model-management/README.md)

[Register a model](docs/02-model-management/01-register-a-model.md) &nbsp;·&nbsp; [Create a tier](docs/03-tier-management/01-create-a-tier.md) &nbsp;·&nbsp; [Create a service](docs/04-service-management/01-create-a-service.md)

[![Step 4: Onboard institutions. Create institutions, assign tiers and budgets, and manage users and roles.](docs/assets/step-4.svg)](docs/05-multi-tenancy/README.md)

[Onboard an institution](docs/05-multi-tenancy/01-onboard-an-institution.md) &nbsp;·&nbsp; [Assign tier and budget](docs/05-multi-tenancy/02-assign-tier-and-budget.md) &nbsp;·&nbsp; [Institution users](docs/05-multi-tenancy/05-institution-users.md) &nbsp;·&nbsp; [Roles and permissions](docs/08-rbac/README.md)

[![Step 5: Onboard applications. Create applications, issue API keys and configure service fallbacks.](docs/assets/step-5.svg)](docs/06-applications/README.md)

[Create an application](docs/06-applications/01-create-an-application.md) &nbsp;·&nbsp; [Create an API key](docs/07-api-key-management/01-create-an-api-key.md) &nbsp;·&nbsp; [Send a test request](docs/07-api-key-management/02-send-a-test-request.md) &nbsp;·&nbsp; [Service fallback](docs/06-applications/03-service-fallback.md)

[![Step 6: Meter and monitor. Track requests, spend and service health, and receive email alerts.](docs/assets/step-6.svg)](docs/11-usage-dashboard/README.md)

[Usage Dashboard](docs/11-usage-dashboard/README.md) &nbsp;·&nbsp; [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) &nbsp;·&nbsp; [Logs Dashboard](docs/13-logs-dashboard/README.md) &nbsp;·&nbsp; [Platform monitoring](docs/14-orchestrate-portal/07-platform-monitoring.md)

## Manage and maintain

After setup, use these pages for day-to-day operations. To resolve an issue, see [Troubleshooting](docs/00-introduction/07-troubleshooting.md).

| Area | Tasks |
|---|---|
| **Institutions** | [Suspend, reactivate or deactivate](docs/05-multi-tenancy/04-institution-status.md) &nbsp;·&nbsp; [Change tier or budget](docs/05-multi-tenancy/02-assign-tier-and-budget.md#change-an-assignment) &nbsp;·&nbsp; [Manage users](docs/05-multi-tenancy/05-institution-users.md) |
| **Applications** | [Adjust budgets](docs/06-applications/02-edit-an-application.md) &nbsp;·&nbsp; [Configure service fallbacks](docs/06-applications/03-service-fallback.md) |
| **API keys** | [Edit](docs/07-api-key-management/03-edit-an-api-key.md) &nbsp;·&nbsp; [Rotate](docs/07-api-key-management/04-rotate-an-api-key.md) &nbsp;·&nbsp; [Revoke](docs/07-api-key-management/05-revoke-an-api-key.md) |
| **Tiers** | [Edit, or schedule a quota change](docs/03-tier-management/02-edit-a-tier.md) &nbsp;·&nbsp; [Deactivate or delete](docs/03-tier-management/03-tier-status.md) |
| **Models** | [Release a new version](docs/02-model-management/03-model-versioning.md) &nbsp;·&nbsp; [Deprecate or reactivate](docs/02-model-management/04-model-status.md) |
| **Services** | [Edit](docs/04-service-management/03-edit-a-service.md) &nbsp;·&nbsp; [Unpublish or delete](docs/04-service-management/04-service-status.md) |
| **Roles and profile** | [Change a role](docs/08-rbac/03-assign-roles.md) &nbsp;·&nbsp; [Update a profile](docs/14-orchestrate-portal/04-profile.md) &nbsp;·&nbsp; [Change a password](docs/14-orchestrate-portal/03-password-management.md) |

## Documentation by role

| Role | Recommended reading |
|---|---|
| **Adopter Admin** | [Readiness checklist](docs/00-introduction/03-before-you-begin.md) → [End-to-end setup](docs/00-introduction/04-end-to-end-setup.md) → [Models](docs/02-model-management/README.md) → [Tiers](docs/03-tier-management/README.md) → [Services](docs/04-service-management/README.md) → [Onboard an institution](docs/05-multi-tenancy/01-onboard-an-institution.md) → [Assign tier and budget](docs/05-multi-tenancy/02-assign-tier-and-budget.md) → [Usage Dashboard](docs/11-usage-dashboard/README.md) → [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) |
| **Moderator** | [Model Management](docs/02-model-management/README.md) → [Service Management](docs/04-service-management/README.md) → [Logs Dashboard](docs/13-logs-dashboard/README.md) |
| **Institution Admin** | [Account activation](docs/05-multi-tenancy/01-onboard-an-institution.md#procedure) → [Institution users](docs/05-multi-tenancy/05-institution-users.md) → [Applications](docs/06-applications/README.md) → [API Key Management](docs/07-api-key-management/README.md) → [Usage Dashboard](docs/11-usage-dashboard/README.md) → [Subscribe to alerts](docs/12-alerts-and-notifications/03-subscribe.md) |
| **Usage Viewer** | [Usage Dashboard](docs/11-usage-dashboard/README.md) |
| **User** | [Playground](docs/14-orchestrate-portal/05-playground.md) → [Profile](docs/14-orchestrate-portal/04-profile.md) |

## All sections

| No. | Section | Scope |
|---|---|---|
| 1 | [Model Hosting](docs/01-model-hosting/README.md) | Serving frameworks and hosting guidance |
| 2 | [Model Management](docs/02-model-management/README.md) | Model registration, versioning and status |
| 3 | [Tier Management](docs/03-tier-management/README.md) | Usage limits: quota and rate limit |
| 4 | [Service Management](docs/04-service-management/README.md) | Service endpoint, pricing, tiers and status |
| 5 | [Multi Tenancy](docs/05-multi-tenancy/README.md) | Onboarding institutions, users, tier and budget assignment, and audit logs |
| 6 | [Applications](docs/06-applications/README.md) | Onboarding applications, budget allocation and service fallbacks |
| 7 | [API Key Management](docs/07-api-key-management/README.md) | Creating, editing, rotating and revoking API keys |
| 8 | [RBAC](docs/08-rbac/README.md) | Roles, responsibilities and permissions |
| 9 | [AI/ML Model types](docs/09-ai-ml-model-types/README.md) | Supported task types and their units |
| 10 | [Model Inferencing and Serving](docs/10-model-inferencing-and-serving/README.md) | API gateway, authentication and configuration |
| 11 | [Usage Dashboard](docs/11-usage-dashboard/README.md) | Usage, budgets and spend across institutions, models, applications and API keys |
| 12 | [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) | Emails about quotas, budgets, tiers, API keys and service performance |
| 13 | [Logs Dashboard](docs/13-logs-dashboard/README.md) | Request logs and traces across all institutions |
| 14 | [Orchestrate Portal](docs/14-orchestrate-portal/README.md) | Sign-in, profile, playground, guides and monitoring |

See the [full table of contents](SUMMARY.md) for every page, and [Documentation conventions](docs/00-introduction/08-documentation-conventions.md) for the flowchart legend and page structure.
