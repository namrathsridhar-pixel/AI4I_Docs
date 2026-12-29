[Home](../../README.md) › [Tier Management](README.md) › Edit a tier

# Edit a tier

An active tier can be edited. A quota change takes effect at the start of the next month, so that the capacity of the current month is unaffected.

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
| Rate limit | Immediately. If the field is cleared, the platform default applies |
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

1. In the left navigation, under **Catalog**, click **Tiers** to open Tier Management. To view the details of a tier, click its name. To change it, click the edit icon next to it.
2. Click the **Schedule a change** icon next to the quota.
3. Enter the new limit, then click **Confirm Schedule**. A quota change is scheduled, not applied immediately.

To change the **Tier Name**, **Description** or **Rate Limit (per minute)**, update the field in the edit form, then click **Save Changes**.

> [!NOTE]
> A scheduled quota change takes effect at the start of the next month.

## Field reference

![The Schedule quota change dialog shows the current quota and asks for the new limit.](../assets/screen-schedule-quota.svg)

*Illustrative screen with sample data.*

## Example

The Standard tier has a quota of 1M translation characters a month. On 10 Jan 2027, the Adopter Admin schedules a quota of 1.5M characters.

| Period | Quota in effect |
|---|---|
| 10 to 31 Jan 2027 | 1M characters |
| From 1 Feb 2027 | 1.5M characters |

## Key points

- A scheduled change can be replaced or cancelled before its effective date. The most recent value applies.
- Institutions assigned to the tier are notified of the change according to the [notification settings](../12-alerts-and-notifications/alert-catalogue.md).
- The edit screen lists the mapped services and assigned institutions. To move a service to another tier, click **Reassign Tier** next to it. To move an institution, click **Change Tier** next to it. Select the new tier, then click **Save Changes**.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The quota field cannot be edited | Quotas are changed only through **Schedule a change** |
| An additional task type is required | Task types cannot be added to an existing tier. Create a new tier that includes the task type |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The changes are saved to the tier, or the quota change is scheduled. |
| **Next** | Continue to [Tier status](tier-status.md). |

---

← [Create a tier](create-a-tier.md) &nbsp;|&nbsp; [Tier status](tier-status.md) →
