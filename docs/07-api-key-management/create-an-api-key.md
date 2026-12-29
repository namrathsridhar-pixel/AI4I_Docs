[Home](../../README.md) › [API Key Management](README.md) › Create an API key

# Create an API key

Create a key so that an application can call AI services. You choose what the key can call, how much it can spend and when it expires.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys > Create API Key** |
| **Before you start** | The institution has a tier and a current budget, and the application has a budget share |
| **Result** | The application can send requests with the key |

## Flow

![Create an API key: enter its name, application and permissions, set its budget and expiry, create it and copy it.](../assets/flow-create-an-api-key.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open **Manage > API Keys** and click **Create API Key**.
2. Enter a name, then select the application and its permissions.
3. Set the budget share and the expiry.
4. Click **Create API Key**.
5. Click **Copy** and store the key safely before you close the panel.

> [!IMPORTANT]
> The full key is shown only once.

## Fields

![The Create API Key panel with key name, application, permissions, budget allocation and expiry in days.](../assets/screen-create-api-key.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Key Name** | Yes | Up to 100 characters. Use a name that shows its purpose |
| 2 | **Application** | Yes | Cannot be changed later |
| 3 | **Permissions** | Yes, at least one | The task types the key can call, such as LLM or ASR |
| 4 | **Budget Allocation** | Yes | A percentage of the application's budget. More than 0% |
| 5 | **Expiry (Days)** | Yes | 1-365 |

## Good to know

- Permissions are set by task type. A key with LLM permission can call every published LLM service in the institution's tier.
- The keys of one application can receive up to 100% of its budget together.

## If something goes wrong

| What you see | What to do |
|---|---|
| The application has no budget | [Give it a budget share](../06-applications/edit-an-application.md) first |
| The institution has no tier, or its budget period has ended | Ask your Adopter Admin to [assign or extend it](../05-multi-tenancy/assign-tier-and-budget.md) |
| The budget is refused | The application does not have that much left. Enter a smaller percentage |
| You lost the key | [Rotate it](rotate-an-api-key.md) to get a new one |

## Next

Give the application team what they need to start:

| They need | Where to get it |
|---|---|
| The API key | From step 5 |
| The platform's address | From your Adopter Admin |
| The **Service ID** of each service to call | From your Adopter Admin. For LLM, the application can also [list them](../09-ai-ml-model-types/README.md#standard-api-formats) with its key |

Then follow the key's use in the [Usage Dashboard](../11-usage-dashboard/README.md).

---

← [API Key Management](README.md) &nbsp;|&nbsp; [Edit an API key](edit-an-api-key.md) →
