[Home](../../README.md) › [RBAC](README.md) › Resource-level access control

# Resource-level access control

Access is checked in layers. Each action or request must pass every layer that applies to it.

![A request from an application passes four layers: the API key and its permissions, the institution with its tier and budget period, the limits (rate limit, budget and quota), and the service. An action in the portal passes two layers: the role and the institution.](../assets/pic-access-layers.svg)

## Who can use each resource

| Resource | Managed by | Used by |
|---|---|---|
| **Models** | Adopter Admin, Moderator | Applications, through a service |
| **Services** | Adopter Admin, Moderator | Institutions whose tier includes them |
| **Applications and API keys** | Institution Admin, Adopter Admin | The institution that owns them |
| **Usage and logs** | - | See the [permission mapping](permission-mapping.md) |

## What an application sees when access is refused

| Missing | Code | Meaning |
|---|---|---|
| A valid, active API key | `401` | Not authenticated |
| Permission for the task type | `403` | Not allowed |
| A tier, or a current budget period | `403` | Not allowed |
| Room in the rate limit, the budget, or the quota for the task type | `429` | Limit reached |
| A published service with this Service ID | `404` | Not found |
| The service in the institution's tier | `403` | Not allowed |

## Good to know

You do not give access to services one by one. To give an institution another service, add its tier to the [service](../04-service-management/edit-a-service.md).

## Next

See the full order of checks in [How access works](../00-introduction/how-access-works.md).

---

← [User and role assignment](assign-roles.md) &nbsp;|&nbsp; [AI/ML Model types](../09-ai-ml-model-types/README.md) →
