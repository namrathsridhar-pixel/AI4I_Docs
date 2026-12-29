[Home](../../README.md) › [Multi Tenancy](README.md) › View and edit institutions

# View and edit institutions

The Admin has access to all institutions. An Institution Admin has view-only access to the details of their own institution.

| | |
|---|---|
| **Role** | Admin: all institutions. Institution Admin: own institution (view only) |
| **Navigation** | Admin: **Manage > Institutions**<br/>Institution Admin: **Manage > Institution** |

## Admin view

![Institution Management. A list of institutions with contact, email, status, tier and actions.](../assets/screen-institution-list.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Search** | Finds an institution by name or ID |
| 2 | **Status** and **Tier** | Filter the list, including institutions without a tier |
| 3 | Edit icon | Opens the institution details. Update them, then click **Save Changes** |
| 4 | **Assign Tier** icon | Assigns the [tier and budget](assign-tier-and-budget.md). After a tier is assigned, the icon is named **Manage Tier** |
| 5 | **Actions** dropdown | Shows **Suspend**, **Activate** and **Deactivate**, depending on the [status](institution-status.md). While the institution is Pending Activation, it also shows **Resend verification email** |

Select an institution to open its **Overview**, **Users** and **Applications** tabs.

## Institution Admin view

![The My Institution tab shows the institution contact, tier, budget, budget period and monthly quotas. It is view only.](../assets/screen-my-institution.svg)

*Illustrative screen with sample data.*

The **My Institution** tab shows the institution ID, status, contact name, email address, phone number and creation date, and the tier, budget, budget period, rate limit and monthly quotas. To request a different tier or a larger budget, contact the Admin.

## Editable details

| Detail | Condition |
|---|---|
| Organisation, contact name, phone number | At any time |
| Email. Click **Correct email** in the edit form | While the institution is Pending Activation |
| Contact. Click **Change contact** in the edit form and select another active Institution Admin | While the institution is Active |

Click **Save Changes** to save the details.

## Key points

- Email addresses are partially masked in the list.
- Institutions cannot be deleted. To end access, [deactivate](institution-status.md) the institution. This permanently revokes its API keys. An institution that was active before can be reactivated later, and new API keys must then be created.

## Next step

[Assign a tier and budget](assign-tier-and-budget.md) or [change the institution status](institution-status.md).

---

← [Onboard an institution](onboard-an-institution.md) &nbsp;|&nbsp; [Institution status](institution-status.md) →
