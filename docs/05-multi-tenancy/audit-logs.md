[Home](../../README.md) › [Multi Tenancy](README.md) › Audit logs

# Audit logs

The audit log records changes to the status of every institution on the platform: the user who made the change, the date and time, and the reason.

| | |
|---|---|
| **Role** | Admin |
| **Navigation** | Available through the platform API. Request access from the implementation team |

## Record contents

| Field | Example |
|---|---|
| Institution | Department of Agriculture |
| Previous status | Active |
| New status | Suspended |
| Reason, if entered | Agreement renewal pending |
| Changed by | User ID of the person who made the change |
| Date and time | 15 Jan 2027, 10:42 |

*Illustrative record with sample data.*

## Key points

- The audit log covers the suspension, deactivation and activation of institutions.
- Records can be requested for one institution or one time period. The newest records are listed first.
- The first activation, when the contact sets a password, is also recorded.
- To review API requests, use the [Logs Dashboard](../13-logs-dashboard/README.md).

## Next step

Return to [Institution status](institution-status.md).

---

← [Assign tier and budget](assign-tier-and-budget.md) &nbsp;|&nbsp; [Applications](../06-applications/README.md) →
