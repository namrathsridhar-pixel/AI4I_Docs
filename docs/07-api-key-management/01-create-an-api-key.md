[Home](../../README.md) › [API Key Management](README.md) › Create an API key

# Create an API key

An API key is the credential that an application uses to authenticate its requests to models. Each key belongs to one application and receives an allocation from that application's budget.

| | |
|---|---|
| **Objective** | Create an API key that gives an onboarded application access to models. |
| **Role** | Institution Admin: applications of own institution. Adopter Admin: applications of the *default organisation* |
| **Navigation** | **Manage > API Keys > Create API Key** |
| **Prerequisites** | The application is onboarded and has a budget allocation. The permissions, budget allocation and expiry of the key are decided. |

## Conditions

| Condition | If it is not met |
|---|---|
| The institution has an Active tier | The key cannot be created. The Adopter Admin assigns a tier first |
| The budget period of the institution has not ended | The key cannot be created. The Adopter Admin extends the end date first |
| The application has a budget allocation | The key cannot be created. [Allocate a budget](../06-applications/02-edit-an-application.md) to the application first |
| Enough of the application's budget is unallocated | The key cannot be created. [Reduce the budget of another key](03-edit-an-api-key.md) or increase the budget of the application first |
| For each selected permission, the tier has a quota and a published service of that task type | The key is created, but requests for that task type are blocked |

## Process flow

![Create an API key: enter its name, application and permissions, set its budget and expiry, create it and copy it.](../assets/flow-create-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Manage**, click **API Keys** to open API Key Management. Click **Create API Key** to open the form.
2. Enter a **Key Name**, select the **Application** that will use the key, and choose the **Permissions** it needs. **Select All** selects every permission in the list. Check the number of selected permissions.
3. Enter the required **Budget Allocation** as a percentage of the application's budget. Set the **Expiry (Days)** between 1 and 365.
4. Click **Create API Key**.
5. The panel stays open and shows the new key at the top. Click **Copy** and store the key securely before you close the panel.

> [!IMPORTANT]
> The full API key is shown only once and cannot be retrieved later. If it is lost, [rotate the key](04-rotate-an-api-key.md) to issue a new one. If it was exposed, rotate it and then click **Revoke old key**, so that the old key stops immediately. See [Rotate or revoke](04-rotate-an-api-key.md#rotate-or-revoke).

> [!NOTE]
> The **Application** list shows only the applications of your own organisation. Keys for the applications of an institution are created by its Institution Admin.

> [!NOTE]
> Use a **Key Name** that identifies its purpose, such as Web App or Mobile App for two keys under one application. Each key belongs to the application selected when it is created and cannot be reassigned to another application.

## Screen reference

![The Create API Key panel with key name, application, permissions, budget allocation and expiry in days.](../assets/screen-create-api-key.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Key Name** | Yes | Up to 100 characters. Use a name that identifies the purpose of the key |
| 2 | **Application** | Yes | Cannot be changed after creation |
| 3 | **Permissions** | Yes, at least one | Allowed task types, such as LLM or ASR. **LANGUAGE-DETECTION** applies to text, and **AUDIO-LANG-DETECTION** to speech. Only the task types enabled in the deployment are listed |
| 4 | **Budget Allocation** | Yes | Percentage of the application's budget. Must be greater than 0% |
| 5 | **Expiry (Days)** | Yes | 1-365. The default is 30. The expiry cannot be changed after the key is created |

## Key points

- Institution Admins receive an email 10, 5 and 1 days before an API key expires. The expiry of a key cannot be extended. Create a new key and update the application before that date.
- Permissions apply to task types. A key with permission for a task type, such as LLM or NMT, can access every published service of that task type in the institution's tier. A permission has no effect if the tier has no quota or no published service for that task type.
- The total allocation to the keys of an application cannot exceed 100% of its budget.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The application has no budget | [Allocate a budget](../06-applications/02-edit-an-application.md) to the application first |
| The institution has no tier, or its budget period has ended | Request the [assignment or extension](../05-multi-tenancy/02-assign-tier-and-budget.md) from the Adopter Admin |
| An error is shown for the budget allocation | The value exceeds the unallocated budget of the application. Enter a lower percentage |
| The key is not in the list | The key was not created. Correct the error shown and create it again |
| The key is in the list, but its value was not copied | [Rotate the key](04-rotate-an-api-key.md) to obtain a new value |

## Information for the application

| Information | Source |
|---|---|
| API key | Step 5 of this procedure |
| AI4I Orchestrate URL | Adopter Admin |
| **Service ID** of each service | Adopter Admin. For LLM services, the application can also [retrieve the list](../09-ai-ml-model-types/README.md#openai-compatible-endpoints) with its API key |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The application has an API key with the defined permissions, budget allocation and expiry. |
| **Related task** | Add the information listed above to the application, then continue to [Send a test request](02-send-a-test-request.md). |

---

← [API Key Management](README.md) &nbsp;|&nbsp; [Send a test request](02-send-a-test-request.md) →
