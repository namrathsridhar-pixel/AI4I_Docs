[Home](../../README.md) › [Applications](README.md) › Edit an application

# Edit an application

Update the details of an application, or increase or reduce its budget allocation.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Applications** tab of the institution, **Actions** column |
| **Prerequisites** | The application exists |
| **Outcome** | The change takes effect immediately. API keys remain valid |

## Process flow

![Edit an application budget: click Edit budget, review the current figures, enter a new percentage within the allowed range and save.](../assets/flow-edit-an-application-budget.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the **Edit budget** icon next to the application.
2. Review the allocated, consumed and remaining amounts.
3. Enter the new percentage within the **Allowed range** and click **Save Changes**.

To update the name, description or domain, click the edit icon. To update several allocations in one operation, click **Bulk Update Budgets**.

## Field reference

![The Edit Budget dialog shows allocated, consumed and remaining amounts, the allowed range, and a field for the new percentage.](../assets/screen-edit-budget.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Allocated** | Current allocation of the application |
| 2 | **Consumed** | Amount spent to date |
| 3 | **Remaining (Institution)** | Unallocated budget of the institution |
| 4 | **Allowed range** | Minimum and maximum permitted values |
| 5 | **New allocation** | New percentage. The corresponding amount is calculated automatically |

## Key points

- The minimum value is the greater of the amount already spent and the amount allocated to the application's API keys.
- **Bulk Update Budgets** saves only the rows that are changed.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The value is below the allowed range | Reduce the budgets of the application's API keys first, or enter a higher percentage |
| The value is above the allowed range | Reduce the allocation of another application, or request a budget increase from the Adopter Admin |

## Next step

[Update the budgets of its API keys](../07-api-key-management/edit-an-api-key.md) if required.

---

← [Create an application](create-an-application.md) &nbsp;|&nbsp; [Service fallback](service-fallback.md) →
