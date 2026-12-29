[Home](../../README.md) › [Tier Management](README.md) › Create a tier

# Create a tier

Define the usage limits of the tier, then activate it. Only an active tier can be mapped to services and assigned to institutions.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers > Create Tier** |
| **Prerequisites** | The rate limit and the monthly quota for each task type are approved |
| **Outcome** | The tier is **Active** |

## Process flow

![Create a tier: open Create Tier, enter the name, rate limit and quotas, create it, then activate it.](../assets/flow-create-a-tier.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open **Catalog > Tiers** and click **Create Tier**.
2. Enter the tier name, the rate limit and a quota for each task type.
3. Click **Create Tier**. The tier is listed with **Inactive** status.
4. Click the **Activate** icon next to the tier, then click **Activate** to confirm.

## Field reference

![The Create Tier panel with tier name, description, rate limit per minute, and a quota for each model task type.](../assets/screen-create-tier.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Tier Name** | Yes | 2-100 characters. Must be unique |
| 2 | **Description** | No | Intended audience of the tier |
| 3 | **Rate Limit (per minute)** | No | Maximum number of requests per minute (RPM). If empty, the platform default applies |
| 4 | **Model Task Type** | Yes, at least one | Each task type can be added once |
| 5 | **Unit** | Automatic | Determined by the task type, for example tokens for LLM |
| 6 | **Limit** | Yes | Monthly quota. Whole number from 1 to 100,000,000,000 (100B) |
| 7 | **Add Quota** | Optional | Adds a quota for another task type |

## Key points

- Include every task type that the tier requires. Task types cannot be added after the tier is created.
- The rate limit is defined on the tier and covers all its task types. It is counted separately for each API key.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The tier name is rejected | Another tier uses this name. Enter a unique name |
| The tier is not available for services or institutions | The tier is Inactive. Activate it (step 4) |

## Next step

[Create a service](../04-service-management/create-a-service.md) and map it to this tier.

---

← [Tier Management](README.md) &nbsp;|&nbsp; [Edit a tier](edit-a-tier.md) →
