[Home](../../README.md) › [Multi Tenancy](README.md) › Institution users

# Institution users

Add users to an institution and assign the role that each user requires.

| | |
|---|---|
| **Role** | Institution Admin: own institution. Adopter Admin: any institution |
| **Navigation** | Institution Admin: **Manage > Institution > Users** tab<br/>Adopter Admin: **Manage > Institutions**, select the institution, **Users** tab |
| **Prerequisites** | The institution is Active, and the name and email address of each user are available |
| **Outcome** | The user can sign in with the assigned role |

## Process flow

![Add a user: the Adopter Admin or Institution Admin enters the details, the new user receives an email, sets a password and becomes Active.](../assets/flow-add-a-user.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Users** tab and click **Add User**.
2. Enter the user details, select the role and click **Add User**.
3. The new user opens the activation email and sets a password.

## Field reference

![The Add User panel with email, full name, role, phone number and the agreement checkbox.](../assets/screen-add-user.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Email** | Yes | Must be unique across the platform. Cannot be changed after creation |
| 2 | **Full Name** | Yes | 2-80 characters |
| 3 | **Role** | Yes | **User**: explores and evaluates services. **Institution Admin**: administers the institution |
| 4 | **Phone Number** | No | Include the country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Select only after the user has accepted both documents |

## Add adopter users

The Adopter Admin adds users of the adopter organisation in the same way: open **Manage > Institutions**, select *default organisation* and open the **Users** tab. The available roles are Adopter Admin, Moderator, Usage Viewer and User.

Adopter users can also [sign up](../14-orchestrate-portal/authentication.md#sign-up). They are assigned the User role by default, and the Adopter Admin can [change it later](../08-rbac/assign-roles.md).

## Manage users

![The Users tab. A list of users with email, name, role, status and actions.](../assets/screen-user-list.svg)

*Illustrative screen with sample data.*

| Action | Result |
|---|---|
| **Edit** | Updates the username, full name, role or phone number |
| **Suspend** | Blocks the user from signing in |
| **Activate** | Restores the access of a suspended user |
| **Delete** | Permanently removes the user. The email address can be registered again |
| **Resend setup link** | Sends a new activation link to a user in Pending Activation |

To suspend or activate a user, verify the new status in the dialog and click **Update**.

## Status transitions

![User status: an added user is Pending Activation, becomes Active after setting a password, can be suspended and activated again, and can be deleted at any time.](../assets/state-user.svg)

## Key points

- The activation link is valid for 48 hours by default.
- API keys belong to applications, not to users. Suspending or deleting a user does not affect any API key.
- An institution must have at least one active Institution Admin.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The email address is rejected | The address is registered to another user. Enter a different address |
| An Institution Admin cannot be suspended, deleted or assigned another role | If the user is the only active Institution Admin, assign the role to another user first. If the user is the institution contact, the Adopter Admin must use **Change contact** first |
| The activation email is not received | Click **Resend setup link**. If email is not configured for your deployment, the Adopter Admin activates the account and shares the sign-in credentials directly |

## Next step

See [User and role assignment](../08-rbac/assign-roles.md) to change a role.

---

← [Institution status](institution-status.md) &nbsp;|&nbsp; [Isolation](isolation.md) →
