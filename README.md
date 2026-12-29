# AI4I Orchestrate documentation

AI4I Orchestrate is the control layer that lets a nation, state or organisation run AI as reliable, governed infrastructure. An adopter hosts AI models. Institutions use them in their own applications, within clear limits on access, usage and spending.

This is the functional documentation. It explains what the platform does, who can do it and how each task works.

![Orchestrate sits between applications and models](docs/assets/platform-overview.svg)

## Start here

| If you want to | Go to |
|---|---|
| Understand the platform in five minutes | [Introduction](docs/00-introduction/README.md) and [How access works](docs/00-introduction/how-access-works.md) |
| Set it up from the beginning | [End-to-end setup](docs/00-introduction/end-to-end-setup.md) |
| Know what your role can do | [Roles and menu](docs/00-introduction/roles-and-menu.md) |
| Look up a word | [Key terms](docs/00-introduction/key-terms.md) |

## Capabilities

| # | Section | What you can do |
|---|---|---|
| 1 | [Model Hosting](docs/01-model-hosting/README.md) | |
| 2 | [Model Management](docs/02-model-management/README.md) | [Register a model](docs/02-model-management/register-a-model.md) · [View models](docs/02-model-management/view-models.md) · [Versioning](docs/02-model-management/model-versioning.md) · [Status](docs/02-model-management/model-status.md) |
| 3 | [Tier Management](docs/03-tier-management/README.md) | [Create a tier](docs/03-tier-management/create-a-tier.md) · [Edit a tier](docs/03-tier-management/edit-a-tier.md) · [Status](docs/03-tier-management/tier-status.md) |
| 4 | [Service Management](docs/04-service-management/README.md) | [Create a service](docs/04-service-management/create-a-service.md) · [Registry](docs/04-service-management/service-registry.md) · [Status](docs/04-service-management/service-status.md) · [Edit](docs/04-service-management/edit-a-service.md) |
| 5 | [Multi Tenancy](docs/05-multi-tenancy/README.md) | [Onboard an institution](docs/05-multi-tenancy/onboard-an-institution.md) · [View and edit](docs/05-multi-tenancy/view-and-edit-institutions.md) · [Status](docs/05-multi-tenancy/institution-status.md) · [Users](docs/05-multi-tenancy/institution-users.md) · [Isolation](docs/05-multi-tenancy/isolation.md) · [Tier and budget](docs/05-multi-tenancy/assign-tier-and-budget.md) · [Audit logs](docs/05-multi-tenancy/audit-logs.md) |
| 6 | [Applications](docs/06-applications/README.md) | [Create](docs/06-applications/create-an-application.md) · [Edit](docs/06-applications/edit-an-application.md) · [Service fallback](docs/06-applications/service-fallback.md) |
| 7 | [API Key Management](docs/07-api-key-management/README.md) | [Create](docs/07-api-key-management/create-an-api-key.md) · [Edit](docs/07-api-key-management/edit-an-api-key.md) · [Rotate](docs/07-api-key-management/rotate-an-api-key.md) · [Revoke](docs/07-api-key-management/revoke-an-api-key.md) |
| 8 | [RBAC](docs/08-rbac/README.md) | [Roles](docs/08-rbac/role-management.md) · [Permissions](docs/08-rbac/permission-mapping.md) · [Assign roles](docs/08-rbac/assign-roles.md) · [Resource access](docs/08-rbac/resource-access.md) |
| 9 | [AI/ML Model types](docs/09-ai-ml-model-types/README.md) | Translation, speech, LLM, OCR and more |
| 10 | [Model Inferencing and Serving](docs/10-model-inferencing-and-serving/README.md) | |
| 11 | [Usage Dashboard](docs/11-usage-dashboard/README.md) | [Key metrics](docs/11-usage-dashboard/key-metrics.md) · [Institutions](docs/11-usage-dashboard/institutions.md) · [Model](docs/11-usage-dashboard/model.md) · [Budget](docs/11-usage-dashboard/budget.md) · [Applications](docs/11-usage-dashboard/applications.md) |
| 12 | [Alerts & Notifications](docs/12-alerts-and-notifications/README.md) | [Catalogue](docs/12-alerts-and-notifications/alert-catalogue.md) · [Configure](docs/12-alerts-and-notifications/configure-alerts.md) · [Subscribe](docs/12-alerts-and-notifications/subscribe.md) · [How emails are sent](docs/12-alerts-and-notifications/delivery.md) |
| 13 | [Logs Dashboard](docs/13-logs-dashboard/README.md) | View and filter logs, and open traces |
| 14 | [Orchestrate Portal](docs/14-orchestrate-portal/README.md) | [Authentication](docs/14-orchestrate-portal/authentication.md) · [Anonymous access](docs/14-orchestrate-portal/anonymous-access.md) · [Passwords](docs/14-orchestrate-portal/password-management.md) · [Profile](docs/14-orchestrate-portal/profile.md) · [Playground](docs/14-orchestrate-portal/playground.md) · [User guides](docs/14-orchestrate-portal/user-guides.md) |

## How to read the flowcharts

```mermaid
flowchart LR
  A([Start or end]):::start --> B[Something you do]:::step --> C{A decision}:::ask
  C --> D[Success]:::ok
  C --> E[Needs attention]:::warn
  C --> F[Error, or permanent]:::bad
  C --> G[Waiting or inactive]:::mute
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

Menu paths are written in bold, for example **Catalog > Models**.
