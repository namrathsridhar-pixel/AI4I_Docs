[Home](../../README.md) › [Multi Tenancy](README.md) › Institution users

# Institution users

Add the people who need the portal, and choose what each one can do.

| | |
|---|---|
| **Who** | Institution Admin for their own institution. Adopter Admin for any |
| **Where** | Institution Admin: **Manage > Institution > Users** tab<br/>Adopter Admin: **Manage > Institutions**, open the institution, **Users** tab |
| **Before you start** | The institution is Active, and you have each person's name and email address |
| **Result** | The person can sign in with the role you gave them |

## Flow

![Add a user: the Adopter Admin or Institution Admin enters the details, the new user receives an email, sets a password and becomes Active.](../assets/flow-add-a-user.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open the **Users** tab and click **Add User**.
2. Enter the details, select the role and click **Add User**.
3. The new user opens the email and sets a password.

## Fields

![The Add User panel with email, full name, role, phone number and the agreement checkbox.](../assets/screen-add-user.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Email** | Yes | Must not belong to any other user on the platform. Cannot be changed later |
| 2 | **Full Name** | Yes | 2-80 characters |
| 3 | **Role** | Yes | **User** to explore and try services, or **Institution Admin** to manage the institution |
| 4 | **Phone Number** | No | With country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Tick the box after the person has accepted them |

## Add the adopter's own staff

The Adopter Admin adds staff in the same way: open **Manage > Institutions**, then *default organisation*, then the **Users** tab. The roles there are Adopter Admin, Moderator, Usage Viewer and User.

Staff can also [sign up](../14-orchestrate-portal/authentication.md#sign-up) by themselves. They get the User role at first, and the Adopter Admin can [change it later](../08-rbac/assign-roles.md).

## Manage users

![The Users tab. A list of users with email, name, role, status and actions.](../assets/screen-user-list.svg)

*Illustration with sample data.*

| Action | What it does |
|---|---|
| Edit | Changes the username, full name, role or phone number |
| **Suspend** | Stops the user from signing in |
| **Activate** | Lets a suspended user sign in again |
| **Delete** | Removes the user for good. The email address can be used again for a new user |
| **Resend setup link** | Sends a new password link to a user who is Pending Activation |

For **Suspend** and **Activate**, check the new status and click **Update**.

## Status changes

![User status: an added user is Pending Activation, becomes Active after setting a password, can be suspended and activated again, and can be deleted at any time.](../assets/state-user.svg)

## Good to know

- The password link is valid for 48 hours, unless your deployment sets another time.
- Suspending or deleting a user does not stop any API key. Keys belong to applications, not to people.
- An institution always needs one active Institution Admin.

## If something goes wrong

| What you see | What to do |
|---|---|
| The email is refused | It already belongs to another user. Use a different address |
| You cannot suspend, delete or change the role of an Institution Admin | This person may be the last active Institution Admin. Give the role to someone else first. If this person is the institution's contact, ask the Adopter Admin to use **Change contact** first |
| The user did not get an email | Use **Resend setup link**. If email is not set up for your deployment, ask your Adopter Admin to activate the account and share the sign-in details with you |

## Next

See [User and role assignment](../08-rbac/assign-roles.md) to change a role later.

---

← [Institution status](institution-status.md) &nbsp;|&nbsp; [Isolation](isolation.md) →
