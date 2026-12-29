[Home](../../README.md) › [Orchestrate Portal](README.md) › Authentication

# Authentication

Users sign in with an email address and password, or with Google single sign-on (SSO). New users can sign up for an account.

| | |
|---|---|
| **Objective** | Sign in to AI4I Orchestrate with the email address and password of an account, or with Google. |
| **Role** | All users |
| **Navigation** | Portal URL provided by the Adopter Admin or implementation team |
| **Prerequisites** | The account is activated. An account with an email address and password also needs a password that is set. To create an account, see [Sign up](#sign-up). |

## Process flow

![Sign in with email and password, or with Google. If the credentials are valid and the account and institution are active, the landing page for the role opens.](../assets/flow-sign-in.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the AI4I Orchestrate link. If the home page opens, click **Sign in** in the top-right corner. The implementation team shares it with the Adopter Admin, and the Adopter Admin shares it with each Institution Admin.
2. Sign in with one of the following methods:
   - **Email and password:** enter the **Email** and **Password**, then click **Sign In**.
   - **Google:** click **Sign in with Google** and select the Google account with the same email address. This method is available if it is enabled for the deployment.

> [!NOTE]
> The Usage Dashboard is the default home page of the Adopter Admin, Institution Admin and Usage Viewer. On a new deployment, it shows little or no data until institutions start using AI4I Orchestrate.

## Screen reference

![The sign-in page with email, password, Sign In, Sign in with Google and Guest options, and a link to sign up.](../assets/screen-sign-in.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Email** and **Password** | Sign-in credentials |
| 2 | **Forgot Password?** | Starts the [password reset](03-password-management.md) |
| 3 | **Remember me** | Keeps a session for up to 7 days instead of 24 hours, while the browser stays open. Do not select it on a shared device |
| 4 | **Sign in as Guest** | Opens the [shared guest account](02-anonymous-access.md), if enabled for the deployment |
| 5 | **Sign in with Google** | Single sign-on (SSO) with a Google account, if enabled for the deployment |
| 6 | **Sign up** | Creates a new account |

## Sign up

![Sign up: enter the account details, open the link in the verification email, and sign in. New accounts have the User role, which cannot be changed.](../assets/flow-sign-up.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

1. Open **Sign Up**. Enter the full name, email address and password, then enter the password again in **Confirm Password**. The full name has 2-100 characters, and the password must meet the [password requirements](03-password-management.md#password-requirements).
2. Accept the Terms of Service and Privacy Policy and click **Sign Up**.
3. Open the link in the verification email. The link can be used once and is valid for 48 hours by default.

New accounts have the **User** role, which cannot be changed. If a person needs another role, the Adopter Admin [adds them as a user](../05-multi-tenancy/05-institution-users.md#add-adopter-users) instead.

Institution users do not sign up. The Institution Admin account is created when the institution is [onboarded](../05-multi-tenancy/01-onboard-an-institution.md), and the Institution Admin [adds the other users](../05-multi-tenancy/05-institution-users.md).

## Activate an account created by an administrator

1. Open the activation email and click **Set Your Password**. The link is valid for 48 hours by default.
2. Enter the **New Password** and enter it again in **Confirm Password**. Then click **Set Password**.
3. Click **Go to sign in**.

If the link has expired, enter the **Email** on the page and click **Resend setup link**.

## Sign out

Open the menu in the top-right corner and click **Sign out**. This ends the user's sessions on all devices.

## Key points

- Concurrent sessions on multiple devices are allowed.
- A session ends when the browser is closed, or after 24 hours (7 days with **Remember me**). On a shared device, click **Sign out** when you finish.
- If a Google account uses the same email address as an existing account, both methods open the same account.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown at sign-in | Verify the credentials. If they are correct, the account may not be activated yet: open the verification or activation email first. The account or institution may also be suspended or deactivated. Contact the Adopter Admin or Institution Admin |
| An error is shown for Google or Guest sign-in | The method is not enabled for the deployment. Use the email address and password |
| The email address is already registered | Sign in with the existing account, or reset the password |
| The verification link has expired | On the page that opens, enter the registered **Email** and click **Resend verification email**. Use the link in the new email |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The user is signed in. The Usage Dashboard opens for the Adopter Admin, Institution Admin and Usage Viewer. The Playground opens for the other roles. |
| **Related task** | Continue to [End-to-end setup](../00-introduction/04-end-to-end-setup.md) as Adopter Admin, or [Create an application](../06-applications/01-create-an-application.md) as Institution Admin. |

---

← [Orchestrate Portal](README.md) &nbsp;|&nbsp; [Anonymous access](02-anonymous-access.md) →
