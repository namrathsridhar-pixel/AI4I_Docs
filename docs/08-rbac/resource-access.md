[Home](../../README.md) › [RBAC](README.md) › Resource-level access control

# Resource-level access control

Access is checked in layers. A request or action must pass every layer that applies to it.

![Layers of access: role, institution, tier and API key](../assets/access-layers.svg)

| Resource | Who can use it | Limited by |
|---|---|---|
| **Models** | Adopter Admin and Moderator manage; Institution Admin views | Role |
| **Services** | Any institution whose tier includes them | Role to manage; tier and key permission to call |
| **Applications and API keys** | Institution Admin and Adopter Admin | Role and institution |
| **Usage and logs** | See the [permission table](permission-mapping.md) | Role and institution |
| **Policies** | Adopter Admin manages; Institution Admin views | Role |

## Calling a service with an API key

| If this is missing | The request gets |
|---|---|
| A valid, active API key | `401` Not authenticated |
| Permission for the task type | `403` Not allowed |
| An active tier, or a current budget period | `403` Not allowed |
| Budget, or quota for that task type | `429` Limit reached |
| A published service with that Service ID | `404` Not found |
| The service in the institution's tier | `403` Not allowed |

---

← [User and role assignment](assign-roles.md) &nbsp;|&nbsp; [AI/ML Model types](../09-ai-ml-model-types/README.md) →
