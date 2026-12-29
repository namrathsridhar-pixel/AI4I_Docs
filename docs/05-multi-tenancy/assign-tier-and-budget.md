[Home](../../README.md) › [Multi Tenancy](README.md) › Assign tier and budget

# Assign tier and budget

An institution needs a tier and a budget before its applications can use any service. You set both in one step.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Manage > Institutions**, then **Assign Tier** in the **Actions** column |
| **Before you start** | At least one active tier has a published service |
| **Result** | The institution's limits and budget apply at once |

## Flow

![Assign a tier and budget: click Assign Tier, select the tier, enter the budget and dates, and click Assign.](../assets/flow-assign-a-tier-and-budget.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Find the institution and click the **Assign Tier** icon.
2. Select the tier, enter the budget and set its dates.
3. Click **Assign**.

## Fields

![The Assign Tier dialog with the tier, the budget, and the dates the budget is effective from and to.](../assets/screen-assign-tier.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Tier** | Yes | One active tier |
| 2 | **Budget** | Yes | The total for the whole period, in rupees. More than 0 |
| 3 | **Budget Effective From** | Yes | Today or later. Cannot be changed after you assign it |
| 4 | **Budget Effective To** | Yes | At least one day after the start. Can be moved later |

## Change it later

Click **Manage Tier** next to the institution.

| To change | Do this | Applies |
|---|---|---|
| Tier | Select another active tier | At once. The budget and the amount already spent stay the same |
| Budget | Enter the amount to add | At once. A budget can be increased, not reduced |
| End date | Select a later date | At once |

## Good to know

- A budget does not start again each month. It runs until its end date.
- Quota use is counted for each tier. After a move, the institution starts from zero on the new tier. If it returns to the old tier in the same month, the earlier count continues.

## If something goes wrong

| What you see | What to do |
|---|---|
| The tier is not listed | It is not Active. [Activate it](../03-tier-management/tier-status.md) first |
| **Budget expired** is shown | The end date has passed, and requests are refused. Extend the end date first, then add budget if needed |
| Applications still cannot call a service | Check that the tier includes a published service |

## Next

The Institution Admin can now [create an application](../06-applications/create-an-application.md).

---

← [Isolation](isolation.md) &nbsp;|&nbsp; [Audit logs](audit-logs.md) →
