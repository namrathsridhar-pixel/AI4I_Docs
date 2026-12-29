[Home](../../README.md) › [RBAC](README.md) › Role management

# Role management

AI4I Orchestrate comes with ready-made roles. You assign them to people. You do not need to create or change them.

## Adopter roles

**Adopter Admin**

- Onboards institutions, and sets their tier, budget and status
- Creates tiers, registers models, and creates and prices services
- Manages users, applications and API keys for any institution
- Configures alerts, and follows usage and logs for the whole platform

**Moderator**

- Registers models and their versions, and deprecates old ones
- Edits, publishes, unpublishes and deletes services
- Follows request logs for all institutions

**Usage Viewer**

- Follows usage and spending for all institutions

**User** (also called Adopter User)

- Explores and tries the available services

## Institution roles

**Institution Admin**

- Manages the institution's users, applications and API keys
- Shares the institution's budget between applications and keys
- Follows the institution's usage, budget, quota and logs
- Chooses which optional notifications the institution receives

**User** (also called Institution User)

- Explores and tries the available services

## Without a personal account

- **Guest:** a shared account for trying some services.
- **Visitor:** someone who has not signed in. A visitor can take a quick first look.

## Good to know

- Each user has one role at a time.
- The first Adopter Admin account comes from your implementation team. The first Institution Admin is the contact named when the institution is [onboarded](../05-multi-tenancy/onboard-an-institution.md).

## Next

See the [Role and permission mapping](permission-mapping.md).

---

← [RBAC](README.md) &nbsp;|&nbsp; [Role and permission mapping](permission-mapping.md) →
