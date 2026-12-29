[Home](../../README.md) › [Multi Tenancy](README.md) › Audit logs

# Audit logs

The audit log records every change to an institution's status: who made it, when and why.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | Through the platform's API. Ask your implementation team for access |

## What each record contains

| Detail | Example |
|---|---|
| Institution | Department of Agriculture |
| Status before | Active |
| Status after | Suspended |
| Reason, if one was given | Agreement renewal pending |
| Changed by | The Adopter Admin who made the change |
| Date and time | 15 January 2027, 10:42 |

*Illustration with sample data.*

## Good to know

The audit log covers changes to an institution's status: suspend, deactivate and activate. To look into requests, use the [Logs Dashboard](../13-logs-dashboard/README.md).

## Next

Go back to [Institution status](institution-status.md).

---

← [Assign tier and budget](assign-tier-and-budget.md) &nbsp;|&nbsp; [Applications](../06-applications/README.md) →
