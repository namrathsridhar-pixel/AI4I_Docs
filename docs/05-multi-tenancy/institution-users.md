[Home](../../README.md) › [Multi Tenancy](README.md) › Institution users

# Institution users

Add users to an institution and assign the role that each user requires.

| | |
|---|---|
| **Objective** | Add users to an institution so that they can sign in and test available models, and manage their access. |
| **Role** | Institution Admin: own institution. Admin: any institution |
| **Navigation** | Institution Admin: **Manage > Institution > Users** tab<br/>Admin: **Manage > Institutions**, select the institution, **Users** tab |
| **Prerequisites** | The institution is Active. The name and email address of the user are available. A phone number is optional. |

## Conditions

| Condition | If it is not met |
|---|---|
| To add a user: the institution is **Active** | The user cannot be added. Activate the institution first |
| The email address is not used by any other user on the platform | An error is shown. Enter another email address |
| Email is configured for the deployment | No activation email is sent. The Admin activates the account and shares the credentials directly |
| To suspend, delete or change the role of an Institution Admin: another Institution Admin is active | The action is not allowed. Assign the role to another user first |
| The Institution Admin is not the primary contact of the institution | The action is not allowed. The Admin must use **Change contact** first |

## Process flow

![Add a user. The Admin or Institution Admin enters the details. If email is configured, the new user sets a password from the activation email. If not, the Admin activates the account and shares the credentials. The user is then Active.](../assets/flow-add-a-user.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Users** tab of the institution, then click **Add User**.
2. Enter the **Email** and **Full Name** of the user, and select their **Role**. Add a **Phone Number** if available. Confirm that the user has accepted the Terms of Service and Privacy Policy through the agreed process of your organisation. Then select the agreement checkbox and click **Add User**. The user appears with **Pending Activation** status.
3. The new user opens the activation email, clicks **Set Your Password**, enters and confirms a password, then clicks **Set Password**.

> [!NOTE]
> Select **User** for a user who needs to explore available models. Select **Institution Admin** for a user who needs the same administrative access as an Institution Admin.

> [!NOTE]
> If email is not configured for your deployment, the user does not receive an activation email. The Admin activates the account and shares the credentials directly.

## Field reference

![The Add User panel with email, full name, role, phone number and the agreement checkbox.](../assets/screen-add-user.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Email** | Yes | Must be unique across the platform. Cannot be changed after creation |
| 2 | **Full Name** | Yes | 2-80 characters: letters, spaces, hyphens and apostrophes |
| 3 | **Role** | Yes | **User**: explores available models. **Institution Admin**: has administrative access to the institution |
| 4 | **Phone Number** | No | Include the country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Select only after the user has accepted both documents |

## Add adopter users

The Admin adds users of the adopter organisation in the same way: open **Manage > Institutions**, select *default organisation* and open the **Users** tab. The available roles are Admin, Moderator, Usage Viewer and User.

Adopter users can also [sign up](../14-orchestrate-portal/authentication.md#sign-up). They are assigned the User role by default, and the Admin can [change it later](../08-rbac/assign-roles.md).

## Manage users

![The Users tab. A list of users with email, name, role, status and actions.](../assets/screen-user-list.svg)

*Illustrative screen with sample data.*

| To | Do this |
|---|---|
| Find a user | Use the search box and the **Status** and **Role** filters |
| Update a user | Click the edit icon next to the user. Update the **Username**, **Full Name**, **Role** or **Phone Number**, then click **Save Changes**. The username has 3-100 characters. The email address cannot be changed |
| Suspend a user | Click the dropdown arrow next to the user, then click **Suspend**. In the **Change user status** dialog, check that the new status is **Suspended**, then click **Update** |
| Restore a suspended user's access | Click the dropdown arrow next to the user, then click **Activate**. In the **Change user status** dialog, check that the new status is **Active**, then click **Update** |
| Delete a user | Click the dropdown arrow next to the user, then click the delete icon. In the **Delete user** dialog, click **Delete** |
| Send a new activation link | Click the dropdown arrow next to a user in Pending Activation, then click **Resend setup link** |

## Status transitions

![User status: an added user is Pending Activation, becomes Active after setting a password, can be suspended and activated again, and can be deleted at any time.](../assets/state-user.svg)

## Key points

- The activation link is valid for 48 hours by default.
- API keys belong to applications, not to users. Suspending or deleting a user does not affect any API key.
- An institution must have at least one active Institution Admin. A user cannot be suspended or deleted if this would leave the institution without an active Institution Admin.
- A deleted user cannot be restored from the portal.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown for the email address | The address is registered to another user. Enter a different address |
| An Institution Admin cannot be suspended, deleted or assigned another role | If the user is the only active Institution Admin, assign the role to another user first. If the user is the institution contact, the Admin must use **Change contact** first |
| The activation email is not received | Click **Resend setup link**. If email is not configured for your deployment, the Admin activates the account and shares the sign-in credentials directly |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The user is added with the selected role. The account becomes **Active** after the user verifies the email address and sets a password through the activation email. |
| **Next** | Continue to [User and role assignment](../08-rbac/assign-roles.md) to change a role later. |

---

← [Institution status](institution-status.md) &nbsp;|&nbsp; [Isolation](isolation.md) →
