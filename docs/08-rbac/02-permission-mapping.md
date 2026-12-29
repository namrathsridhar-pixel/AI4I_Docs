[Home](../../README.md) › [RBAC](README.md) › Role and permission mapping

# Role and permission mapping

The following tables define the permissions of each role. **All** refers to every institution, and **Own** refers to the user's institution. A dash (-) indicates that the permission is outside the scope of the role.

## Models, services and tiers

| Permission | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| View models | Yes | Yes | - | Yes | - |
| Register, deprecate or activate a model | Yes | Yes | - | - | - |
| Create, view, edit, publish, unpublish or delete a service | Yes | Yes | - | - | - |
| Create and manage tiers | Yes | - | - | - | - |

## Institutions, applications and API keys

| Permission | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| Create institutions and change their status | All | - | - | - | - |
| View institution details | All | - | - | Own | - |
| Edit institution details | All | - | - | - | - |
| Assign a tier and budget | All | - | - | - | - |
| Review the audit log through the API | All | - | - | - | - |
| Manage users and their roles | All | - | - | Own | - |
| Manage applications and service fallbacks | All | - | - | Own | - |
| View, rename, rotate or revoke API keys | All | - | - | Own | - |
| Create API keys and set their budget | Default organisation | - | - | Own | - |

## Usage, alerts and logs

| Permission | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| View the Usage Dashboard | All | - | All | Own | - |
| View logs and traces | All | All | - | Own | - |
| Configure alerts and notifications | Yes | - | - | - | - |
| Subscribe to optional alerts and notifications, and add recipients | - | - | - | Own | - |

## Try It Now in the portal

| Role | Available services |
|---|---|
| **Adopter Admin, Moderator, Institution Admin, User** | All services in the [Playground](../14-orchestrate-portal/05-playground.md) |
| **Usage Viewer** | Not available |
| **Guest** | LLM, ASR, TTS and NMT, up to 10 requests per hour for each service |
| **Anonymous user** | One service (LLM by default), up to 5 requests per hour |

## Key points

Every user with a personal account can also delete their account, except the Adopter Admin and the Moderator. Every user with a personal account can manage their own [profile](../14-orchestrate-portal/04-profile.md) and [password](../14-orchestrate-portal/03-password-management.md).

## Related task

[Assign a role](03-assign-roles.md) to a user.

---

← [Role management](01-role-management.md) &nbsp;|&nbsp; [User and role assignment](03-assign-roles.md) →
