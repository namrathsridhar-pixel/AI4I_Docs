[Home](../../README.md) › [Multi Tenancy](README.md) › Assign tier and budget

# Assign tier and budget

An institution requires a tier and a budget before its applications can use any service. Both are assigned in one procedure.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Manage > Institutions**, **Assign Tier** in the **Actions** column |
| **Prerequisites** | At least one active tier has a published service |
| **Outcome** | The limits and budget of the institution are in effect |

## Process flow

![Assign a tier and budget: click Assign Tier, select the tier, enter the budget and dates, and click Assign.](../assets/flow-assign-a-tier-and-budget.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Locate the institution and click the **Assign Tier** icon.
2. Select the tier, enter the budget and set its effective dates.
3. Click **Assign**.

## Field reference

![The Assign Tier dialog with the tier, the budget, and the dates the budget is effective from and to.](../assets/screen-assign-tier.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Tier** | Yes | One active tier |
| 2 | **Budget** | Yes | Total amount in rupees for the budget period. Must be greater than 0 |
| 3 | **Budget Effective From** | Yes | Current date or later. Cannot be changed after assignment |
| 4 | **Budget Effective To** | Yes | At least one day after the start date. Can be extended later |

## Change an assignment

Click **Manage Tier** next to the institution.

| Change | Action | Effective |
|---|---|---|
| Tier | Select another active tier | Immediately. The budget and the amount spent are unchanged |
| Budget | Enter the amount to add | Immediately. A budget can be increased but not reduced |
| End date | Select a later date | Immediately |

## Key points

- The budget does not reset each month. It remains valid until its end date.
- Quota usage is counted separately for each tier. After a tier change, usage starts from zero on the new tier. If the institution returns to its previous tier in the same month, the earlier count resumes.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The tier is not listed | The tier is not Active. [Activate it](../03-tier-management/tier-status.md) first |
| **Budget expired** is displayed | The budget period has ended, and requests are rejected. Extend the end date, then increase the budget if required |
| Applications cannot access a service | Confirm that the tier includes the published service |

## Next step

The Institution Admin can [create an application](../06-applications/create-an-application.md).

---

← [Isolation](isolation.md) &nbsp;|&nbsp; [Audit logs](audit-logs.md) →
