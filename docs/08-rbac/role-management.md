[Home](../../README.md) › [RBAC](README.md) › Role management

# Role management

Orchestrate comes with six roles. They are built in: you assign them, but you do not create or change them.

| Role | Belongs to | In short |
|---|---|---|
| **Adopter Admin** | Adopter | Operates and governs the whole platform. Shown as **Admin** in the portal |
| **Moderator** | Adopter | Looks after models and services |
| **Usage Viewer** | Adopter | Follows usage and spending across all institutions |
| **Institution Admin** | Institution | Runs one institution. Also called Tenant Admin |
| **User** | Adopter or institution | Uses AI services in the portal |
| **Guest** | - | Tries a limited set of services through a shared account |

A visitor who has not signed in has no role. They can [try LLM](../14-orchestrate-portal/anonymous-access.md) for a quick first look.

## Main responsibilities

**Adopter Admin**
- Create institutions, and set their tier, budget and status.
- Create tiers with quotas and rate limits.
- Register models, and create and price services.
- Manage users, roles, applications and API keys across all institutions.
- Configure alerts and notifications.
- Follow usage and logs for the whole platform.

**Moderator**
- Register models and their versions, and deprecate old ones.
- Edit, publish, unpublish and delete services, including their endpoints.
- View logs for all institutions.

**Usage Viewer**
- View the usage dashboard for all institutions.

**Institution Admin**
- Add and manage the institution's users and their roles.
- Create applications and share the budget between them.
- Create, rotate and revoke API keys.
- Follow the institution's usage, quota, budget and logs.
- Choose which optional notifications the institution receives.

**User**
- Sign in, manage their own profile and try AI services.

## Who belongs to the Default Institution?

The Default Institution is the adopter's own space on the platform. It holds:

- Adopter Admins, Moderators and Usage Viewers
- people who sign up by themselves
- the guest account
- any other user the Adopter Admin adds there.

---

← [RBAC](README.md) &nbsp;|&nbsp; [Role and permission mapping](permission-mapping.md) →
