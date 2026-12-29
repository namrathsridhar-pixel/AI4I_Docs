[Home](../../README.md) › [Tier Management](README.md) › Edit a tier

# Edit a tier

A tier can be edited in any status. A change applies to every institution assigned to the tier. A quota change takes effect at the start of the next month, so that the capacity of the current month is unaffected.

| | |
|---|---|
| **Objective** | View a tier, update its details or schedule a quota change. |
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers**, edit icon |
| **Prerequisites** | At least one tier exists. |

## Effective date of changes

| Change | Effective |
|---|---|
| Name or description | Immediately |
| Rate limit | Immediately. Whole number from 1 to 2,147,483,647 (about 2.1B). If the field is cleared, the platform default applies |
| Quota | First day of the next month |

## Conditions

| Condition | If it is not met |
|---|---|
| The task type is already part of the tier | The quota cannot be added. Create a new tier that includes the task type |
| To move a service or an institution: another Active tier exists | There is no tier to select |
| The tier keeps at least one published service for each task type that its institutions use | Institutions on the tier can no longer use that task type. The portal shows a warning before the last service of a task type is moved |

## Process flow

![Change a quota: open the tier for editing, click Schedule a change, enter the new limit and confirm. The current quota remains in effect until the first day of next month.](../assets/flow-change-a-quota.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Tiers** to open Tier Management. To view the details of a tier, click its name. To change it, click the edit icon in its **Actions** column.
2. Click the **Schedule a change** icon next to the quota.
3. Enter the new limit, then click **Confirm Schedule**. A quota change is scheduled, not applied immediately.

To change the **Tier Name**, **Description** or **Rate Limit (per minute)**, update the field in the edit form, then click **Save Changes**.

> [!NOTE]
> A scheduled quota change takes effect at the start of the next month.

> [!IMPORTANT]
> Make all other changes to the tier first, and schedule quota changes last. **Save Changes** sets the scheduled quotas back to the current values. After **Confirm Schedule**, close the form with **Cancel**, click the name of the tier and check **Upcoming changes**.

## Screen reference

![The Schedule quota change dialog shows the current quota and asks for the new limit.](../assets/screen-schedule-quota.svg)

*Illustrative screen with sample data.*

## Example

The Standard tier has a quota of 1M translation characters a month. On 10 Jan 2027, the Adopter Admin schedules a quota of 1.5M characters.

| Period | Quota in effect |
|---|---|
| 10 to 31 Jan 2027 | 1M characters |
| From 1 Feb 2027 | 1.5M characters |

## Key points

- To replace a scheduled change, repeat steps 2 and 3 with the new limit. To cancel it, click the name of the tier, find the task type under **Upcoming changes** and click **Cancel**. The current quota then stays in effect.
- Institutions assigned to the tier are notified of the change according to the [notification settings](../12-alerts-and-notifications/01-alert-catalogue.md).
- The edit screen lists the mapped services and assigned institutions. To move a service, open the **⋮** menu next to it and click **Reassign Tier**. To move an institution, open its **⋮** menu and click **Change Tier**. In the dialog, select a tier under **Move to tier** and click **Set target**. The row shows **Moving to** and the name of the tier. Click **Undo** to cancel the move, or **Save Changes** in the edit form to save it.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The quota field cannot be edited | Quotas are changed only through **Schedule a change** |
| An additional task type is required | Task types cannot be added to an existing tier. Create a new tier that includes the task type |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The changes are saved to the tier, or the quota change is scheduled. |
| **Related task** | Continue to [Tier status](03-tier-status.md). |

---

← [Create a tier](01-create-a-tier.md) &nbsp;|&nbsp; [Tier status](03-tier-status.md) →
