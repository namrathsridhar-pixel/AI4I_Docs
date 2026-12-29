[Home](../../README.md) › [Introduction](README.md) › Roles and menu

# Roles and menu

## Roles

| Role | Belongs to | What they do |
|---|---|---|
| **Adopter Admin** | Adopter | Runs the platform: models, tiers, services, institutions, budgets, alerts |
| **Moderator** | Adopter | Manages models and services, and views logs for all institutions |
| **Usage Viewer** | Adopter | Views the usage dashboard for all institutions, and nothing else |
| **Institution Admin** | Institution | Manages the institution's users, applications and API keys, and follows its usage |
| **User** | Adopter or institution | Tries the available services in the portal |
| **Guest** | - | A shared account for trying a limited set of services |

Visitors who have not signed in can try LLM only. The full permission table is in [Role and permission mapping](../08-rbac/permission-mapping.md).

## Where to find things

| Role | Monitor | Govern | Catalog | Manage | Other |
|---|---|---|---|---|---|
| Adopter Admin | Usage, Logs | Policies, Alerts & Notifications | Models, Services, Tiers | Institutions, API Keys | Playground |
| Moderator | Logs | - | Models, Services | - | Playground |
| Institution Admin | Usage, Logs | Policies, Alerts & Notifications | Models (view only) | Institution, API Keys | Playground |
| Usage Viewer | Usage | - | - | - | - |
| User, Guest, visitor | - | - | - | - | Try > Explore |

> [!NOTE]
> The page that opens can have a longer title than its menu item. For example, **Catalog > Models** opens a page titled Model Management.

---

← [End-to-end setup](end-to-end-setup.md) &nbsp;|&nbsp; [Key terms](key-terms.md) →
