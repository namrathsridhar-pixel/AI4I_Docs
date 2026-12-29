[Home](../../README.md) › [RBAC](README.md) › Role management

# Role management

AI4I Orchestrate provides predefined roles. Roles are assigned to users and do not require configuration.

## Adopter roles

| Role | Responsibilities |
|---|---|
| **Adopter Admin** | Registers models and publishes services<br/>Creates tiers with quotas and rate limits, and sets service pricing<br/>Onboards institutions and assigns each a tier and budget<br/>Manages the users and applications of any institution, and views, rotates or revokes its API keys<br/>Configures alerts, and monitors platform health, usage and budgets |
| **Moderator** | Registers models and their versions, and deprecates earlier versions<br/>Creates, edits, publishes, unpublishes and deletes services<br/>Reviews request logs for all institutions |
| **Usage Viewer** | Reviews usage and spending for all institutions<br/>Receives the scheduled usage report by email |
| **User** (Adopter User) | Explores available models through the portal. Added by the Adopter Admin, or self-registered. The role of a self-registered user cannot be changed |

## Institution roles

| Role | Responsibilities |
|---|---|
| **Institution Admin** | Creates applications and API keys for the institution<br/>Allocates its budget across applications and API keys<br/>Onboards institution users and manages their access<br/>Tracks the institution's budget and usage against its assigned tier<br/>Manages the optional alerts and notifications of the institution, and their recipients |
| **User** (Institution User) | Signs in to explore available models in the portal. Added by the Institution Admin |

## Access without a personal account

| Type | Definition |
|---|---|
| **Guest** | A user of the shared guest account. Can explore the published LLM, ASR, TTS and NMT services in the Playground, with up to 10 requests per hour for each service. The limit is the same for LLM and NLP services |
| **Anonymous user** | A user who is not signed in. Can explore one published service (LLM by default) in the Playground, with up to 5 requests per hour. The limit is the same for LLM and NLP services |

## Key points

- Each user has one role at a time.
- The implementation team provides the first Adopter Admin account. The first Institution Admin is the contact entered when the institution is [onboarded](../05-multi-tenancy/01-onboard-an-institution.md).

## Related task

Review the [Role and permission mapping](02-permission-mapping.md).

---

← [RBAC](README.md) &nbsp;|&nbsp; [Role and permission mapping](02-permission-mapping.md) →
