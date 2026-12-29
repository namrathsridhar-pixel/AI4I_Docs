[Home](../../README.md) › [RBAC](README.md) › Role and permission mapping

# Role and permission mapping

What each role can do. **All** means every institution, and **Own** means the user's own institution. A dash means that the task is not part of that role.

## Models, services and tiers

| Task | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| View models | Yes | Yes | - | Yes | - |
| Register, deprecate or activate a model | Yes | Yes | - | - | - |
| Create a service | Yes | - | - | - | - |
| View, edit, publish, unpublish or delete a service | Yes | Yes | - | - | - |
| Create and manage tiers | Yes | - | - | - | - |

## Institutions, applications and API keys

| Task | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| Create institutions and change their status | All | - | - | - | - |
| Assign a tier and budget | All | - | - | - | - |
| Manage users and their roles | All | - | - | Own | - |
| Manage applications and service fallbacks | All | - | - | Own | - |
| Create, edit, rotate or revoke API keys | All | - | - | Own | - |

## Usage, alerts and logs

| Task | Adopter Admin | Moderator | Usage Viewer | Institution Admin | User |
|---|---|---|---|---|---|
| View the Usage Dashboard | All | - | All | Own | - |
| View logs and traces | All | All | - | Own | - |
| Configure alerts and notifications | Yes | - | - | - | - |
| Subscribe to optional notifications | - | - | - | Own | - |

## Exploring services

| Who | Can try |
|---|---|
| **Adopter Admin, Moderator, Institution Admin, User** | The services available in the [Playground](../14-orchestrate-portal/playground.md) |
| **Guest** | LLM, ASR, TTS and NMT, unless your deployment sets another list |
| **Visitor** | LLM |

## Good to know

Everyone with a personal account can edit their own [profile](../14-orchestrate-portal/profile.md) and [password](../14-orchestrate-portal/password-management.md).

## Next

[Assign a role](assign-roles.md) to a user.

---

← [Role management](role-management.md) &nbsp;|&nbsp; [User and role assignment](assign-roles.md) →
