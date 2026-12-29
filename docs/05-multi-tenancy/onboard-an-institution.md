[Home](../../README.md) › [Multi Tenancy](README.md) › Onboard an institution

# Onboard an institution

An institution is an organisation onboarded by the adopter to use its hosted models. It receives a tier and budget, and creates applications that operate within those limits.

| | |
|---|---|
| **Objective** | Add an institution to AI4I Orchestrate and activate its Institution Admin account. |
| **Role** | Adopter Admin, then the primary contact of the institution |
| **Navigation** | **Manage > Institutions > Create Institution** |
| **Prerequisites** | The name of the institution, and the name and email address of its primary contact, are available. A phone number is optional. |

## Conditions

| Condition | If it is not met |
|---|---|
| The institution name is unique | An error is shown. Enter another name |
| The email address is not used by any other user in AI4I Orchestrate | An error is shown. Enter another email address |
| The primary contact sets a password within 48 hours (default) | The institution stays in **Pending Activation**. Send a new activation email |

## Process flow

![Onboard an institution: the Adopter Admin creates it, the contact opens the activation email within 48 hours and sets a password, and the institution becomes Active.](../assets/flow-onboard-an-institution.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. **Adopter Admin:** In the left navigation, under **Manage**, click **Institutions** to open Institution Management. Click **Create Institution** to open the form. Enter the institution name under **Organisation**, then the **Contact Name** and **Email**. Add a **Phone Number** if available. Review the Terms of Service and Privacy Policy, select the agreement checkbox and click **Create Institution**. The institution appears in the list with **Pending Activation** status.
2. **Primary contact:** Open the activation email from AI4I Orchestrate and click **Set Your Password**.
3. **Primary contact:** Enter a password that meets the requirements shown. Enter it again in **Confirm Password**, then click **Set Password**. Once the password is set, click **Go to sign in**. A confirmation email includes the sign-in email address. Keep it for reference.

> [!NOTE]
> The person entered as the contact becomes the default Institution Admin of the institution.

> [!IMPORTANT]
> The institution must be activated before its applications can send any requests to models. If email is not configured for your deployment, the Adopter Admin activates the institution and shares the sign-in credentials with the Institution Admin directly.

## Field reference

![The Create Institution panel with organisation, contact name, email, phone number and the agreement checkbox.](../assets/screen-create-institution.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Organisation** | Yes | The institution name. 2-100 characters. Must be unique |
| 2 | **Contact Name** | Yes | 2-80 characters: letters, spaces, hyphens and apostrophes. The contact becomes the first Institution Admin |
| 3 | **Email** | Yes | Must be unique across AI4I Orchestrate |
| 4 | **Phone Number** | No | Include the country code |
| 5 | **Terms of Service and Privacy Policy** | Yes | Review both documents before you accept them |

## Key points

- The activation link can be used once and is valid for 48 hours by default.
- An institution can be onboarded before its tier and budget are decided. Its applications cannot access any models until it has both.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The activation link has expired | Open the **Actions** dropdown of the institution and click **Resend verification email**. The contact can also request a new link on the expired page. The previous link becomes invalid |
| The email address is incorrect | While the institution is in Pending Activation, click the edit icon, click **Correct email**, enter the address and click **Save Changes**. A new activation link is sent |
| An error is shown for the email address | The address is registered to another user. Enter a different address |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The institution and its Institution Admin account are **Active**, and the password is set. |
| **Related task** | Continue to [Assign tier and budget](assign-tier-and-budget.md), so that the Institution Admin can manage applications and API keys within those limits. |

---

← [Multi Tenancy](README.md) &nbsp;|&nbsp; [View and edit institutions](view-and-edit-institutions.md) →
