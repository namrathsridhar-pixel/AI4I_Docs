[Home](../../README.md) › [Service Management](README.md) › Create a service

# Create a service

You connect a registered model to its endpoint, set the price and select the tiers that can use it. Then you publish it.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | **Catalog > Services > Create Service** |
| **Before you start** | The model is Active, at least one tier is Active, and the platform can reach the model's endpoint |
| **Result** | Institutions on the selected tiers can use the service |

## Flow

![Create a service: choose the model, enter the Service ID and endpoint, set the price and tiers, create it, then publish it.](../assets/flow-create-a-service.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open **Catalog > Services** and click **Create Service**.
2. Select the **Model Task Type**, then the **Model Name**.
3. Complete the **Service ID** and enter the **Endpoint**.
4. Set the **Unit Size** and price, and select one or more tiers.
5. Click **Create Service**. AI4I Orchestrate tests the endpoint before it saves anything.
6. Click the publish icon next to the service, then click **Confirm**.

## Fields

![The Create Service panel with the model, Service ID, endpoint, token, hardware, unit size, prices, currency and tiers.](../assets/screen-create-service.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Model Task Type** | Yes | Select this first. It decides which models are listed |
| 2 | **Model Name** | Yes | Only active models are listed. The Model ID and submission date are filled in |
| 3 | **Service ID** | Yes | Starts with the model name. Complete it with the machine name or another detail. Must be unique and cannot be changed later |
| 4 | **Service Description** | No | 25-1000 characters |
| 5 | **Endpoint** | Yes | The address where the model is hosted, starting with `http://` or `https://`. See [What to enter as the endpoint](#what-to-enter-as-the-endpoint) |
| 6 | **Authentication Token** | No | Only if the endpoint needs one. It is never shown again |
| 7 | **Hardware Description** | No | 5-100 characters, for example NVIDIA: RTX 3090 |
| 8 | **Unit Type** | Filled in | Depends on the task type, for example tokens for LLM |
| 9 | **Unit Size** | Yes | The number of units one price covers: 1,000 or 1,000,000 |
| 10 | **Currency** | Yes | INR |
| 11 | **Price** | Yes | LLM has three prices: input, cached input and output tokens. Other types have one. A price can be zero |
| 12 | **Tier** | Yes, one or more | Only active tiers are listed |

For task types other than LLM, you also enter a **Service Name**: 5-100 characters, using letters, numbers, hyphens and slashes.

## What to enter as the endpoint

| Task type | Enter | Example |
|---|---|---|
| **LLM** | The host address only. AI4I Orchestrate adds `/v1/chat/completions` itself | `https://host.example` |
| **All other types** | The address given by the team that hosts the model | As given |

## Example

A translation service costs ₹20 for each 1,000,000 characters.

| Request | Calculation | Charge |
|---|---|---|
| 50,000 characters | 50,000 ÷ 1,000,000 × ₹20 | ₹1 |
| 2,000,000 characters | 2,000,000 ÷ 1,000,000 × ₹20 | ₹40 |

## Good to know

- In an LLM request, each input token is charged either as input or as cached input, never as both.
- If you want spend to equal the number of units used, set the unit size and every price to 1,000.

## If something goes wrong

| What you see | What to do |
|---|---|
| **Create Service** is not shown | No tier is active. [Activate a tier](../03-tier-management/create-a-tier.md) first |
| The endpoint is refused | Check the address, and that the platform can reach it. For LLM, remove any path after the host. If the endpoint needs a token, enter it |
| The Service ID is refused | It is already used. A deleted service's ID cannot be used again either |
| The model is not listed | It is Deprecated, or it has another task type |

## Next

[Onboard an institution](../05-multi-tenancy/onboard-an-institution.md), or check the service in the [service registry](service-registry.md).

---

← [Service Management](README.md) &nbsp;|&nbsp; [Service registry](service-registry.md) →
