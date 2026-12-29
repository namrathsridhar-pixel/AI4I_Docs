[Home](../../README.md) › [Multi Tenancy](README.md) › Isolation

# Isolation

Institutions share the same platform, but never each other's data.

![Each institution has its own users, applications, API keys, budget, usage and logs. Models, services and tiers are shared across the platform.](../assets/pic-isolation.svg)

## What is separate and what is shared

| Separate for each institution | Shared across the platform |
|---|---|
| Users | Models |
| Applications and API keys | Services, for institutions whose tier includes them |
| Budget and quota use | Tiers, which can be assigned to many institutions |
| Usage dashboard and logs | |

## Who sees what

| Role | Sees |
|---|---|
| **Institution Admin** | Only their own institution |
| **Moderator** | Request logs for all institutions |
| **Usage Viewer** | Usage and spending for all institutions |
| **Adopter Admin** | All institutions |

## Good to know

Two institutions on the same tier have the same quota and rate limit. Each has its own budget, and its use is counted separately.

## Next

See how access is checked in [Resource-level access control](../08-rbac/resource-access.md).

---

← [Institution users](institution-users.md) &nbsp;|&nbsp; [Assign tier and budget](assign-tier-and-budget.md) →
