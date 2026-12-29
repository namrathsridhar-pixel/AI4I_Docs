[Home](../../README.md) › [Orchestrate Portal](README.md) › Authentication

# Authentication

Users sign in with an email address and password, or with Google single sign-on (SSO). New users can sign up for an account.

| | |
|---|---|
| **Objective** | Sign in to AI4I Orchestrate with the email address and password of an account, or with Google. |
| **Role** | All users |
| **Navigation** | Portal URL provided by the Adopter Admin or implementation team |
| **Prerequisites** | The account is activated and its password is set. To create an account, see [Sign up](#sign-up). |

## Process flow

![Sign in with email and password or Google. If the credentials are valid and the account and institution are active, the landing page for the role opens.](../assets/flow-sign-in.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the AI4I Orchestrate link. The implementation team shares it with the Adopter Admin, and the Adopter Admin shares it with each Institution Admin.
2. On the sign-in page, enter the email address and password. If the account uses the same email address as a Google account, **Sign in with Google** is also available.
3. Click **Sign In**.

> [!NOTE]
> The Usage Dashboard is the default home page of the Adopter Admin and Institution Admin. On a new deployment, it shows little or no data until institutions start using the platform.

## Field reference

![The sign-in page with email, password, Sign In, Sign in with Google and Guest options, and a link to sign up.](../assets/screen-sign-in.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Email** and **Password** | Sign-in credentials |
| 2 | **Forgot Password?** | Starts the [password reset](password-management.md) |
| 3 | **Sign in with Google** | Single sign-on (SSO) with a Google account, if enabled for the deployment |
| 4 | **Sign in as Guest** | Opens the [shared guest account](anonymous-access.md) |
| 5 | **Sign Up** | Creates a new account |

## Sign up

![Sign up: enter the account details, open the link in the verification email, and sign in. New accounts are assigned the User role, which the Adopter Admin can change later.](../assets/flow-sign-up.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

1. Open **Sign Up** and enter the full name, email address and password.
2. Accept the Terms of Service and Privacy Policy and click **Sign Up**.
3. Open the link in the verification email. The link is valid for 48 hours by default.

New accounts are assigned the **User** role. The Adopter Admin can [change it later](../08-rbac/assign-roles.md).

Institution users do not sign up. The Institution Admin account is created when the institution is [onboarded](../05-multi-tenancy/onboard-an-institution.md), and the Institution Admin [adds the other users](../05-multi-tenancy/institution-users.md).

## Sign out

Open the menu in the top-right corner and click **Sign out**. This ends the user's sessions on all devices.

## Key points

- Concurrent sessions on multiple devices are allowed.
- A session ends after a fixed duration, or when the browser is closed.
- If a Google account uses the same email address as an existing account, both methods open the same account.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown at sign-in | Verify the credentials. If they are correct, the account or institution may be suspended. Contact the Adopter Admin or Institution Admin |
| The email address is already registered | Sign in with the existing account, or reset the password |
| The verification link has expired | On the page that opens, click **Resend verification email** |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The user is signed in. The Usage Dashboard opens for the Adopter Admin, Institution Admin and Usage Viewer. The Playground opens for the other roles. |
| **Next** | Continue to [End-to-end setup](../00-introduction/end-to-end-setup.md) as Adopter Admin, or [Create an application](../06-applications/create-an-application.md) as Institution Admin. |

---

← [Orchestrate Portal](README.md) &nbsp;|&nbsp; [Anonymous access](anonymous-access.md) →
