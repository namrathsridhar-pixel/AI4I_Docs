[Home](../../README.md) › [Multi Tenancy](README.md) › Audit logs

# Audit logs

The audit log records every change to an institution's status, so you can see who did what, when and why.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | Available through the API. There is no portal screen |

## What each record contains

| Detail | Example |
|---|---|
| Institution | Department of Agriculture |
| Status before | Active |
| Status after | Suspended |
| Reason | Agreement renewal pending |
| Changed by | The Adopter Admin who made the change |
| Date and time | When the change was made |

*Sample record, for illustration.*

## What is recorded

| Action | Recorded in the audit log? |
|---|---|
| Suspend, deactivate or activate an institution | Yes |
| Other changes, such as users, roles or API keys | No |

To look into requests made by an institution, use the [Logs Dashboard](../13-logs-dashboard/README.md).

---

← [Assign tier and budget](assign-tier-and-budget.md) &nbsp;|&nbsp; [Applications](../06-applications/README.md) →
