[Home](../../README.md) › Tier Management

# Tier Management

A tier is a named set of usage limits. You create a few tiers and assign one to each institution, so you do not have to set limits one institution at a time.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers** |

![Tier status: a new tier is Inactive. Activate makes it Active. It can be deactivated when nothing uses it, then activated again or deleted.](../assets/state-tier.svg)

## In this section

| Page | What it helps you do |
|---|---|
| [Create a tier](create-a-tier.md) | Set a quota and a rate limit, and make the tier available |
| [Edit a tier](edit-a-tier.md) | Change its details, rate limit or quota |
| [Tier status](tier-status.md) | Activate, deactivate or delete a tier |

## What a tier sets

| Limit | What it means | Starts again |
|---|---|---|
| **Quota** | How much an institution can use of each task type in a month | On the 1st of every month |
| **Rate limit** | How many requests are allowed per minute (RPM) | Every minute |

## The tier list

![Tier Management. A list of tiers with their status, task types, number of services and institutions, and actions.](../assets/screen-tier-list.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | Edit | Changes the tier's details, rate limit or quota |
| 2 | Deactivate | Takes an active tier out of use |
| 3 | Activate | Makes the tier available |
| 4 | Delete | Removes a deactivated tier for good |

Search by name, or filter by task type or status. Click a tier's name to see its limits.

## Good to know

- Every institution on a tier gets the same quota and rate limit.
- When the quota for one task type runs out, only that task type stops. The others keep working.

---

← [Model status](../02-model-management/model-status.md) &nbsp;|&nbsp; [Create a tier](create-a-tier.md) →
