[Home](../../README.md) › [Orchestrate Portal](README.md) › Password management

# Password management

Users with an email and password account can reset a forgotten password or change their current password.

| | |
|---|---|
| **Objective** | Reset a forgotten password, or change the current password. |
| **Role** | All users with an email and password account |
| **Navigation** | **Forgot Password?** on the sign-in page |
| **Prerequisites** | The user has an email and password account and can access the registered email address. |

## Process flow

![Reset a forgotten password: request a link, open it within 30 minutes and save a new password. If the link has expired, request a new one.](../assets/flow-reset-a-password.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click **Forgot Password?** on the sign-in page. Enter the email address, then click **Send Reset Link**.
2. Open the link in the email. If the link has expired, repeat step 1 and use the link in the new email.
3. Enter the **New Password** and enter it again in **Confirm Password**. Then click **Reset Password**.

## Password requirements

| Requirement | Value |
|---|---|
| Length | 8-64 characters |
| Mandatory characters | At least one uppercase letter, one lowercase letter, one number and one special character |
| Not allowed | Spaces |

Each requirement turns green when it is met.

## Change the current password

1. Open the menu in the top-right corner and click **Profile**.
2. Select the **Change Password** tab.
3. Enter the **Current Password** and **New Password**, then enter the new password again in **Confirm New Password**.
4. Click **Update Password**.

## Key points

- The reset link can be used once and is valid for 30 minutes.
- After a password change, the user's other sessions are signed out. An email confirms each password change. If you did not make the change, contact the Adopter Admin or Institution Admin immediately.
- Accounts created through Google sign-in do not have a password in AI4I Orchestrate.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The reset link has expired | Repeat step 1 to request a new link |
| The email is not received | Verify the address and check the spam folder. For security, the portal shows the same message for registered and unregistered addresses. No email is sent if the account was created with Google sign-in, is not activated, or is suspended |
| **Too many reset requests** is shown | Wait one hour, then request a new link |
| An error is shown for the new password | The password does not meet all requirements. When you change a password, it must also differ from the current one |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The password is updated, and the user can sign in with it. |
| **Related task** | Continue to [Sign in](01-authentication.md). |

---

← [Anonymous access](02-anonymous-access.md) &nbsp;|&nbsp; [Profile](04-profile.md) →
