[Home](../../README.md) › [Orchestrate Portal](README.md) › Profile

# Profile

The profile contains the account details of a user, the password settings and the option to delete the account.

| | |
|---|---|
| **Objective** | Update profile details, or delete an account. |
| **Role** | All users with a personal account |
| **Navigation** | Menu in the top-right corner, **Profile** |
| **Prerequisites** | The user is signed in. |

## Account details

![The Profile page, User Details tab, with name, username, email, phone number and timezone.](../assets/screen-profile.svg)

*Illustrative screen with sample data.*

Click **Edit** to update the full name, phone number or timezone, then click **Save**. The timezone determines the format of dates and times. The username and email address cannot be changed.

## Process flow

The following flow applies to the deletion of an account.

![Delete an account: open Profile, click Delete Account, select each confirmation and confirm. A sole Institution Admin must assign the role to another user first.](../assets/flow-delete-your-account.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the menu in the top-right corner, then click **Profile**. On the **User Details** tab, scroll to **Delete Account** and click **Delete Account**.
2. Read the confirmation and select each acknowledgement checkbox.
3. Click **Delete Account**.

> [!NOTE]
> An account can be deleted only if the institution has another active Institution Admin. If the user is the only Institution Admin, assign that role to another active user first.

## Key points

- A deleted account cannot be restored. The email address can be registered again.
- An Adopter Admin account cannot be deleted from this page.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The account cannot be deleted | The user is the only active Institution Admin. [Assign the role](../08-rbac/assign-roles.md) to another user first |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The profile details are updated, or the account is deleted, depending on the action completed. |
| **Next** | Continue to [Password management](password-management.md) to change a password. |

---

← [Password management](password-management.md) &nbsp;|&nbsp; [Playground](playground.md) →
