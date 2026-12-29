[Home](../../README.md) › [Multi Tenancy](README.md) › Assign tier and budget

# Assign tier and budget

An institution requires a tier and a budget before its applications can use any service. Both are assigned in one procedure.

| | |
|---|---|
| **Objective** | Assign an institution a tier and budget so that it can access models within the defined limits. |
| **Role** | Adopter Admin |
| **Navigation** | **Manage > Institutions**, **Assign Tier** in the **Actions** column |
| **Prerequisites** | The institution is onboarded, and at least one tier has a published service mapped to it. |

## Conditions

| Condition | If it is not met |
|---|---|
| The tier is **Active** | The tier is not listed |
| The tier has at least one mapped service | The tier cannot be assigned. The portal shows “This Tier has no services mapped” |
| At least one mapped service is published, and the tier has a quota for its task type | The tier can be assigned, but applications have no service to use |
| The **Budget Effective To** date is later than today and at least one day after the start date | An error is shown, and the tier is not assigned |

## Process flow

![Assign a tier and budget: click Assign Tier, select the tier, enter the budget and dates, and click Assign.](../assets/flow-assign-a-tier-and-budget.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Manage**, click **Institutions** to open Institution Management. Find the institution in the list. In its **Actions** column, click the **Assign Tier** icon.
2. Select the **Tier**, enter the **Budget**, and set the **Budget Effective From** and **Budget Effective To** dates.
3. Click **Assign** to save the tier and budget for this institution.

> [!NOTE]
> Budget and quota are separate limits. Budget limits spend in currency. Quota limits usage in units for each model task type. A request can be blocked when either limit is reached, even if the other still has capacity.

## Screen reference

![The Assign Tier dialog with the tier, the budget, and the dates the budget is effective from and to.](../assets/screen-assign-tier.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Tier** | Yes | One active tier |
| 2 | **Budget** | Yes | Total amount in rupees for the budget period. Must be greater than 0 |
| 3 | **Budget Effective From** | Yes | Current date or later. Cannot be changed after assignment |
| 4 | **Budget Effective To** | Yes | At least one day after the start date. Can be extended later |

## Change an assignment

Click the **Manage Tier** icon in the **Actions** column of the institution.

| To change | Do this | Takes effect |
|---|---|---|
| Tier | Click **Change Tier**, select another active tier, then click **Change Tier** to save | Immediately. The budget and the amount spent do not change |
| Budget | Under **Top-up Budget**, enter the amount to add, then click **Apply** | Immediately. A budget can be increased, not reduced. The amount allocated to each application does not change, and the added budget is unallocated. The Institution Admin [allocates it](../06-applications/02-edit-an-application.md) to the applications |
| End date | Select a later **Budget Effective To** date, then click **Apply** | Immediately |

## Key points

- The budget does not reset each month. It applies from **Budget Effective From** to **Budget Effective To**. If the start date is in the future, send test requests only after that date.
- After a tier change, only the services of the new tier are available. [Service fallbacks](../06-applications/03-service-fallback.md) that use other services are no longer used and must be replaced.
- Quota usage is counted separately for each tier. On a tier that the institution has not used this month, usage starts from zero. If the institution returns to its previous tier in the same month, the earlier count resumes.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The tier is not listed | The tier is not Active. [Activate it](../03-tier-management/03-tier-status.md) first |
| **Budget expired** is shown | The budget period has ended, and requests are blocked. Extend the end date, then increase the budget if required |
| Applications cannot access a service | Confirm that the tier includes the published service |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The institution has an assigned tier and budget. Its Institution Admin can create applications and API keys to access models within the quotas of the tier and the allocated budget. |
| **Related task** | Continue to [Create an application](../06-applications/01-create-an-application.md). |

---

← [Onboard an institution](01-onboard-an-institution.md) &nbsp;|&nbsp; [View and edit institutions](03-view-and-edit-institutions.md) →
