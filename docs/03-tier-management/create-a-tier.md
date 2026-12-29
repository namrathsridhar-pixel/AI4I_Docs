[Home](../../README.md) › [Tier Management](README.md) › Create a tier

# Create a tier

You set the tier's limits, then activate it. Only an active tier can be used for services and institutions.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Tiers > Create Tier** |
| **Before you start** | You know the rate limit, and the monthly quota for each task type |
| **Result** | The tier is **Active** and ready to use |

## Flow

![Create a tier: open Create Tier, enter the name, rate limit and quotas, create it, then activate it.](../assets/flow-create-a-tier.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open **Catalog > Tiers** and click **Create Tier**.
2. Enter the name, the rate limit and a quota for each task type.
3. Click **Create Tier**. The tier appears in the list as **Inactive**.
4. Click the **Activate** icon next to the tier, then click **Activate** to confirm.

## Fields

![The Create Tier panel with tier name, description, rate limit per minute, and a quota for each model task type.](../assets/screen-create-tier.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Tier Name** | Yes | 2-100 characters. Must be unique |
| 2 | **Description** | No | Who the tier is for |
| 3 | **Rate Limit (per minute)** | No | The most requests allowed per minute (RPM). Leave it empty to use the platform default |
| 4 | **Model Task Type** | Yes, at least one | Each task type can be added once |
| 5 | **Unit** | Filled in | Depends on the task type, for example tokens for LLM |
| 6 | **Limit** | Yes | The monthly quota. A whole number from 1 to 100,000,000,000 |
| 7 | **Add Quota** | - | Adds a row for another task type |

## Good to know

- Add every task type the tier will need. You cannot add a new one after the tier is created.
- The rate limit is set on the tier and covers all its task types. Each API key has its own count, so one key's traffic does not use up another key's allowance.

## If something goes wrong

| What you see | What to do |
|---|---|
| An error on **Tier Name** | Another tier already has this name. Choose a different one |
| The tier cannot be selected for a service or an institution | It is still Inactive. Activate it (step 4) |

## Next

[Create a service](../04-service-management/create-a-service.md) and select this tier.

---

← [Tier Management](README.md) &nbsp;|&nbsp; [Edit a tier](edit-a-tier.md) →
