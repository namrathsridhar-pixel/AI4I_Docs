[Home](../../README.md) › [Multi Tenancy](README.md) › Isolation

# Isolation

Institutions share AI4I Orchestrate, but not their data. No institution can see the data of another institution.

![Each institution has its own users, applications, API keys, budget, usage and logs. Models, services and tiers are shared across AI4I Orchestrate.](../assets/pic-isolation.svg)

## Isolated and shared resources

| Isolated for each institution | Shared across AI4I Orchestrate |
|---|---|
| Users | Models |
| Applications and API keys | Services, for institutions on the mapped tiers |
| Budget and quota usage | Tiers |
| Usage dashboard and logs | |

## Access across institutions

| Role | Scope |
|---|---|
| **Institution Admin** | Own institution |
| **Moderator** | Request logs of all institutions |
| **Usage Viewer** | Usage and spending of all institutions |
| **Adopter Admin** | All institutions |

## Key points

Institutions on the same tier have the same quota and rate limit, but these are counted separately for each institution. The requests of one institution do not reduce the limits of another. Each institution also has its own budget.

## Related task

See [Resource-level access control](../08-rbac/resource-access.md) for the validation of access.

---

← [Institution users](institution-users.md) &nbsp;|&nbsp; [Assign tier and budget](assign-tier-and-budget.md) →
