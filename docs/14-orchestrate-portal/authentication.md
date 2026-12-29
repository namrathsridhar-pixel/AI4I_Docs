[Home](../../README.md) › [Orchestrate Portal](README.md) › Authentication

# Authentication

Sign in with your email and password, or with Google. If you do not have an account yet, you can sign up.

| | |
|---|---|
| **Who** | Everyone |
| **Where** | The portal link, shared by your Adopter Admin or implementation team |
| **Before you start** | You have an account. If not, see [Sign up](#sign-up) |
| **Result** | The page for your role opens |

## Flow

![Sign in with email and password or Google. If the details are correct and the account and institution are active, the page for your role opens.](../assets/flow-sign-in.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open the portal link.
2. Enter your email address and password.
3. Click **Sign In**.

## Fields

![The sign-in page with email, password, Sign In, Sign in with Google and Guest options, and a link to sign up.](../assets/screen-sign-in.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | **Email** and **Password** | Your sign-in details |
| 2 | **Forgot Password?** | Sends you a link to [set a new password](password-management.md) |
| 3 | **Sign in with Google** | Single sign-on (SSO) with your Google account, if your deployment has it turned on |
| 4 | **Sign in as Guest** | Opens a [shared account](anonymous-access.md) with some services |
| 5 | **Sign Up** | Creates a new account |

## Sign up

![Sign up: enter your details, open the link in the verification email, and sign in. New accounts get the User role, which the Adopter Admin can change later.](../assets/flow-sign-up.svg)

*Each column shows who acts. The blue numbers match the steps below.*

1. Open **Sign Up** and enter your full name, email address and password.
2. Accept the Terms of Service and Privacy Policy and click **Sign Up**.
3. Open the link in the verification email. It is valid for 48 hours, unless your deployment sets another time.

A new account gets the **User** role. The Adopter Admin can [change it later](../08-rbac/assign-roles.md).

People who belong to an institution do not sign up here. The Institution Admin's account is created when the institution is [onboarded](../05-multi-tenancy/onboard-an-institution.md), and the Institution Admin [adds everyone else](../05-multi-tenancy/institution-users.md).

## Sign out

Open the menu at the top right and click **Sign out**. This signs you out on all your devices.

## Good to know

- You can sign in on more than one device.
- A session ends after a set time, or when you close the browser.
- If your account uses the same email address as your Google account, both ways open the same account.

## If something goes wrong

| What you see | What to do |
|---|---|
| Sign-in is refused | Check your details. If they are correct, your account or institution may be suspended. Contact your Adopter Admin or Institution Admin |
| The email is already in use when you sign up | You already have an account. Sign in, or reset your password |
| The verification link has expired | On the page that opens, click **Resend verification email** |

## Next

Take a first look in the [Playground](playground.md).

---

← [Orchestrate Portal](README.md) &nbsp;|&nbsp; [Anonymous access](anonymous-access.md) →
