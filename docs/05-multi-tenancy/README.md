[Home](../../README.md) › Multi Tenancy

# Multi Tenancy

One AI4I Orchestrate instance serves multiple organisations. Each organisation is an **institution**, also referred to as a *tenant*, with its own users, applications, API keys, limits and data.

| | |
|---|---|
| **Role** | Adopter Admin: all institutions. Institution Admin: own institution |
| **Navigation** | Adopter Admin: **Manage > Institutions**<br/>Institution Admin: **Manage > Institution** |

## Institution lifecycle

![Institution status. A new institution is Pending Activation. It becomes Active when its contact sets a password. An active institution can be suspended or deactivated, and activated again. An institution that is deactivated while it is Pending Activation cannot be activated again.](../assets/state-institution.svg)

## In this section

| Page | Purpose |
|---|---|
| [Onboard an institution](01-onboard-an-institution.md) | Create an institution and its first Institution Admin |
| [Assign tier and budget](02-assign-tier-and-budget.md) | Define the limits and spending of an institution |
| [View and edit institutions](03-view-and-edit-institutions.md) | Find an institution and update its details |
| [Institution status](04-institution-status.md) | Suspend, deactivate or activate an institution |
| [Institution users](05-institution-users.md) | Add users and manage their access |
| [Isolation](06-isolation.md) | Understand the separation of data between institutions |
| [Audit logs](07-audit-logs.md) | Review the history of institution status changes |

## Key points

The adopter has its own organisation in AI4I Orchestrate, shown as *default organisation*. It contains the adopter's users and self-registered users, and is always active.

---

← [Service status](../04-service-management/04-service-status.md) &nbsp;|&nbsp; [Onboard an institution](01-onboard-an-institution.md) →
