# AI4I Orchestrate documentation

AI4I Orchestrate is the control layer that lets a nation, state or organisation run AI as reliable and governed infrastructure. An **adopter** hosts AI models. **Institutions** use them in their own applications, within clear limits on access, usage and spending.

This documentation explains what the platform does, who does what, and how each task works.

![AI4I Orchestrate sits between applications and AI models. Applications send requests with an API key. AI4I Orchestrate checks access and limits, sends the request to the right model service, and records usage and spending.](docs/assets/pic-platform.svg)

## Start here

| You are | Follow this path |
|---|---|
| **New to the platform** | [Introduction](docs/00-introduction/README.md) → [How access works](docs/00-introduction/how-access-works.md) → [Roles and menu](docs/00-introduction/roles-and-menu.md) |
| **An Adopter Admin** | [Before you begin](docs/00-introduction/before-you-begin.md) → [End-to-end setup](docs/00-introduction/end-to-end-setup.md) → [Usage Dashboard](docs/11-usage-dashboard/README.md) |
| **An Institution Admin** | [Activate your account](docs/05-multi-tenancy/onboard-an-institution.md#steps) → [Sign in](docs/14-orchestrate-portal/authentication.md) → [Create an application](docs/06-applications/create-an-application.md) → [Create an API key](docs/07-api-key-management/create-an-api-key.md) → [Add users](docs/05-multi-tenancy/institution-users.md) → [Follow usage](docs/11-usage-dashboard/README.md) |

Looking for a word? See [Key terms](docs/00-introduction/key-terms.md).

## All sections

| # | Section | Pages |
|---|---|---|
| 1 | [Model Hosting](docs/01-model-hosting/README.md) | Recommended model serving frameworks · Hosting playbook and user guide |
| 2 | [Model Management](docs/02-model-management/README.md) | [Register a model](docs/02-model-management/register-a-model.md) · [View models](docs/02-model-management/view-models.md) · [Model versioning](docs/02-model-management/model-versioning.md) · [Model status](docs/02-model-management/model-status.md) |
| 3 | [Tier Management](docs/03-tier-management/README.md) | [Create a tier](docs/03-tier-management/create-a-tier.md) · [Edit a tier](docs/03-tier-management/edit-a-tier.md) · [Tier status](docs/03-tier-management/tier-status.md) |
| 4 | [Service Management](docs/04-service-management/README.md) | [Create a service](docs/04-service-management/create-a-service.md) · [Service registry](docs/04-service-management/service-registry.md) · [Service status](docs/04-service-management/service-status.md) · [Edit a service](docs/04-service-management/edit-a-service.md) |
| 5 | [Multi Tenancy](docs/05-multi-tenancy/README.md) | [Onboard an institution](docs/05-multi-tenancy/onboard-an-institution.md) · [View and edit institutions](docs/05-multi-tenancy/view-and-edit-institutions.md) · [Institution status](docs/05-multi-tenancy/institution-status.md) · [Institution users](docs/05-multi-tenancy/institution-users.md) · [Isolation](docs/05-multi-tenancy/isolation.md) · [Assign tier and budget](docs/05-multi-tenancy/assign-tier-and-budget.md) · [Audit logs](docs/05-multi-tenancy/audit-logs.md) |
| 6 | [Applications](docs/06-applications/README.md) | [Create an application](docs/06-applications/create-an-application.md) · [Edit an application](docs/06-applications/edit-an-application.md) · [Service fallback](docs/06-applications/service-fallback.md) |
| 7 | [API Key Management](docs/07-api-key-management/README.md) | [Create an API key](docs/07-api-key-management/create-an-api-key.md) · [Edit an API key](docs/07-api-key-management/edit-an-api-key.md) · [Rotate an API key](docs/07-api-key-management/rotate-an-api-key.md) · [Revoke an API key](docs/07-api-key-management/revoke-an-api-key.md) |
| 8 | [RBAC](docs/08-rbac/README.md) | [Role management](docs/08-rbac/role-management.md) · [Role and permission mapping](docs/08-rbac/permission-mapping.md) · [User and role assignment](docs/08-rbac/assign-roles.md) · [Resource-level access control](docs/08-rbac/resource-access.md) |
| 9 | [AI/ML Model types](docs/09-ai-ml-model-types/README.md) | Text · Speech and audio · Images · Standard API formats |
| 10 | [Model Inferencing and Serving](docs/10-model-inferencing-and-serving/README.md) | API Gateway · Authentication and Authorization · Configuration Management |
| 11 | [Usage Dashboard](docs/11-usage-dashboard/README.md) | [Key metrics](docs/11-usage-dashboard/key-metrics.md) · [Institutions](docs/11-usage-dashboard/institutions.md) · [Model](docs/11-usage-dashboard/model.md) · [Budget](docs/11-usage-dashboard/budget.md) · [Applications](docs/11-usage-dashboard/applications.md) |
| 12 | [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) | [Alert and notification catalogue](docs/12-alerts-and-notifications/alert-catalogue.md) · [Configure](docs/12-alerts-and-notifications/configure-alerts.md) · [Subscribe](docs/12-alerts-and-notifications/subscribe.md) · [How emails are sent](docs/12-alerts-and-notifications/delivery.md) |
| 13 | [Logs Dashboard](docs/13-logs-dashboard/README.md) | [View and filter logs](docs/13-logs-dashboard/view-and-filter-logs.md) · [View traces](docs/13-logs-dashboard/view-traces.md) |
| 14 | [Orchestrate Portal](docs/14-orchestrate-portal/README.md) | [Authentication](docs/14-orchestrate-portal/authentication.md) · [Anonymous access](docs/14-orchestrate-portal/anonymous-access.md) · [Password management](docs/14-orchestrate-portal/password-management.md) · [Profile](docs/14-orchestrate-portal/profile.md) · [Playground](docs/14-orchestrate-portal/playground.md) · [User guides](docs/14-orchestrate-portal/user-guides.md) · [Platform monitoring](docs/14-orchestrate-portal/platform-monitoring.md) |

## How to read this documentation

Every task page has the same parts: who can do it, a flowchart, the steps, the fields, and what to do if something goes wrong.

![How to read the flowcharts: each column shows who acts. Blue numbers match the steps on the page. Yellow is a check or a choice, green is success, orange needs attention, red is an error or permanent, grey is waiting or inactive.](docs/assets/pic-legend.svg)

- In a flowchart, each column shows who acts. The blue numbers match the steps on the page.
- On a screen, the orange numbers match the table below it.
- Screens are illustrations with sample data. Every page uses the same sample institution, Department of Agriculture.
- Menu paths are in bold, for example **Catalog > Models**.
