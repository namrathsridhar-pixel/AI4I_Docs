[Home](../../README.md) › [Introduction](README.md) › Roles and navigation

# Roles and navigation

AI4I Orchestrate has two levels of access. The adopter governs AI4I Orchestrate, and each institution uses it within the limits the adopter sets.

![Roles by level. Adopter: Adopter Admin, Moderator, Usage Viewer and User. Institution: Institution Admin and User. Without a personal account: guest and anonymous user.](../assets/pic-role-levels.svg)

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| **Adopter Admin** | Governs AI4I Orchestrate for the adopter organisation. Registers models, creates tiers with quotas and rate limits, creates services and sets their pricing, publishes services, onboards institutions and assigns each a tier and budget, and manages day-to-day operations. Also monitors platform health, model performance, usage and budgets |
| **Moderator** | Manages models and services for the adopter organisation, and reviews request logs across institutions |
| **Usage Viewer** | Reviews usage and spending across all institutions |
| **Adopter User** | A member of the adopter organisation who can explore available models through the portal. The Adopter Admin adds the user, or users register themselves |
| **Institution Admin** | The primary contact entered when an institution is onboarded. Creates applications and API keys for the institution, allocates its budget across applications and API keys, adds institution users, and tracks the institution's usage and spend |
| **Institution User** | A member of an institution, added by its Institution Admin. Can sign in to explore available models in the portal |

In this documentation, **Adopter Admin** always refers to the administrator of the adopter organisation. The administrator of an institution is always named **Institution Admin**.

In the portal, the role of both Adopter Users and Institution Users is named **User**. Access without a personal account is described in [Anonymous access](../14-orchestrate-portal/02-anonymous-access.md).

## Navigation by role

| Role | Menu |
|---|---|
| **Adopter Admin** | **Monitor:** Usage, Logs<br/>**Govern:** Alerts & Notifications<br/>**Catalog:** Models, Services, Tiers<br/>**Manage:** Institutions, API Keys<br/>**Playground** |
| **Moderator** | **Monitor:** Logs<br/>**Catalog:** Models, Services<br/>**Playground** |
| **Institution Admin** | **Monitor:** Usage, Logs<br/>**Govern:** Alerts & Notifications<br/>**Catalog:** Models<br/>**Manage:** Institution, API Keys<br/>**Playground** |
| **Usage Viewer** | **Monitor:** Usage |
| **User** | **Try:** Explore |

**Profile** and **Sign out** are available to every signed-in user in the menu in the top-right corner. The Adopter Admin and the Institution Admin also have **Onboarding guide**, which opens the guide for their role.

## Key points

- The implementation team shares the Adopter Admin credentials. This is the team that deploys AI4I Orchestrate for the adopter organisation.
- Page titles can differ from menu labels. For example, **Catalog > Models** opens the Model Management page.
- **Playground** and **Explore** refer to the same page.

## Related task

Review the [Role and permission mapping](../08-rbac/02-permission-mapping.md), or continue with the [Readiness checklist](03-before-you-begin.md).

---

← [How access works](01-how-access-works.md) &nbsp;|&nbsp; [Readiness checklist](03-before-you-begin.md) →
