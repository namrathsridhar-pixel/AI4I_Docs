[Home](../../README.md) › [Introduction](README.md) › Dependencies

# Dependencies

Each component of AI4I Orchestrate depends on others. This page shows what must be in place before a component can be used, and the effect when one of these changes.

## What each component requires

![What each component requires. Published service: Active model, reachable endpoint and Active tier. Tier assignment: Active tier with a mapped service. Application budget: institution budget. Service fallback: two published services of the same task type in the tier. API key: tier, current budget period and application budget. Request: Active key with permission, and a quota and published service for the task type.](../assets/pic-dependencies.svg)

| Component | Requirements | Details |
|---|---|---|
| **Service: publish** | Its model is Active. The endpoint can be reached. At least one Active tier is mapped | [Create a service](../04-service-management/01-create-a-service.md#conditions) |
| **Tier: assign to an institution** | The tier is Active and has at least one mapped service | [Assign tier and budget](../05-multi-tenancy/02-assign-tier-and-budget.md#conditions) |
| **Application: budget allocation** | The institution has a budget, and enough of it is unallocated | [Create an application](../06-applications/01-create-an-application.md#conditions) |
| **Service fallback** | The tier includes at least two published services of the same model task type | [Service fallback](../06-applications/03-service-fallback.md#conditions) |
| **API key: create** | The institution has an Active tier and a current budget period. The application has a budget allocation | [Create an API key](../07-api-key-management/01-create-an-api-key.md#conditions) |
| **Request** | The key is Active and has permission for the task type. The tier has a quota for the task type and a published service. The rate limit, quota and budget are not reached | [How access works](01-how-access-works.md#request-validation) |

## Effect of a change

| Change | Effect |
|---|---|
| **A model is deprecated** | It cannot be selected for new services. Its unpublished services cannot be published |
| **A service is unpublished, or its tier is unmapped** | Institutions on the tier lose access to the service. Fallbacks that use the service are no longer used |
| **An institution is assigned a different tier** | Only the services of the new tier are available. Fallbacks that use other services are no longer used and must be replaced. Quota usage is counted separately for each tier: it starts from zero on a tier that was not used this month, and the earlier count resumes on a tier that was. The budget does not change |
| **The budget period ends** | Requests are blocked, and API keys cannot be created. The Adopter Admin extends the end date |
| **An institution is suspended** | Its API keys become Inactive. They return to Active when the institution is reactivated |
| **An institution is deactivated** | Its API keys are permanently revoked. New keys must be created after reactivation. An institution that was never activated cannot be reactivated |
| **An API key expires** | The key becomes Inactive and cannot be edited or rotated. It keeps its budget allocation. Revoke it to return the unused budget to the application, then create a new key |

## What has to be removed first

| To do this | First do this |
|---|---|
| Deprecate a model | Unpublish all its services. A model without a service cannot be deprecated |
| Delete a service | Unpublish the service |
| Deactivate a tier | Unmap it from all services, and assign another tier to its institutions, including suspended and deactivated ones |
| Delete a tier | Deactivate the tier |
| Suspend or delete the only Institution Admin | Assign the Institution Admin role to another user |

## Key points

A tier needs both parts for each model task type: a **quota**, and at least one **published service**. If either is missing, institutions on the tier cannot use that task type.

## Related task

Continue with the [Readiness checklist](03-before-you-begin.md), or go to the [End-to-end setup](04-end-to-end-setup.md).

---

← [End-to-end setup](04-end-to-end-setup.md) &nbsp;|&nbsp; [Key terms](06-key-terms.md) →
