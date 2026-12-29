[Home](../../README.md) › [Multi Tenancy](README.md) › Institution users

# Institution users

Add users to an institution and assign the role that each user requires.

| | |
|---|---|
| **Objective** | Add users to an institution so that they can sign in and test available models, and manage their access. |
| **Role** | Institution Admin: own institution. Adopter Admin: any institution |
| **Navigation** | Institution Admin: **Manage > Institution > Users** tab<br/>Adopter Admin: **Manage > Institutions**, select the institution, **Users** tab |
| **Prerequisites** | The institution is Active. The name and email address of the user are available. A phone number is optional. |

## Conditions

| Condition | If it is not met |
|---|---|
| To add a user: the institution is **Active** | The user cannot be added. Activate the institution first |
| The email address is not used by any other user in AI4I Orchestrate | An error is shown. Enter another email address |
| To delete an Institution Admin or change their role: another Institution Admin is active | The action is not allowed. Assign the role to another user first |
| To change the role of an Institution Admin: the user is not the primary contact of the institution | The action is not allowed. The Adopter Admin must use **Change contact** first |
| To suspend an Institution Admin: the account is not your own | The action is not allowed. Another Institution Admin or the Adopter Admin must do it |
| To suspend or delete an Adopter Admin: another Adopter Admin is active | The action is not allowed. Assign the Adopter Admin role to another user first |

## Process flow

![Add a user: the Adopter Admin or Institution Admin enters the details, the new user receives an email, sets a password and becomes Active.](../assets/flow-add-a-user.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Users** tab of the institution, then click **Add User**.
2. Enter the **Email** and **Full Name** of the user, and select their **Role**. Add a **Phone Number** if available. Confirm that the user has accepted the Terms of Service and Privacy Policy through the agreed process of your organisation. Then select the agreement checkbox and click **Add User**. The user appears with **Pending Activation** status.
3. The new user opens the activation email, clicks **Set Your Password**, enters and confirms a password, then clicks **Set Password**.

> [!NOTE]
> Select **User** for a user who needs to explore available models. Select **Institution Admin** for a user who needs the same administrative access as an Institution Admin.

> [!NOTE]
> If email is not configured for your deployment, the user does not receive an activation email. The Adopter Admin activates the account and shares the credentials directly.

## Screen reference

![The Add User panel with email, full name, role, phone number and the agreement checkbox.](../assets/screen-add-user.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Email** | Yes | Must be unique across AI4I Orchestrate. Cannot be changed after creation |
| 2 | **Full Name** | Yes | 2-80 characters: letters, spaces, hyphens and apostrophes |
| 3 | **Role** | Yes | **User**: explores available models. **Institution Admin**: has administrative access to the institution |
| 4 | **Phone Number** | No | Include the country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Select only after the user has accepted both documents |

The username is created from the email address and can be changed later. When the Adopter Admin adds a user, the **Institution** field shows the selected institution and cannot be changed.

## Add adopter users

The Adopter Admin adds users of the adopter organisation in the same way: open **Manage > Institutions**, select *default organisation* and open the **Users** tab. The available roles are Adopter Admin, Moderator, Usage Viewer and User. In this organisation, the **Registration Method** column and filter show whether a user signed up (**Self-registration**) or was added by the Adopter Admin (**Admin registration**).

Adopter users can also [sign up](../14-orchestrate-portal/01-authentication.md#sign-up). A user who signs up always has the **User** role, and it cannot be changed. If a person needs another role, the Adopter Admin adds them with **Add User**, using an email address that is not registered yet.

## Manage users

![The Users tab. A list of users with email, name, role, status and actions.](../assets/screen-user-list.svg)

*Illustrative screen with sample data.*

| To | Do this |
|---|---|
| Find a user | Search by username, email address or full name, or use the **Status** and **Role** filters |
| View a user | Click the user in the list. The panel shows the username, email address, full name, role, phone number, user ID and status |
| Update a user | Click the edit icon in the **Actions** column of the user. Update the **Username**, **Full Name**, **Role** or **Phone Number**, then click **Save Changes**. The username has 3-100 characters. The email address cannot be changed |
| Suspend a user | Click the dropdown arrow in the **Actions** column of the user, then click **Suspend**. In the **Change user status** dialog, check that the new status is **Suspended** and confirm |
| Restore a suspended user's access | Click the dropdown arrow in the **Actions** column of the user, then click **Activate**. In the **Change user status** dialog, check that the new status is **Active** and confirm |
| Delete a user | Click the dropdown arrow in the **Actions** column of the user, then click the delete icon. In the **Delete user** dialog, click **Delete** |
| Send a new activation link | Click the dropdown arrow in the **Actions** column of a user in Pending Activation, then click **Resend setup link** |

## Status transitions

![User status: an added user is Pending Activation, becomes Active after setting a password, can be suspended and activated again, and can be deleted at any time.](../assets/state-user.svg)

## Key points

- The activation link is valid for 48 hours by default.
- API keys belong to applications, not to users. Suspending or deleting a user does not affect any API key.
- An institution should always have an active Institution Admin. The only active one cannot be deleted or given another role. The Adopter Admin can suspend any Institution Admin, so check first that another one is active.
- Before you suspend or delete the primary contact, use **Change contact** to select another Institution Admin.
- A suspended or deleted user can no longer sign in. An existing portal session can remain active for up to 60 minutes. A deleted user receives a confirmation email, and the email address can be used again.
- A deleted user cannot be restored from the portal.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown for the email address | The address is registered to another user. Enter a different address |
| An Institution Admin cannot be deleted or assigned another role | If the user is the only active Institution Admin, assign the role to another user first. To change the role of the institution contact, the Adopter Admin must use **Change contact** first |
| The activation email is not received | Click **Resend setup link**. If email is not configured for your deployment, the Adopter Admin activates the account and shares the sign-in credentials directly |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The user is added with the selected role. The account becomes **Active** after the user verifies the email address and sets a password through the activation email. |
| **Related task** | Continue to [User and role assignment](../08-rbac/03-assign-roles.md) to change a role later. |

---

← [Institution status](04-institution-status.md) &nbsp;|&nbsp; [Isolation](06-isolation.md) →
