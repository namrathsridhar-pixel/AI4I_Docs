[Home](../../README.md) › [Multi Tenancy](README.md) › View and edit institutions

# View and edit institutions

The Adopter Admin has access to all institutions. An Institution Admin has view-only access to the details of their own institution.

| | |
|---|---|
| **Role** | Adopter Admin: all institutions. Institution Admin: own institution (view only) |
| **Navigation** | Adopter Admin: **Manage > Institutions**<br/>Institution Admin: **Manage > Institution** |

## Screen reference

### Adopter Admin

![Institution Management. A list of institutions with contact, email, status, tier, onboarding date and actions.](../assets/screen-institution-list.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Search** | Finds an institution by name or ID |
| 2 | **Status** and **Tier** | Filter the list, including institutions without a tier |
| 3 | Edit icon | Opens the institution details. Update them, then click **Save Changes** |
| 4 | **Assign Tier** icon | Assigns the [tier and budget](02-assign-tier-and-budget.md). After a tier is assigned, the icon is named **Manage Tier** |
| 5 | **Actions** dropdown | Shows **Suspend**, **Activate** and **Deactivate**, depending on the [status](04-institution-status.md). While the institution is Pending Activation, it also shows **Resend verification email** |

The list shows the institution, contact, email address, status, tier and onboarding date (**Onboarded**). A dash in **Tier** means that no tier is assigned. The adopter organisation is marked **Default**.

Select an institution to open its page:

| Tab | Content |
|---|---|
| **Overview** | Institution ID, status, contact name, email address, phone number, tier, creation date, allocated budget and budget period |
| **Users** | Add and [manage the users](05-institution-users.md) of the institution |
| **Applications** | Create and manage its [applications](../06-applications/README.md), budgets and service fallbacks |

### Institution Admin

![The My Institution tab shows the institution contact, tier, budget, budget period and monthly quotas. It is view only.](../assets/screen-my-institution.svg)

*Illustrative screen with sample data.*

The **My Institution** tab shows the institution ID, status, contact name, email address, phone number and creation date, and the tier, budget, budget period, rate limit and monthly quotas. To request a different tier or a larger budget, contact the Adopter Admin. Use the **Users** tab to [manage users](05-institution-users.md) and the **Applications** tab to [manage applications](../06-applications/README.md).

## Editable details

| Detail | Condition |
|---|---|
| Organisation, contact name, phone number | At any time |
| Email. Click **Correct email** in the edit form | While the institution is Pending Activation |
| Contact. Click **Change contact** in the edit form and select another active Institution Admin | While the institution is Active |

Click **Save Changes** to save the details.

When the contact is changed, the contact name and email address change immediately, and no email is sent. The phone number does not change, so update it if needed. If **Change contact** is not available, first [add another Institution Admin](05-institution-users.md) who has set a password. The *default organisation* cannot be renamed, and its contact cannot be changed.

## Key points

- Email addresses are partially masked in the list.
- Institutions cannot be deleted. To end access, [deactivate](04-institution-status.md) the institution. This permanently revokes its API keys. An institution that was active before can be reactivated later, and new API keys must then be created.

## Related task

[Assign a tier and budget](02-assign-tier-and-budget.md) or [change the institution status](04-institution-status.md).

---

← [Assign tier and budget](02-assign-tier-and-budget.md) &nbsp;|&nbsp; [Institution status](04-institution-status.md) →
