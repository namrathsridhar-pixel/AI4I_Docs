[Home](../../README.md) › [Multi Tenancy](README.md) › Institution status

# Institution status

The status of an institution determines whether its users can sign in and whether its API keys are valid.

| | |
|---|---|
| **Objective** | Suspend an institution, reactivate a suspended institution, or deactivate it. |
| **Role** | Adopter Admin |
| **Navigation** | **Manage > Institutions**, **Actions** column |
| **Prerequisites** | The institution is already onboarded. |

## Status definitions

| Status | User access | API keys |
|---|---|---|
| **Pending Activation** | The contact has not set a password | Not created |
| **Active** | Allowed | Valid |
| **Suspended** | Blocked | **Inactive.** Return to Active when the institution is activated |
| **Deactivated** | Blocked | **Permanently revoked.** New keys are required after activation |

## Status transitions

![Institution status. A new institution is Pending Activation. It becomes Active when its contact sets a password. An active institution can be suspended or deactivated, and activated again. An institution that is deactivated while it is Pending Activation cannot be activated again.](../assets/state-institution.svg)

| From | To | Condition |
|---|---|---|
| New | Pending Activation | The institution is created |
| Pending Activation | Active | The contact sets a password. If email is not configured, the Adopter Admin [activates the institution](01-onboard-an-institution.md#procedure) |
| Active | Suspended | The Adopter Admin suspends the institution |
| Active, Suspended or Pending Activation | Deactivated | The Adopter Admin deactivates the institution |
| Suspended or Deactivated | Active | The Adopter Admin activates the institution. Not possible if the institution was deactivated while it was Pending Activation |

## Conditions

| Condition | If it is not met |
|---|---|
| To suspend: the institution is **Active** | **Suspend** is not available |
| To suspend or deactivate: a reason is selected | The **Suspend** or **Deactivate** button is disabled |
| To reactivate: a reason is entered | The **Activate** button is disabled |
| To deactivate an institution in **Pending Activation**: it is no longer required | **Activate** is not available afterwards. To continue the setup instead, [correct the email address or send a new link](01-onboard-an-institution.md#troubleshooting) |
| The institution is not the default organisation | The default organisation cannot be suspended or deactivated |

## Process flow

![Suspend or deactivate an institution. For a temporary change, suspend it: keys become Inactive and return to Active on activation. For a permanent change, deactivate it: keys are revoked and new keys are required after activation. A reason is required when you suspend, deactivate or reactivate.](../assets/flow-change-institution-status.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Manage**, click **Institutions** to open Institution Management. Find the institution and open its **Actions** dropdown.
2. To suspend the institution, click **Suspend**. In the confirmation dialog, select a **Reason**, then click **Suspend**. To deactivate the institution, click **Deactivate**, select a **Reason**, then click **Deactivate**. A reason is required in both cases.

**Available reasons**

| Suspend | Deactivate |
|---|---|
| Security concern under investigation | Agreement or engagement ended |
| Suspected policy violation, under review | Confirmed policy violation |
| Agreement renewal pending | Institution closed or merged |
| Requested by the Institution | Requested by the Institution |
| Other (remarks mandatory) | Other (remarks mandatory) |

For **Other**, enter the reason in **Remarks**. A reason can have up to 255 characters.

To reactivate the institution, open its **Actions** dropdown and click **Activate**. In the confirmation dialog, enter a **Reason**, then click **Activate**. A reason is required before you can reactivate the institution.

> [!IMPORTANT]
> **Suspending** an institution immediately makes its API keys Inactive and blocks requests from its applications. Its Institution Admin and users can no longer sign in to the portal. On reactivation, these keys automatically return to Active. Keys that were revoked are not restored.

> [!IMPORTANT]
> **Deactivating** an institution revokes its API keys. If the institution is reactivated later, its Institution Admin must create new keys before its applications can access models again.

## Screen reference

![Two dialogs. Suspend institution: API keys become Inactive and return to Active on reactivation. The reason is required. Deactivate institution: API keys are Revoked and new ones must be created. The reason is required.](../assets/screen-institution-status.svg)

*Illustrative screen with sample data.*

## Key points

- Each status change is recorded in the [audit log](07-audit-logs.md), including the reason.
- New sign-ins are blocked immediately. An existing portal session can remain active for up to 60 minutes.
- While an institution is Suspended or Deactivated, its users are shown as **Suspended**. They become Active again when the institution is activated, except users who were suspended individually.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The **Suspend**, **Deactivate** or **Activate** button is disabled | Select or enter a reason |
| **Activate** is not available for a deactivated institution | The institution was deactivated before it was activated for the first time. This cannot be reversed in the portal |
| Applications cannot connect after activation | If the institution was deactivated, its previous keys are revoked. [Create new API keys](../07-api-key-management/01-create-an-api-key.md) |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The status of the institution is updated to reflect the confirmed action. |
| **Related task** | Continue to [Audit logs](07-audit-logs.md) to review the record of the change. |

---

← [View and edit institutions](03-view-and-edit-institutions.md) &nbsp;|&nbsp; [Institution users](05-institution-users.md) →
