[Home](../../README.md) › [Multi Tenancy](README.md) › Institution status

# Institution status

The status of an institution decides whether its people can sign in and whether its API keys work.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Manage > Institutions**, in the **Actions** column |
| **Before you start** | You know whether the change is temporary or permanent |
| **Result** | Access stops, or starts again |

## Status meaning

| Status | People | API keys |
|---|---|---|
| **Pending Activation** | The contact has not set a password yet | None yet |
| **Active** | Can sign in | Work |
| **Suspended** | Cannot sign in | **Paused.** They work again after activation |
| **Deactivated** | Cannot sign in | **Revoked for good.** New keys are needed after activation |

## Status changes

![Institution status. A new institution is Pending Activation. It becomes Active when its contact sets a password. An active institution can be suspended or deactivated. A suspended or deactivated institution can be activated again.](../assets/state-institution.svg)

| From | To | When |
|---|---|---|
| New | Pending Activation | The institution is created |
| Pending Activation | Active | The contact sets a password. If email is not set up, the Adopter Admin [activates the institution](onboard-an-institution.md#steps) |
| Active | Suspended | You suspend it |
| Active, Suspended or Pending Activation | Deactivated | You deactivate it |
| Suspended or Deactivated | Active | You activate it |

## Flow

![Stop access for an institution. If it is temporary, suspend it: keys pause and work again on activation. If it is permanent, deactivate it: keys are revoked and new ones are needed after activation. A reason is optional when you suspend and required when you deactivate.](../assets/flow-change-institution-status.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Find the institution and open the menu in its **Actions** column.
2. Click **Suspend** to stop access for a time, or **Deactivate** to end it. Add the reason and confirm.

| Action | Reason |
|---|---|
| **Suspend** | Optional |
| **Deactivate** | Required |

To bring the institution back, click **Activate** in the same menu and confirm.

![Two dialogs. Suspend institution: API keys become Inactive and return to Active on reactivation. The reason is optional. Deactivate institution: API keys are Revoked and new ones must be created. The reason is required.](../assets/screen-institution-status.svg)

*Illustration with sample data.*

## Good to know

- Each change is saved in the [audit log](audit-logs.md), with the reason if one was given.
- New sign-ins stop at once. A portal session that is already open can last up to 60 minutes.
- Activating an institution does not activate users who were suspended one by one.

## If something goes wrong

| What you see | What to do |
|---|---|
| The **Deactivate** button is disabled | Select a reason first |
| Applications still fail after activation | If the institution was deactivated, its old keys are gone. [Create new keys](../07-api-key-management/create-an-api-key.md) |

## Next

See the record in [Audit logs](audit-logs.md).

---

← [View and edit institutions](view-and-edit-institutions.md) &nbsp;|&nbsp; [Institution users](institution-users.md) →
