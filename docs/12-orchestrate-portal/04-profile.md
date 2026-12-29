[Home](../../README.md) › [Orchestrate Portal](README.md) › Profile

# Profile

The profile contains the account details of a user, the password settings and the option to delete the account.

| | |
|---|---|
| **Objective** | Update profile details, or delete an account. |
| **Role** | All users with a personal account |
| **Navigation** | Menu in the top-right corner, **Profile** |
| **Prerequisites** | The user is signed in. To delete an account: the user is not an Adopter Admin or Moderator, and is not the only active Institution Admin. |

## Process flow

The following flow applies to the deletion of an account.

![Delete an account: open Profile, click Delete Account, select each confirmation and confirm. An Adopter Admin or Moderator account, or the account of the only active Institution Admin, cannot be deleted.](../assets/flow-delete-your-account.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the menu in the top-right corner, then click **Profile**. On the **User Details** tab, scroll to **Delete Account** and click **Delete Account**.
2. Read the confirmation and select each acknowledgement checkbox only if you agree. The profile, sign-in credentials and activity history are permanently deleted. Access to all features and services ends. Some account data may be kept for audit and legal compliance.
3. Click **Delete Account**.

> [!NOTE]
> An Institution Admin can delete their account only if the institution has another active Institution Admin. If there is no other, assign that role to another active user first. An Adopter Admin or Moderator account cannot be deleted from this page. For a Moderator, the Adopter Admin deletes the user on the **Users** tab.

## Screen reference

![The Profile page, User Details tab, with name, username, email, phone number and timezone.](../assets/screen-profile.svg)

*Illustrative screen with sample data.*

Click **Edit** to update the full name, phone number or timezone, then click **Save**.

| Field | Requirement |
|---|---|
| **Full Name** | 2-80 characters |
| **Phone Number** | Optional. A 10-digit Indian mobile number that starts with 6-9, with or without +91 |
| **Timezone** | Saved with the profile. Dates and times in lists are shown in the local time of the browser. The Usage Dashboard uses India Standard Time (IST) |
| **Username** and **Email** | Cannot be changed |

The Profile page also has the **Change Password** tab, see [Password management](03-password-management.md). For the Adopter Admin, it has the **Roles** tab, see [User and role assignment](../07-rbac/03-assign-roles.md#procedure).

## Key points

- A deleted account cannot be restored. The email address can be registered again.
- After the deletion, the user is signed out and receives a confirmation email.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The account cannot be deleted | If the user is the only active Institution Admin, [assign the role](../07-rbac/03-assign-roles.md) to another user first. An Adopter Admin or Moderator account cannot be deleted from this page |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The profile details are updated, or the account is deleted, depending on the action completed. |
| **Related task** | Continue to [Password management](03-password-management.md) to change a password. |

---

← [Password management](03-password-management.md) &nbsp;|&nbsp; [Playground](05-playground.md) →
