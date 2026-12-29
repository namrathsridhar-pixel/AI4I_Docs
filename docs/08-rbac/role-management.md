[Home](../../README.md) › [RBAC](README.md) › Role management

# Role management

AI4I Orchestrate provides predefined roles. Roles are assigned to users and do not require configuration.

## Adopter roles

| Role | Responsibilities |
|---|---|
| **Admin** | Registers models and publishes services<br/>Creates tiers with quotas and rate limits, and sets service pricing<br/>Onboards institutions and assigns each a tier and budget<br/>Manages users, applications and API keys for any institution<br/>Configures alerts, and monitors platform health, usage and budgets |
| **Moderator** | Registers models and their versions, and deprecates earlier versions<br/>Creates, edits, publishes, unpublishes and deletes services<br/>Reviews request logs for all institutions |
| **Usage Viewer** | Reviews usage and spending for all institutions |
| **User** (Adopter User) | Explores available models through the portal. Added by the Admin, or self-registered |

## Institution roles

| Role | Responsibilities |
|---|---|
| **Institution Admin** | Creates applications and API keys for the institution<br/>Allocates its budget across applications and API keys<br/>Onboards institution users and manages their access<br/>Tracks the institution's budget and usage against its assigned tier<br/>Manages the optional alerts and notifications of the institution, and their recipients |
| **User** (Institution User) | Signs in to explore available models in the portal. Added by the Institution Admin |

## Access without a personal account

| Type | Definition |
|---|---|
| **Guest** | A shared account with access to LLM, ASR, TTS and NMT services by default |
| **Visitor** | An unauthenticated user with access to LLM services |

## Key points

- Each user has one role at a time.
- The implementation team provides the first Admin account. The first Institution Admin is the contact entered when the institution is [onboarded](../05-multi-tenancy/onboard-an-institution.md).

## Next step

Review the [Role and permission mapping](permission-mapping.md).

---

← [RBAC](README.md) &nbsp;|&nbsp; [Role and permission mapping](permission-mapping.md) →
