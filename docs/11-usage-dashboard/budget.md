[Home](../../README.md) › [Usage Dashboard](README.md) › Budget

# Budget

This tab shows how much is allocated, spent and left, and who is close to the limit.

| | |
|---|---|
| **Who** | Adopter Admin and Usage Viewer for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Usage > Budget** tab |

## On screen

![The Budget tab: total allocated, spent and remaining budget, institutions grouped by budget risk, spending activity, and budget use for each institution.](../assets/screen-usage-budget.svg)

*Illustration with sample data.*

| # | On screen | What it means | Follows the date range? |
|---|---|---|---|
| 1 | **Budget Overview** | Allocated, spent to date and remaining | No |
| 2 | **Budget Risk** | How many are in each budget status. Click **View in table** to list them | No |
| 3 | **Spending Activity** | Total spend, average per day and highest day | Yes |
| 4 | **Budget Utilisation** | One row for each institution, application or API key | Only **Spend in Period** |

Click an institution to see its applications. Click an application to see its API keys. An Institution Admin starts at their own applications.

## Budget status

| Status | Budget used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% or more |
| **No Budget** | No current budget |

## Good to know

- **Spent to Date** covers the whole budget. **Total Spend in Period** covers only the dates you select.
- If spending goes over the budget, the portal shows **Overspent by** and the amount.
- The 80% level can be different in your deployment.

## Next

To act on a budget, see [Assign tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) or [Edit an application](../06-applications/edit-an-application.md).

---

← [Model](model.md) &nbsp;|&nbsp; [Applications](applications.md) →
