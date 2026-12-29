[Home](../../README.md) › [API Key Management](README.md) › Create an API key

# Create an API key

Create an API key to authorise an application to access AI services. The key defines the permitted task types, the budget and the expiry.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Manage > API Keys > Create API Key** |
| **Prerequisites** | The institution has a tier and a current budget, and the application has a budget allocation |
| **Outcome** | The application can authenticate its requests |

## Process flow

![Create an API key: enter its name, application and permissions, set its budget and expiry, create it and copy it.](../assets/flow-create-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open **Manage > API Keys** and click **Create API Key**.
2. Enter the key name, then select the application and the permissions.
3. Set the budget allocation and the expiry.
4. Click **Create API Key**.
5. Click **Copy** and store the key securely before you close the panel.

> [!IMPORTANT]
> The complete key is displayed only once.

## Field reference

![The Create API Key panel with key name, application, permissions, budget allocation and expiry in days.](../assets/screen-create-api-key.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Key Name** | Yes | Up to 100 characters. Use a name that identifies the purpose of the key |
| 2 | **Application** | Yes | Cannot be changed after creation |
| 3 | **Permissions** | Yes, at least one | Permitted task types, such as LLM or ASR |
| 4 | **Budget Allocation** | Yes | Percentage of the application's budget. Must be greater than 0% |
| 5 | **Expiry (Days)** | Yes | 1-365 |

## Key points

- Permissions apply to task types. A key with LLM permission can access every published LLM service in the institution's tier.
- The total allocation to the keys of an application cannot exceed 100% of its budget.
- [Rotate](rotate-an-api-key.md) each key before its expiry date and on a regular schedule.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The application has no budget | [Allocate a budget](../06-applications/edit-an-application.md) to the application first |
| The institution has no tier, or its budget period has ended | Request the [assignment or extension](../05-multi-tenancy/assign-tier-and-budget.md) from the Adopter Admin |
| The budget allocation is rejected | The value exceeds the unallocated budget of the application. Enter a lower percentage |
| The key was not saved | [Rotate the key](rotate-an-api-key.md) to obtain a new one |

## Next step

Provide the application team with the following information:

| Information | Source |
|---|---|
| API key | Step 5 of this procedure |
| Platform URL | Adopter Admin |
| **Service ID** of each service | Adopter Admin. For LLM services, the application can also [retrieve the list](../09-ai-ml-model-types/README.md#openai-compatible-endpoints) with its API key |

---

← [API Key Management](README.md) &nbsp;|&nbsp; [Edit an API key](edit-an-api-key.md) →
