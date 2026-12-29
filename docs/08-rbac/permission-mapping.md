[Home](../../README.md) › [RBAC](README.md) › Role and permission mapping

# Role and permission mapping

The following tables define the permissions of each role. **All** refers to every institution, and **Own** refers to the user's institution. A dash (-) indicates that the permission is outside the scope of the role.

## Models, services and tiers

| Permission | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| View models | Yes | Yes | - | Yes | - |
| Register, deprecate or activate a model | Yes | Yes | - | - | - |
| Create a service | Yes | - | - | - | - |
| View, edit, publish, unpublish or delete a service | Yes | Yes | - | - | - |
| Create and manage tiers | Yes | - | - | - | - |

## Institutions, applications and API keys

| Permission | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| Create institutions and change their status | All | - | - | - | - |
| Assign a tier and budget | All | - | - | - | - |
| Manage users and their roles | All | - | - | Own | - |
| Manage applications and service fallbacks | All | - | - | Own | - |
| Create, edit, rotate or revoke API keys | All | - | - | Own | - |

## Usage, alerts and logs

| Permission | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| View the Usage Dashboard | All | - | All | Own | - |
| View logs and traces | All | All | - | Own | - |
| Configure alerts and notifications | Yes | - | - | - | - |
| Subscribe to optional notifications | - | - | - | Own | - |

## Service evaluation in the portal

| Role | Available services |
|---|---|
| **Adopter Admin, Moderator, Institution Admin, User** | All services in the [Playground](../14-orchestrate-portal/playground.md) |
| **Guest** | LLM, ASR, TTS and NMT by default |
| **Visitor** | LLM |

## Key points

Every user with a personal account can manage their own [profile](../14-orchestrate-portal/profile.md) and [password](../14-orchestrate-portal/password-management.md).

## Next step

[Assign a role](assign-roles.md) to a user.

---

← [Role management](role-management.md) &nbsp;|&nbsp; [User and role assignment](assign-roles.md) →
