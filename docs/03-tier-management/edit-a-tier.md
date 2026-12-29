[Home](../../README.md) › [Tier Management](README.md) › Edit a tier

# Edit a tier

You can change a tier while institutions are using it. A quota change waits until the start of the next month, so nobody loses capacity in the middle of a month.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers**, then the edit icon |
| **Before you start** | The tier exists |
| **Result** | The new quota applies on the 1st of next month |

## When a change applies

| Change | Applies |
|---|---|
| Name or description | At once |
| Rate limit | At once. Clear the field to return to the platform default |
| Quota | On the **1st of next month** |

## Flow

![Change a quota: open the tier for editing, click Schedule a change, enter the new limit and confirm. The current quota applies until the 1st of next month.](../assets/flow-change-a-quota.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the edit icon next to the tier.
2. Click **Schedule a change** next to the quota.
3. Enter the new limit and click **Confirm Schedule**.

To change the name, description or rate limit, update the field and click **Save Changes**.

## Fields

![The Schedule quota change dialog shows the current quota and asks for the new limit.](../assets/screen-schedule-quota.svg)

*Illustration with sample data.*

## Example

The Standard tier allows 1,000,000 translation characters a month. On 10 January, the Adopter Admin schedules 1,500,000.

| Date | Quota that applies |
|---|---|
| 10 to 31 January | 1,000,000 |
| From 1 February | 1,500,000 |

## Good to know

- You can schedule another value or cancel the change at any time before the 1st. The last value counts.
- Institutions on the tier can be told about the change by [email](../12-alerts-and-notifications/alert-catalogue.md).
- The edit screen also lists the services and institutions that use the tier. Use **Reassign Tier** to move a service, and **Change Tier** to move an institution.

## If something goes wrong

| What you see | What to do |
|---|---|
| The quota field cannot be edited | This is expected. Use **Schedule a change** instead |
| You need another task type | It cannot be added to this tier. Create a new tier that includes it |

## Next

See [Tier status](tier-status.md) to take a tier out of use.

---

← [Create a tier](create-a-tier.md) &nbsp;|&nbsp; [Tier status](tier-status.md) →
