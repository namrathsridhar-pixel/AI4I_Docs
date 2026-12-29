[Home](../../README.md) › [Introduction](README.md) › How access works

# How access works

Six components define which models an institution can use, how much it can use and at what price. Each component works within the limits of the one before it.

![The six building blocks in order: model, tier and service are configured by the Adopter Admin; the institution is assigned a tier and budget; the application and API key are created by the Institution Admin.](../assets/pic-access-chain.svg)

## Components

| Component | Definition | What it controls |
|---|---|---|
| **Model** | An AI model in the registry | Model availability |
| **Tier** | A named set of usage limits | Monthly quota for each task type, and rate limit |
| **Service** | A model connected to its endpoint | Price, and the tiers allowed to use it |
| **Institution** | An organisation with one tier and one budget | Accessible services and total spending |
| **Application** | A solution built by the institution | Budget allocation within the institution, and service fallbacks |
| **API key** | The credential an application sends with each request | Budget allocation within the application, and allowed task types |

## Usage limits

![Three separate limits. Rate limit: requests per minute across all API keys of the institution, set on the tier. Quota: units per month for each task type, set on the tier. Budget: amount in rupees, set on the institution and shared with its applications and API keys.](../assets/pic-limits.svg)

The three limits are independent. A request is blocked when any one of them is reached.

## Request validation

AI4I Orchestrate validates each API request in the following order.

![What AI4I Orchestrate checks on each request, in order: the API key, the permission for the task type, the tier and budget period, the rate limit, budget and quota, and the service. If any check fails, the request is blocked with an error code.](../assets/flow-request-check.svg)

*Each column identifies who performs the action.*

## Key points

- A model can have multiple services, for example one for each machine on which it is hosted.
- When the quota for a task type is exhausted, only requests for that task type are blocked. Other task types remain available.
- The budget is shared in three levels: institution, application and API key. When an API key has used its allocation, only the requests of that key are blocked, and other keys keep working. To unblock the key, [increase its budget](../07-api-key-management/03-edit-an-api-key.md). When the whole budget of the institution is used, all its keys are blocked.
- The rate limit is defined on the tier. It applies to each institution as a whole: requests from all its API keys are counted together. The count resets every minute.

## Related task

Continue with [Roles and navigation](02-roles-and-menu.md), or proceed to the [End-to-end setup](04-end-to-end-setup.md).

---

← [Introduction](README.md) &nbsp;|&nbsp; [Roles and navigation](02-roles-and-menu.md) →
