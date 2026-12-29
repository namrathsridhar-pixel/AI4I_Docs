[Home](../../README.md) › [Multi Tenancy](README.md) › Onboard an institution

# Onboard an institution

You create the institution and name one contact. The contact sets a password from an email and becomes the first Institution Admin.

| | |
|---|---|
| **Who** | Adopter Admin, then the institution's contact |
| **Where** | **Manage > Institutions > Create Institution** |
| **Before you start** | You have the institution's name, and its contact's name and email address |
| **Result** | The institution is **Active**, and its contact can sign in |

## Flow

![Onboard an institution: the Adopter Admin creates it, the contact receives an email and sets a password, and the institution becomes Active.](../assets/flow-onboard-an-institution.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. **Adopter Admin:** click **Create Institution**, enter the details below and click **Create Institution** again.
2. **Contact:** open the email and click **Set Your Password**.
3. **Contact:** enter a password, confirm it and click **Set Password**. Then click **Go to sign in**.

The contact gets a second email that confirms the institution's name and the sign-in address.

> [!NOTE]
> **If email is not set up for your deployment**, the contact does not receive these emails. The Adopter Admin activates the institution and shares the sign-in details with the Institution Admin directly.

## Fields

![The Create Institution panel with organisation, contact name, email, phone number and the agreement checkbox.](../assets/screen-create-institution.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Organisation** | Yes | 2-100 characters. Must be unique |
| 2 | **Contact Name** | Yes | 2-80 characters. This person becomes the first Institution Admin |
| 3 | **Email** | Yes | Must not belong to any other user on the platform |
| 4 | **Phone Number** | No | With country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Read them, then tick the box |

## Good to know

- The link in the email works once and is valid for 48 hours, unless your deployment sets another time.
- You can onboard an institution before you decide its tier and budget.

## If something goes wrong

| What you see | What to do |
|---|---|
| The link has expired | Click **Resend verification email** next to the institution. The contact can also ask for a new link on the expired page. The old link stops working |
| The email went to the wrong address | While the institution is Pending Activation, edit it and use **Correct email**. A new link is sent |
| The email is refused | It already belongs to another user. Use a different address |

## Next

[Assign a tier and budget](assign-tier-and-budget.md). Until then, the institution cannot create API keys.

---

← [Multi Tenancy](README.md) &nbsp;|&nbsp; [View and edit institutions](view-and-edit-institutions.md) →
