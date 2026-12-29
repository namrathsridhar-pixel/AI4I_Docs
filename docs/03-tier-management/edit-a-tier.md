[Home](../../README.md) › [Tier Management](README.md) › Edit a tier

# Edit a tier

An active tier can be edited. A quota change takes effect at the start of the next month, so that the capacity of the current month is unaffected.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers**, edit icon |
| **Prerequisites** | The tier exists |
| **Outcome** | The new quota takes effect on the first day of the next month |

## Effective date of changes

| Change | Effective |
|---|---|
| Name or description | Immediately |
| Rate limit | Immediately. If the field is cleared, the platform default applies |
| Quota | First day of the next month |

## Process flow

![Change a quota: open the tier for editing, click Schedule a change, enter the new limit and confirm. The current quota remains in effect until the first day of next month.](../assets/flow-change-a-quota.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the edit icon next to the tier.
2. Click **Schedule a change** next to the quota.
3. Enter the new limit and click **Confirm Schedule**.

To change the name, description or rate limit, update the field and click **Save Changes**.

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
- The edit screen lists the mapped services and assigned institutions. Use **Reassign Tier** to move a service and **Change Tier** to move an institution.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The quota field cannot be edited | Quotas are changed only through **Schedule a change** |
| An additional task type is required | Task types cannot be added to an existing tier. Create a new tier that includes the task type |

## Next step

See [Tier status](tier-status.md) to deactivate or delete a tier.

---

← [Create a tier](create-a-tier.md) &nbsp;|&nbsp; [Tier status](tier-status.md) →
