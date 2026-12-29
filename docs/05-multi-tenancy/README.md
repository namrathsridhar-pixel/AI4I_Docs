[Home](../../README.md) › Multi Tenancy

![Implementation path, step 4 of 6: Onboard institutions.](../assets/strip-4.svg)

# Multi Tenancy

One AI4I Orchestrate instance serves multiple organisations. Each organisation is an **institution**, also referred to as a *tenant*, with its own users, applications, API keys, limits and data.

| | |
|---|---|
| **Role** | Admin: all institutions. Institution Admin: own institution |
| **Navigation** | Admin: **Manage > Institutions**<br/>Institution Admin: **Manage > Institution** |

## Institution lifecycle

![Institution status. A new institution is Pending Activation. It becomes Active when its contact sets a password. An active institution can be suspended or deactivated, and activated again. An institution that is deactivated while it is Pending Activation cannot be activated again.](../assets/state-institution.svg)

## In this section

| Page | Purpose |
|---|---|
| [Onboard an institution](onboard-an-institution.md) | Create an institution and its first Institution Admin |
| [View and edit institutions](view-and-edit-institutions.md) | Find an institution and update its details |
| [Institution status](institution-status.md) | Suspend, deactivate or activate an institution |
| [Institution users](institution-users.md) | Add users and manage their access |
| [Isolation](isolation.md) | Understand the separation of data between institutions |
| [Assign tier and budget](assign-tier-and-budget.md) | Define the limits and spending of an institution |
| [Audit logs](audit-logs.md) | Review the history of institution status changes |

## Key points

The adopter has its own organisation on the platform, shown as *default organisation*. It contains the adopter's users and self-registered users, and is always active.

---

← [Edit a service](../04-service-management/edit-a-service.md) &nbsp;|&nbsp; [Onboard an institution](onboard-an-institution.md) →
