[Home](../../README.md) › [Applications](README.md) › Edit an application

# Edit an application

Change an application's details, or give it a larger or smaller share of the budget.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | The institution's **Applications** tab, in the **Actions** column |
| **Before you start** | The application exists |
| **Result** | The change applies at once. Its API keys keep working |

## Flow

![Edit an application budget: click Edit budget, review the current figures, enter a new percentage within the allowed range and save.](../assets/flow-edit-an-application-budget.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the **Edit budget** icon next to the application.
2. Review what is allocated, consumed and remaining.
3. Enter the new percentage within the **Allowed range** and click **Save Changes**.

To change the name, description or domain, click the edit icon. To change several budgets at once, click **Bulk Update Budgets**.

## Fields

![The Edit Budget dialog shows allocated, consumed and remaining amounts, the allowed range, and a field for the new percentage.](../assets/screen-edit-budget.svg)

*Illustration with sample data.*

| # | On screen | What it means |
|---|---|---|
| 1 | **Allocated** | The application's current share |
| 2 | **Consumed** | What it has already spent |
| 3 | **Remaining (Institution)** | What the institution has not allocated yet |
| 4 | **Allowed range** | The lowest and highest values you can enter |
| 5 | **New allocation** | The new percentage. The amount beside it updates as you type |

## Good to know

- The lowest value is what the application has already spent, or what its API keys already hold, whichever is higher.
- In **Bulk Update Budgets**, only the rows you change are saved.

## If something goes wrong

| What you see | What to do |
|---|---|
| The new percentage is too low | Reduce the budgets of its API keys first, or enter a higher value |
| The new percentage is too high | The institution does not have that much left. Reduce another application first, or ask the Adopter Admin for more budget |

## Next

[Change the budget of its API keys](../07-api-key-management/edit-an-api-key.md) if needed.

---

← [Create an application](create-an-application.md) &nbsp;|&nbsp; [Service fallback](service-fallback.md) →
