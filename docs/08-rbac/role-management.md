[Home](../../README.md) › [RBAC](README.md) › Role management

# Role management

AI4I Orchestrate provides predefined roles. Roles are assigned to users and do not require configuration.

## Adopter roles

| Role | Responsibilities |
|---|---|
| **Adopter Admin** | Onboards institutions and manages their tier, budget and status<br/>Registers models, and creates tiers and services<br/>Manages users, applications and API keys for any institution<br/>Configures alerts, and reviews usage and logs across the platform |
| **Moderator** | Registers models and their versions, and deprecates earlier versions<br/>Edits, publishes, unpublishes and deletes services<br/>Reviews request logs for all institutions |
| **Usage Viewer** | Reviews usage and spending for all institutions |
| **User** (Adopter User) | Explores and evaluates the available services |

## Institution roles

| Role | Responsibilities |
|---|---|
| **Institution Admin** | Manages the institution's users, applications and API keys<br/>Allocates the institution's budget to applications and API keys<br/>Reviews the institution's usage, budget, quota and logs<br/>Manages optional notification subscriptions |
| **User** (Institution User) | Explores and evaluates the available services |

## Access without a personal account

| Type | Definition |
|---|---|
| **Guest** | A shared account with access to LLM, ASR, TTS and NMT services by default |
| **Visitor** | An unauthenticated user with access to LLM services |

## Key points

- Each user has one role at a time.
- The implementation team provides the first Adopter Admin account. The first Institution Admin is the contact specified when the institution is [onboarded](../05-multi-tenancy/onboard-an-institution.md).

## Next step

Review the [Role and permission mapping](permission-mapping.md).

---

← [RBAC](README.md) &nbsp;|&nbsp; [Role and permission mapping](permission-mapping.md) →
