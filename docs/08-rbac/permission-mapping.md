[Home](../../README.md) › [RBAC](README.md) › Role and permission mapping

# Role and permission mapping

**All** means every institution. **Own** means the user's own institution. A dash means no access.

## Portal and profile

| Capability | Visitor | Guest | User | Moderator | Adopter Admin | Institution Admin | Usage Viewer |
|---|---|---|---|---|---|---|---|
| Sign in | - | Shared account | Yes | Yes | Yes | Yes | Yes |
| Edit own profile, change password | - | - | Yes | Yes | Yes | Yes | Yes |
| Try services in the portal | LLM | LLM, ASR, TTS, NMT | Yes | Yes | Yes | Yes | - |

The services open to guests can be changed for your deployment.

## Models, services and tiers

| Capability | Visitor | Guest | User | Moderator | Adopter Admin | Institution Admin | Usage Viewer |
|---|---|---|---|---|---|---|---|
| View models | - | - | - | Yes | Yes | Yes | - |
| Register, deprecate or activate a model | - | - | - | Yes | Yes | - | - |
| View services | - | - | - | Yes | Yes | - | - |
| Create a service | - | - | - | - | Yes | - | - |
| Edit, publish, unpublish or delete a service | - | - | - | Yes | Yes | - | - |
| Create and manage tiers | - | - | - | - | Yes | - | - |

## Institutions, applications and keys

| Capability | Visitor | Guest | User | Moderator | Adopter Admin | Institution Admin | Usage Viewer |
|---|---|---|---|---|---|---|---|
| Create institutions and change their status | - | - | - | - | All | - | - |
| Assign a tier and budget | - | - | - | - | All | - | - |
| Manage institution users | - | - | - | - | All | Own | - |
| Change a user's role | - | - | - | - | All | Own | - |
| Manage applications | - | - | - | - | All | Own | - |
| Create, edit, rotate or revoke API keys | - | - | - | - | All | Own | - |

## Monitoring and governance

| Capability | Visitor | Guest | User | Moderator | Adopter Admin | Institution Admin | Usage Viewer |
|---|---|---|---|---|---|---|---|
| View the usage dashboard | - | - | - | - | All | Own | All |
| View logs and traces | - | - | - | All | All | Own | - |
| Configure alerts and notifications | - | - | - | - | Yes | - | - |
| Subscribe to notifications | - | - | - | - | - | Own | - |
| Receive alert emails | - | - | - | Monitoring | Yes | Yes | - |
| Policies | - | - | - | - | Manage | View | - |

---

← [Role management](role-management.md) &nbsp;|&nbsp; [User and role assignment](assign-roles.md) →
