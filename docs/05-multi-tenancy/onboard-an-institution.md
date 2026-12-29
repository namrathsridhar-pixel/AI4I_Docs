[Home](../../README.md) › [Multi Tenancy](README.md) › Onboard an institution

# Onboard an institution

The Adopter Admin creates the institution and specifies its primary contact. The contact activates the account and becomes the first Institution Admin.

| | |
|---|---|
| **Role** | Adopter Admin, followed by the institution contact |
| **Navigation** | **Manage > Institutions > Create Institution** |
| **Prerequisites** | The name of the institution, and the name and email address of its contact, are available |
| **Outcome** | The institution is **Active**, and its contact can sign in |

## Process flow

![Onboard an institution: the Adopter Admin creates it, the contact receives an email and sets a password, and the institution becomes Active.](../assets/flow-onboard-an-institution.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. **Adopter Admin:** Click **Create Institution**, enter the details and click **Create Institution** to submit.
2. **Institution contact:** Open the activation email and click **Set Your Password**.
3. **Institution contact:** Enter and confirm the password, then click **Set Password**. Click **Go to sign in**.

The contact receives a confirmation email with the institution name and the sign-in email address.

> [!NOTE]
> **If email is not configured for your deployment**, these emails are not sent. The Adopter Admin activates the institution and shares the sign-in credentials with the Institution Admin directly.

## Field reference

![The Create Institution panel with organisation, contact name, email, phone number and the agreement checkbox.](../assets/screen-create-institution.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Organisation** | Yes | 2-100 characters. Must be unique |
| 2 | **Contact Name** | Yes | 2-80 characters. The contact becomes the first Institution Admin |
| 3 | **Email** | Yes | Must be unique across the platform |
| 4 | **Phone Number** | No | Include the country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Review both documents before you accept them |

## Key points

- The activation link can be used once and is valid for 48 hours by default.
- An institution can be onboarded before its tier and budget are approved.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The activation link has expired | Click **Resend verification email** next to the institution. The contact can also request a new link on the expired page. The previous link becomes invalid |
| The email address is incorrect | While the institution is in Pending Activation, edit it and select **Correct email**. A new activation link is sent |
| The email address is rejected | The address is registered to another user. Enter a different address |

## Next step

[Assign a tier and budget](assign-tier-and-budget.md). The institution cannot create API keys until both are assigned.

---

← [Multi Tenancy](README.md) &nbsp;|&nbsp; [View and edit institutions](view-and-edit-institutions.md) →
