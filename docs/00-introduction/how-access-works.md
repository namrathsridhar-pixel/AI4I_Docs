[Home](../../README.md) › [Introduction](README.md) › How access works

# How access works

Six building blocks decide who can use which model, how much and at what price. Each one sets a limit for the next.

![The six building blocks in order: model, tier and service are set by the Adopter Admin; the institution gets a tier and budget; the application and API key are created by the Institution Admin.](../assets/pic-access-chain.svg)

## The building blocks

| Block | What it is | What it controls |
|---|---|---|
| **Model** | An AI model registered on the platform | What can be offered |
| **Tier** | A named set of usage limits | The monthly quota for each task type, and the rate limit |
| **Service** | A model connected to the endpoint where it runs | The price, and which tiers can use it |
| **Institution** | An organisation with one tier and one budget | Which services it can use, and its total spend |
| **Application** | A solution built by the institution | Its share of the institution's budget |
| **API key** | The credential an application sends with each request | Its share of the application's budget, and the task types it can call |

## Three limits that work together

![Three separate limits. Rate limit: requests per minute, set on the tier. Quota: units per month for each task type, set on the tier. Budget: money, set on the institution.](../assets/pic-limits.svg)

A request is refused as soon as any one of them is reached, even if the others still have room.

## What is checked on each request

![What AI4I Orchestrate checks on each request, in order: the API key, the permission for the task type, the tier and budget period, the rate limit, budget and quota, and the service. If any check fails the request is refused with an error code.](../assets/flow-request-check.svg)

*Each column shows who acts.*

## Good to know

- One model can have several services, for example one for each machine it runs on.
- When the quota for one task type runs out, only that task type stops. The others keep working.
- When the budget runs out, every request stops until the budget is increased.
- The rate limit is set on the tier. Each API key has its own count, which starts again every minute. When it is reached, wait until the next minute and send the request again.

## Next

Continue with [Roles and menu](roles-and-menu.md), or go straight to [End-to-end setup](end-to-end-setup.md).

---

← [Introduction](README.md) &nbsp;|&nbsp; [Roles and menu](roles-and-menu.md) →
