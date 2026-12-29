[Home](../../README.md) › [Usage Dashboard](README.md) › Budget

# Budget

The **Budget** tab reports allocated, spent and remaining amounts, and identifies institutions, applications and API keys at risk of exhausting their budget.

| | |
|---|---|
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Budget** tab |

## Screen reference

![The Budget tab: total allocated, spent and remaining budget, institutions grouped by budget risk, spending activity, and budget use for each institution.](../assets/screen-usage-budget.svg)

*Illustrative screen with sample data.*

| # | Element | Definition | Date range applies |
|---|---|---|---|
| 1 | **Budget Overview** | Allocated, spent and remaining amounts | No |
| 2 | **Budget Risk** | Count of institutions, applications or API keys by budget status. **View in table** filters the table | No |
| 3 | **Spending Activity** | Total spending, daily average and highest day | Yes |
| 4 | **Budget Utilisation** | One row for each institution, application or API key | **Spend in Period** column only |

Select an institution to display its applications, and an application to display its API keys. For an Institution Admin, the report starts at application level.

## Budget status

| Status | Budget used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% or more |
| **No Budget** | No current budget |

## Key points

- **Spent to Date** covers the entire budget period. **Total Spend in Period** covers the selected date range.
- If spending exceeds the budget, **Overspent by** displays the excess amount.
- The 80% threshold is the default value.

## Next step

To adjust a budget, see [Assign tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) or [Edit an application](../06-applications/edit-an-application.md).

---

← [Model](model.md) &nbsp;|&nbsp; [Applications](applications.md) →
