[Home](../../README.md) › [Service Management](README.md) › Create a service

# Create a service

A service is a registered model hosted on a specific machine and made available through the endpoint of that machine, with its own pricing and the tiers allowed to use it. A model can have more than one service.

| | |
|---|---|
| **Objective** | Create a service by linking a registered model to its endpoint, setting its price and choosing the tiers that can access it. |
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Services > Create Service** |
| **Prerequisites** | The model is registered, at least one tier is Active, and the platform can reach the endpoint where the model is hosted. |

## Process flow

![Create a service: choose the model, enter the Service ID and endpoint, set the price and tiers, create it, then publish it.](../assets/flow-create-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Services** to open Services Management. Click **Create Service** to open the form.
2. Select the **Model Task Type**, such as LLM, and the **Model Name**. The **Model ID** and **Model Submission Date** are filled in automatically.
3. The **Service ID** starts with the model name, which is filled in automatically. Complete it with the machine name or other details that identify this service, then enter a **Service Description**. Enter the **Endpoint** where the model is hosted. If the endpoint requires authentication, enter its **Authentication Token**. Add a **Hardware Description**, such as NVIDIA: RTX 3090.
4. Under **Pricing & Access**, the **Unit Type** is filled in automatically for the selected task type, such as tokens for LLM. Select the **Unit Size**. For LLM services, enter the **Input Token Price**, **Cached Input Token Price** and **Output Token Price** for that unit size. All three prices are required and can be zero. For other task types, enter the **Price per unit size**. Select the **Currency**. Under **Tier**, select at least one tier that should have access to the service.
5. Click **Create Service**. The platform tests the endpoint before it saves the service.
6. In Services Management, click the publish icon next to the new service, then click **Confirm** in the confirmation dialog.

> [!NOTE]
> For a configuration where the numerical spend should equal the number of units consumed, set **Unit Size** and each applicable price to 1,000. For LLM services, set all three token prices to this value. The dashboard still reports spend in the selected currency.

## Field reference

![The Create Service panel with the model, Service ID, endpoint, token, hardware, unit size, prices, currency and tiers.](../assets/screen-create-service.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Model Task Type** | Yes | Determines the models listed in the next field |
| 2 | **Model Name** | Yes | Lists active models only. The Model ID and submission date are completed automatically |
| 3 | **Service ID** | Yes | Prefilled with the model name. Complete it with the machine name or another identifier. Must be unique. Cannot be changed after creation |
| 4 | **Service Description** | No | 25-1000 characters |
| 5 | **Endpoint** | Yes | Base URL of the model host, starting with `http://` or `https://`. See [Endpoint format](#endpoint-format) |
| 6 | **Authentication Token** | No | Required only when the endpoint enforces authentication. The saved token is never displayed |
| 7 | **Hardware Description** | No | 5-100 characters, for example NVIDIA: RTX 3090 |
| 8 | **Unit Type** | Automatic | Determined by the task type, for example tokens for LLM |
| 9 | **Unit Size** | Yes | Number of units covered by one price: 1,000 (1K) or 1,000,000 (1M) |
| 10 | **Currency** | Yes | INR |
| 11 | **Price** | Yes | LLM: separate prices for input, cached input and output tokens. Other task types: one price. Zero is permitted |
| 12 | **Tier** | Yes, at least one | Lists active tiers only |

For task types other than LLM, a **Service Name** is also required: 5-100 characters, using letters, numbers, hyphens and forward slashes.

## Endpoint format

Enter the base URL only. AI4I Orchestrate appends the path for each request.

| Task type | Enter | Path appended by the platform |
|---|---|---|
| **LLM** | `https://host.example` | `/v1/chat/completions` |
| **All other task types** | `https://host.example` | `/v2/models/<model_name>/infer` |

## Example

A translation service is priced at ₹20 for each 1M characters.

| Request | Calculation | Charge |
|---|---|---|
| 50K characters | 50K ÷ 1M × ₹20 | ₹1 |
| 2M characters | 2M ÷ 1M × ₹20 | ₹40 |

## Key points

- Each input token is priced as either input or cached input, never as both.
- A service must be priced, mapped to a tier and published before institutions can use it. Its spend counts against the budget of the institution.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Create Service** is not displayed | No tier is active. [Activate a tier](../03-tier-management/create-a-tier.md) first |
| The endpoint is rejected | Confirm that the platform can reach the address and that it contains no path after the host. If the endpoint enforces authentication, enter the token |
| The Service ID is rejected | The Service ID is already in use. The Service ID of a deleted service cannot be reused |
| The model is not listed | The model is Deprecated, or belongs to another task type |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The service is created and published. Institutions on the selected tiers can use it once they have a tier and budget assigned. |
| **Next** | Continue to [Onboard an institution](../05-multi-tenancy/onboard-an-institution.md). |

---

← [Service Management](README.md) &nbsp;|&nbsp; [Service registry](service-registry.md) →
