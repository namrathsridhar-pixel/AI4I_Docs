[Home](../../README.md) › [Service Management](README.md) › Create a service

# Create a service

Connect a registered model to its endpoint, define the price and map the permitted tiers. Then publish the service.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | **Catalog > Services > Create Service** |
| **Prerequisites** | The model is Active, at least one tier is Active, and the platform can reach the endpoint of the model |
| **Outcome** | Institutions on the mapped tiers can use the service |

## Process flow

![Create a service: choose the model, enter the Service ID and endpoint, set the price and tiers, create it, then publish it.](../assets/flow-create-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open **Catalog > Services** and click **Create Service**.
2. Select the **Model Task Type**, then the **Model Name**.
3. Complete the **Service ID** and enter the **Endpoint**.
4. Set the **Unit Size** and price, and select one or more tiers.
5. Click **Create Service**. AI4I Orchestrate verifies the endpoint before it saves the service.
6. Click the publish icon next to the service, then click **Confirm**.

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

- For LLM services, each input token is charged as either input or cached input, never as both.
- To make the reported spending equal to the number of units consumed, set the unit size and each price to 1,000.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Create Service** is not displayed | No tier is active. [Activate a tier](../03-tier-management/create-a-tier.md) first |
| The endpoint is rejected | Confirm that the platform can reach the address and that it contains no path after the host. If the endpoint enforces authentication, enter the token |
| The Service ID is rejected | The Service ID is already in use. The Service ID of a deleted service cannot be reused |
| The model is not listed | The model is Deprecated, or belongs to another task type |

## Next step

[Onboard an institution](../05-multi-tenancy/onboard-an-institution.md), or review the service in the [Service registry](service-registry.md).

---

← [Service Management](README.md) &nbsp;|&nbsp; [Service registry](service-registry.md) →
