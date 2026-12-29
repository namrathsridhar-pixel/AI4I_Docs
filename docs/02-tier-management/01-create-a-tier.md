[Home](../../README.md) › [Tier Management](README.md) › Create a tier

# Create a tier

Tiers allow the adopter to share its model capacity fairly. Each tier gives an institution capacity matched to its use case, criticality and scale, so that no institution can use so much that others lose access.

| | |
|---|---|
| **Objective** | Create a tier that sets how much model usage an institution is allowed. |
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Tiers > Create Tier** |
| **Prerequisites** | The monthly quota for each model task type and the rate limit of the tier are decided. |

## Process flow

![Create a tier: open Create Tier, enter the name, rate limit and quotas, create it, then activate it.](../assets/flow-create-a-tier.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Tiers** to open Tier Management. Click **Create Tier** to open the form.
2. Enter a **Tier Name** and **Description**. Under **Usage limits**, set the **Rate Limit (per minute)**. Under **Quotas**, select the **Task Type**, such as LLM or NMT. The **Unit** is filled in automatically. In **Limit**, enter the monthly quota: the total usage allowed each month, in the unit shown. To add a quota for another task type, click **Add Quota** and complete the new row.
3. Click **Create Tier** to save the tier. The new tier appears in the list with **Inactive** status.
4. Click the **Activate** icon in its **Actions** column. In the confirmation dialog, click **Activate**.

## Screen reference

![The Create Tier panel with tier name, description, rate limit per minute, and a quota for each model task type.](../assets/screen-create-tier.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Tier Name** | Yes | 2-100 characters. Must be unique |
| 2 | **Description** | No | Intended audience of the tier |
| 3 | **Rate Limit (per minute)** | No | Maximum number of requests per minute (RPM) for each institution, across all its API keys. Whole number from 1 to 2,147,483,647 (about 2.1B). If empty, the platform default applies |
| 4 | **Task Type** | Yes, at least one | Each task type can be added once |
| 5 | **Unit** | Automatic | Determined by the task type, for example tokens for LLM and characters for NMT |
| 6 | **Limit** | Yes | Monthly quota. Whole number from 1 to 100,000,000,000 (100B) |
| 7 | **Add Quota** | Optional | Adds a quota for another task type |

## Key points

- Include a quota for every model task type that institutions on the tier will use. Task types cannot be added after the tier is created, and requests for a task type without a quota are blocked.
- The rate limit is defined on the tier and covers all its task types. It applies to each institution, and requests from all its API keys are counted together. For example, with a limit of 100 and five API keys, the five keys can send 100 requests per minute in total.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown for the tier name | Another tier uses this name. Enter a unique name |
| The tier is not available for services or institutions | The tier is Inactive. Activate it (step 4) |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The tier appears in Tier Management with **Active** status and the model task types it covers. It can now be selected when a service is created. |
| **Related task** | Continue to [Create a service](../03-service-management/01-create-a-service.md). |

---

← [Tier Management](README.md) &nbsp;|&nbsp; [Edit a tier](02-edit-a-tier.md) →
