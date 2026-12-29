[Home](../../README.md) › [Applications](README.md) › Edit an application

# Edit an application

The budget allocation of an application is a percentage of the institution's budget. It can be increased or reduced within the allowed range. Its API keys remain valid.

| | |
|---|---|
| **Objective** | View the applications of an institution, and adjust their details and budget allocations. |
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Applications** tab of the institution, **Actions** column |
| **Prerequisites** | The institution has at least one onboarded application. |

## Conditions

| Condition | If it is not met |
|---|---|
| The institution has a budget | A budget allocation cannot be entered. The Adopter Admin assigns a tier and budget first |
| The new value is within the **Allowed Range** | An error is shown, and the budget is not changed |

## Process flow

![Edit an application budget: click Edit budget, review the current figures, enter a new percentage within the allowed range and save.](../assets/flow-edit-an-application-budget.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Applications** tab to view the applications and their budget allocations. Click the **Edit budget** icon in the **Actions** column of the application.
2. Review the **Allocated**, **Consumed** and **Remaining (Institution)** amounts.
3. Enter the new percentage within the **Allowed Range**, then click **Save Changes**. The allocation cannot be reduced below the amount already spent, or below the amount allocated to its API keys.

To view the details of an application, click the application in the list. The details show its name, description, domain, status, budget allocation, number of active API keys and service fallbacks. To change the fallbacks from there, click **Edit fallbacks**. To update the name, description or domain, click the edit icon, make the change, then click **Save Changes**. The name must stay unique within the institution. To update the budgets of several applications, click **Bulk Update Budgets**, enter the new percentages, then click **Save All Changes**.

## Screen reference

![The Edit Budget dialog shows allocated, consumed and remaining amounts, the allowed range, and a field for the new percentage.](../assets/screen-edit-budget.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Allocated** | Current allocation of the application |
| 2 | **Consumed** | Amount spent to date. The percentage refers to the budget of the institution, not to the allocation of the application |
| 3 | **Remaining (Institution)** | Unallocated budget of the institution |
| 4 | **Allowed Range** | Minimum and maximum allowed values |
| 5 | **New allocation** | New percentage. The corresponding amount is calculated automatically |

## Key points

- The minimum value is the greater of the amount already spent and the amount allocated to the application's API keys.
- When the budget of an application changes, the amount of each of its API keys stays the same. Only the percentage is recalculated. To give a key more budget, [edit the key](../07-api-key-management/03-edit-an-api-key.md).
- **Bulk Update Budgets** saves only the rows that are changed. **Key preview** shows the new percentage of each API key before you save. The total cannot exceed 100% of the institution's budget.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The value is below the allowed range | Reduce the budgets of the application's API keys first, or enter a higher percentage |
| The value is above the allowed range | Reduce the allocation of another application, or request a budget increase from the Adopter Admin |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The changes are saved, and the new budget allocation applies immediately. |
| **Related task** | Continue to [Service fallback](03-service-fallback.md). |

---

← [Create an application](01-create-an-application.md) &nbsp;|&nbsp; [Service fallback](03-service-fallback.md) →
