[Home](../../README.md) › [Service Management](README.md) › Create a service

# Create a service

A service is a model hosted on a specific machine and made available through the endpoint of that machine, with its own pricing and the tiers allowed to use it. A model can have more than one service.

| | |
|---|---|
| **Objective** | Create a service by linking a model to its endpoint, setting its price and choosing the tiers that can access it. |
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Services > Create Service** |
| **Prerequisites** | The model is registered, at least one tier is Active, and AI4I Orchestrate can reach the endpoint where the model is hosted. |

## Conditions

| Condition | If it is not met |
|---|---|
| The model is **Active** | The model is not listed under **Model Name** |
| At least one tier is **Active** | **Create Service** is not shown. The Adopter Admin creates and activates a tier first. A Moderator can then create the service, but cannot create tiers |
| The tier has a quota for the model task type of the service | Requests for this task type are blocked for institutions on the tier |
| AI4I Orchestrate can reach the endpoint and receives a valid response to its test request | An error is shown, and the service is not saved. By default, private and internal addresses are not accepted. If the models run on a private network, ask the implementation team to allow them |
| The Service ID and the Service Name are unique, also among deleted services | An error is shown, and the service is not saved |

## Process flow

![Create a service: choose the model, enter the Service ID and endpoint, and a Service Name except for LLM, set the price and tiers, create it, then publish it.](../assets/flow-create-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Services** to open Services Management. Click **Create Service** to open the form.
2. Select the **Task Type**, such as LLM or NMT, and the **Model Name**. The **Model ID** and **Model Submission Date** are filled in automatically. The list does not show versions, so check the **Model ID** if the model has more than one version.
3. The **Service ID** starts with the model name, which is filled in automatically. Complete it with the machine name or other details that identify this service, then enter a **Service Description**. For task types other than LLM, also enter a **Service Name**. Enter the **Endpoint** where the model is hosted. For LLM, enter only the address and port of the model server, for example `https://host.example:8000`, because AI4I Orchestrate adds the path. For every other task type, enter the full URL, for example `https://host.example:8000/v2/models/sample/infer`. The endpoint is required for every model task type, including NLP. If the endpoint requires authentication, also enter its **Authentication Token**. Otherwise, leave the token blank. Add a **Hardware Description**, such as NVIDIA: RTX 3090.
4. The **Unit Type** is filled in automatically for the selected task type, such as tokens for LLM or characters for NMT. Select the **Unit Size**. For LLM services, enter the **Input Token Price**, **Cached Input Token Price** and **Output Token Price** for that unit size. All three prices are required and can be zero. For other task types, enter the **Price per unit size**. The default **Currency** is INR. Under **Tier**, select at least one tier that should have access to the service. Select tiers that have a quota for this model task type.
5. Click **Create Service**. AI4I Orchestrate tests the endpoint before it saves the service.
6. In Services Management, click the publish icon in the **Actions** column of the new service, then click **Confirm** in the confirmation dialog.

> [!NOTE]
> For a configuration where the numerical spend should equal the number of units consumed, set **Unit Size** and each applicable price to 1,000. For LLM services, set all three token prices to this value. The dashboard still reports spend in the selected currency.

## Screen reference

![The Create Service panel with the model, Service ID, endpoint, token, hardware, unit size, prices, currency and tiers.](../assets/screen-create-service.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Task Type** | Yes | Determines the models listed in the next field |
| 2 | **Model Name** | Yes | Lists active models only. The Model ID and submission date are completed automatically |
| 3 | **Service ID** | Yes | Prefilled with the model name. Complete it with the machine name or another identifier. 5-255 characters: letters, numbers, hyphens and forward slashes. Underscores are allowed except for LLM. For LLM, the maximum is 100 characters. Must be unique. Cannot be changed after creation |
| 4 | **Service Description** | No | 25-1000 characters |
| 5 | **Endpoint** | Yes | Required for every task type. Starts with `http://` or `https://`.<br/>**LLM:** address and port only, for example `https://host.example:8000`. AI4I Orchestrate adds `/v1/chat/completions`.<br/>**Other task types (NLP):** the full URL, for example `https://host.example:8000/v2/models/sample/infer` |
| 6 | **Authentication Token** | No | Required only if the endpoint requires authentication. Otherwise, leave it blank |
| 7 | **Hardware Description** | No | 5-100 characters, for example NVIDIA: RTX 3090 |
| 8 | **Unit Type** | Automatic | Determined by the task type, for example tokens for LLM and characters for NMT |
| 9 | **Unit Size** | Yes | Number of units covered by one price: 1,000 (1K) or 1,000,000 (1M) |
| 10 | **Currency** | Yes | INR is selected by default |
| 11 | **Price** | Yes | LLM: separate prices for input, cached input and output tokens. Other task types: one price. Each price is a whole number from ₹0 to ₹1Cr for the selected unit size. For a small price, select 1M units: ₹20 for each 1M is the same as ₹0.02 for each 1K |
| 12 | **Tier** | Yes, at least one | Lists active tiers only |

For task types other than LLM, a **Service Name** is also required: 5-100 characters, using letters, numbers, hyphens and forward slashes. It must be unique and cannot be changed after creation.

## Example

A translation service is priced at ₹20 for each 1M characters.

| Usage | Calculation | Spend |
|---|---|---|
| 50K characters | 50K ÷ 1M × ₹20 | ₹1 |
| 2M characters | 2M ÷ 1M × ₹20 | ₹40 |

## Key points

- Each input token is priced as either input or cached input, never as both.
- A service must be priced, mapped to a tier and published before institutions can use it. Its spend counts against the budget of the institution.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Create Service** is not shown | No tier is active. The Adopter Admin [activates a tier](../03-tier-management/01-create-a-tier.md) first |
| An error is shown for the endpoint | For LLM, enter only the address and port, without a path. Check that AI4I Orchestrate can reach the endpoint where the model is hosted. If the endpoint requires authentication, enter the token |
| An error is shown for the Service ID | The Service ID is already in use. The Service ID of a deleted service cannot be reused |
| The model is not listed | The model is Deprecated, or belongs to another task type |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The service is created and published. Institutions on the selected tiers can use it once they have a tier and budget assigned. |
| **Related task** | The Adopter Admin continues to [Onboard an institution](../05-multi-tenancy/01-onboard-an-institution.md). |

---

← [Service Management](README.md) &nbsp;|&nbsp; [Service registry](02-service-registry.md) →
