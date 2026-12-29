[Home](../../README.md) › [Usage Dashboard](README.md) › Budget

# Budget

The **Budget** tab reports allocated, spent and remaining amounts at three levels: institution, application and API key. It shows which of them are at risk of exhausting their budget. An Institution Admin sees only the applications and API keys of their own institution.

| | |
|---|---|
| **Objective** | Track allocated, spent and remaining budgets, and identify budget risk by institution, application and API key. |
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Budget** tab |
| **Prerequisites** | Adopter Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Click the **Budget** tab. **Budget Overview** shows the **Total Allocated Budget** of all institutions (**Allocated Budget** for one institution or application), the amount **Spent to Date**, the **Remaining Budget** and the percentage used.
2. Review the budget risk:
   - **Adopter Admin and Usage Viewer:** Review **Institution Budget Risk**. Institutions are grouped by how much of their budget they have used. Click **View in table** under a budget status to see the institutions in that group.
   - **Institution Admin:** Review **Application Budget Risk**, which groups the applications of the institution in the same way.
3. Review the budget utilisation:
   - **Adopter Admin and Usage Viewer:** In **Budget Utilisation by Institution**, review the tier, allocated budget, and the amount used and remaining for each institution. Use the status and tier filters to narrow the list, or click **Reset** to clear them.
   - **Institution Admin:** In **Budget Utilisation by Application**, use **Search applications** or the **All Budget Statuses** filter to find an application.
4. Open the next level of detail:
   - **Adopter Admin and Usage Viewer:** Click an institution to see its **Budget Overview**, **Application Budget Risk**, **Spending Activity** and **Budget Utilisation by Application**.
   - **All roles:** Click an application to see its **Budget Overview**, **API Key Budget Risk**, **Spending Activity** and **API Key Budgets**.
5. In **Spending Activity**, review the **Total Spend in Period**, the **Average per day** and the **Highest day**. The chart shows the spend by hour, day or week.

> [!NOTE]
> **Spent to Date** is the total spent against the allocated budget so far. It is different from **Total Spend in Period** in Spending Activity, which covers only the selected date range.

## Screen reference

![The Budget tab: total allocated, spent and remaining budget, institutions grouped by budget risk, spending activity, and budget use for each institution.](../assets/screen-usage-budget.svg)

*Illustrative screen with sample data.*

| # | Element | Description | Date range applies |
|---|---|---|---|
| 1 | **Budget Overview** | Allocated, spent and remaining amounts | No |
| 2 | **Budget Risk** | Count of institutions, applications or API keys by budget status. **View in table** filters the table | No |
| 3 | **Spending Activity** | Total spending, daily average and highest day | Yes |
| 4 | **Budget Utilisation** | One row for each institution, application or API key | **Spend in Period** column only |

Select an institution to see its applications, and an application to see its API keys. For an Institution Admin, the report starts at application level. If an institution used more than one tier in the period, click the number of tiers to see the spend under each tier.

## API key budgets

**API Key Budgets** shows the allocated, spent and remaining budget and the budget status of each key, and how much of the application's budget is assigned to keys. Budget that is not assigned cannot be used by any key. If a message states that the key budgets exceed the budget of the application, reduce the allocation of a key or increase the budget of the application.

## Budget status

| Status | Budget used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% or more |
| **No Budget** | No current budget |

## Key points

- If spending exceeds the budget, **Overspent by** shows the excess amount.
- The 80% threshold is the default value.

## Outcome and related task

| | |
|---|---|
| **Outcome** | Spending can be tracked by institution and application, and budget risk identified down to API key level. |
| **Related task** | Continue to the [Applications](05-applications.md) report. The Adopter Admin changes the budget of an institution in [Assign tier and budget](../05-multi-tenancy/02-assign-tier-and-budget.md). The Adopter Admin or Institution Admin changes the budget of an application in [Edit an application](../06-applications/02-edit-an-application.md). |

---

← [Model](03-model.md) &nbsp;|&nbsp; [Applications](05-applications.md) →
