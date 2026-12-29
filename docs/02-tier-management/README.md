[Home](../../README.md) › Tier Management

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
| **Rate limit** | Maximum number of requests per minute (RPM), across all API keys of the institution | Every minute |

## Tier lifecycle

![Tier status: a new tier is Inactive. Activate makes it Active. It can be deactivated when it is not mapped or assigned, then activated again or deleted.](../assets/state-tier.svg)

## In this section

| Page | Purpose |
|---|---|
| [Create a tier](01-create-a-tier.md) | Define the quota and rate limit, and activate the tier |
| [Edit a tier](02-edit-a-tier.md) | Update the details, rate limit or quota |
| [Tier status](03-tier-status.md) | Activate, deactivate or delete a tier |

## Screen reference

![Tier Management. A list of tiers with their status, task types, number of services and institutions, and actions.](../assets/screen-tier-list.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Edit** | Updates the details, rate limit or quota |
| 2 | **Deactivate** | Deactivates an active tier |
| 3 | **Activate** | Makes the tier available for use |
| 4 | **Delete** | Permanently removes a deactivated tier |

Search by tier name, or filter by task type or status. The **Services** and **Institutions** columns show how many use the tier. Select a tier name to view its rate limit, quotas, **Upcoming changes**, mapped services and assigned institutions.

## Key points

When the quota for a task type is exhausted, only requests for that task type are blocked. Other task types remain available.

---

← [Model status](../01-model-management/04-model-status.md) &nbsp;|&nbsp; [Create a tier](01-create-a-tier.md) →
