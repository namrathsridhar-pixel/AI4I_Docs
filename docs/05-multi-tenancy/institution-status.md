[Home](../../README.md) › [Multi Tenancy](README.md) › Institution status

# Institution status

The status of an institution determines whether its users can sign in and whether its API keys are valid.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Manage > Institutions**, **Actions** column |
| **Prerequisites** | The restriction is identified as temporary or permanent |
| **Outcome** | Access is restricted or restored |

## Status definitions

| Status | User access | API keys |
|---|---|---|
| **Pending Activation** | The contact has not set a password | Not created |
| **Active** | Permitted | Valid |
| **Suspended** | Blocked | **Inactive.** Return to Active when the institution is activated |
| **Deactivated** | Blocked | **Permanently revoked.** New keys are required after activation |

## Status transitions

![Institution status. A new institution is Pending Activation. It becomes Active when its contact sets a password. An active institution can be suspended or deactivated. A suspended or deactivated institution can be activated again.](../assets/state-institution.svg)

| From | To | Condition |
|---|---|---|
| New | Pending Activation | The institution is created |
| Pending Activation | Active | The contact sets a password. If email is not configured, the Adopter Admin [activates the institution](onboard-an-institution.md#procedure) |
| Active | Suspended | The Adopter Admin suspends the institution |
| Active, Suspended or Pending Activation | Deactivated | The Adopter Admin deactivates the institution |
| Suspended or Deactivated | Active | The Adopter Admin activates the institution |

## Process flow

![Restrict access for an institution. For a temporary restriction, suspend it: keys become Inactive and return to Active on activation. For a permanent restriction, deactivate it: keys are revoked and new keys are required after activation. A reason is optional when you suspend and required when you deactivate.](../assets/flow-change-institution-status.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Locate the institution and open the menu in its **Actions** column.
2. Click **Suspend** for a temporary restriction or **Deactivate** for a permanent restriction. Specify the reason and confirm.

| Action | Reason |
|---|---|
| **Suspend** | Optional |
| **Deactivate** | Required |

To restore access, click **Activate** in the same menu and confirm.

![Two dialogs. Suspend institution: API keys become Inactive and return to Active on reactivation. The reason is optional. Deactivate institution: API keys are Revoked and new ones must be created. The reason is required.](../assets/screen-institution-status.svg)

*Illustrative screen with sample data.*

## Key points

- Each status change is recorded in the [audit log](audit-logs.md), including the reason if one is specified.
- New sign-ins are blocked immediately. An existing portal session can remain active for up to 60 minutes.
- Activating an institution does not activate users who were suspended individually.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The **Deactivate** button is disabled | Select a reason |
| Applications cannot connect after activation | If the institution was deactivated, its previous keys are revoked. [Create new API keys](../07-api-key-management/create-an-api-key.md) |

## Next step

Review the record in [Audit logs](audit-logs.md).

---

← [View and edit institutions](view-and-edit-institutions.md) &nbsp;|&nbsp; [Institution users](institution-users.md) →
