[Home](../../README.md) › Tier Management

![Implementation path, step 3 of 6: Set up models, tiers and services.](../assets/strip-3.svg)

# Tier Management

A tier is a named set of usage limits. Each institution is assigned one tier, which applies the same limits to every institution assigned to it.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers** |

## Limits defined by a tier

| Limit | Definition | Reset |
|---|---|---|
| **Quota** | Maximum monthly usage for each task type | First day of each month |
| **Rate limit** | Maximum number of requests per minute (RPM) | Every minute |

## Tier lifecycle

![Tier status: a new tier is Inactive. Activate makes it Active. It can be deactivated when it is not mapped or assigned, then activated again or deleted.](../assets/state-tier.svg)

## In this section

| Page | Purpose |
|---|---|
| [Create a tier](create-a-tier.md) | Define the quota and rate limit, and activate the tier |
| [Edit a tier](edit-a-tier.md) | Update the details, rate limit or quota |
| [Tier status](tier-status.md) | Activate, deactivate or delete a tier |

## Tier list

![Tier Management. A list of tiers with their status, task types, number of services and institutions, and actions.](../assets/screen-tier-list.svg)

*Illustrative screen with sample data.*

| # | Action | Description |
|---|---|---|
| 1 | **Edit** | Updates the details, rate limit or quota |
| 2 | **Deactivate** | Deactivates an active tier |
| 3 | **Activate** | Makes the tier available for use |
| 4 | **Delete** | Permanently removes a deactivated tier |

Search by tier name, or filter by task type or status. Select a tier name to view its limits.

## Key points

When the quota for a task type is exhausted, only requests for that task type are blocked. Other task types remain available.

---

← [Model status](../02-model-management/model-status.md) &nbsp;|&nbsp; [Create a tier](create-a-tier.md) →
