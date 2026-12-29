[Home](../../README.md) › [Multi Tenancy](README.md) › Isolation

# Isolation

Institutions share the platform but not their data.

![What institutions share and what is kept separate](../assets/institution-isolation.svg)

| Kept separate for each institution | Shared across the platform |
|---|---|
| Users | Models |
| Applications | Services, for institutions whose tier includes them |
| API keys | Tiers, which can be assigned to many institutions |
| Budget and quota usage | |
| Usage dashboard and logs | |

## Who can see across institutions

| Role | What they can see |
|---|---|
| Institution Admin | Their own institution only |
| Moderator | Logs for all institutions |
| Usage Viewer | The usage dashboard for all institutions |
| Adopter Admin | Everything, for governance and support |

An institution can call only the services mapped to its tier. Two institutions on the same tier have the same quota and rate limit, but each has its own budget and its own usage count.

---

← [Institution users](institution-users.md) &nbsp;|&nbsp; [Assign tier and budget](assign-tier-and-budget.md) →
