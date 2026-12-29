[Home](../../README.md) › [Applications](README.md) › Service fallback

# Service fallback

A service fallback keeps an application working when one of its services is unavailable. If the primary service is unavailable, requests from every API key of the application are sent to the fallback service.

| | |
|---|---|
| **Objective** | Set the service that receives an application's requests when its primary service is unavailable. |
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Applications** tab of the institution, **Service fallbacks** icon |
| **Prerequisites** | The institution has at least one onboarded application. Its tier includes at least two published services of the same model task type. |

## Conditions

| Condition | If it is not met |
|---|---|
| The institution has a tier | Fallbacks cannot be configured. The Adopter Admin assigns a tier first |
| The tier includes **another published service of the same model task type** as the primary service | No fallback is possible for that task type. The portal shows “No other service is available in this Tier” |
| Both services are published and mapped to the tier of the institution | The service is not listed |
| Both services have the same model task type. The models can be different | The service is not listed |
| The primary service is not already used in another fallback of the application | The service is not listed as a primary service again |

**Example.** The Standard tier has the following services.

| Model task type | Services in the tier | Is a fallback possible? |
|---|---|---|
| LLM | `sample-llm-8b/gpu-1` and `sample-llm-8b/gpu-2`, both published | Yes |
| NMT | `indic-translate/v2`, published | No. The tier has only one published NMT service |
| ASR | `speech-recogniser/1`, unpublished | No. The tier has no published ASR service |

To make a fallback possible, the Adopter Admin [creates and publishes](../03-service-management/01-create-a-service.md) enough services of the same task type and maps them to the tier. In this example, NMT needs one more published service and ASR needs two.

## How it works

![How a fallback works. The application sends a request to the primary service. If the response is successful, the application receives it. If the service times out, is unreachable or returns a server error, and a valid fallback is set, the request is sent to the fallback service. In all other cases, the application receives an error.](../assets/flow-how-a-fallback-works.svg)

*Each column identifies who performs the action.*

No change is required in the application. It continues to call the primary service.

## Process flow

![Set a service fallback. A fallback is possible only if the tier includes another published service of the same model task type. If it does, add a fallback, select the primary and fallback services, and save. The dialog shows whether both services use the same model.](../assets/flow-set-a-fallback.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the **Applications** tab, find the application and click the **Service fallbacks** icon in its **Actions** column. The tooltip shows whether fallbacks are configured.
2. In the **Service fallbacks** dialog, check the tier of the application, then click **Add fallback**.
3. Under **Fallback 1**, select the **Primary service**, then select the **Fallback service** to use when the primary service is unavailable. Only published services of the tier with the same model task type as the primary service are listed. To add another pair, click **Add fallback**. To remove a pair, click **Remove**.
4. Click **Save changes**. You can save only when every fallback has both a primary and a fallback service selected.

> [!NOTE]
> If the fallback service uses a different model from the primary service, the dialog shows “Different model. Output may differ when used.” Select a fallback whose output is acceptable for the application. With the same model, the output stays consistent.

## Screen reference

![The Service fallbacks dialog shows the tier and one fallback with its primary and fallback service.](../assets/screen-service-fallbacks.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Primary service** | The service that the application calls |
| 2 | **Fallback service** | The backup service. Must be published, mapped to the same tier and of the same task type |
| 3 | **Add fallback** | Adds a fallback for another primary service. **Remove** deletes a fallback |

## Fallback conditions

| Condition | Fallback used |
|---|---|
| The primary service times out, is unreachable or returns a server error | Yes |
| The request is invalid, for example a required field is missing | No |
| The primary service is unpublished or no longer mapped to the tier | No |

## Key points

- Fallbacks are optional.
- A request processed by the fallback service is priced at the price of the fallback service. Check its price before you select it.
- A fallback does not guarantee that every request succeeds. The request fails if the fallback service is also unavailable.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Save changes** is disabled | Select both a primary and a fallback service for every fallback |
| No service is listed, or the portal shows “No other service is available in this Tier” | The tier has fewer than two published services of the same task type. Ask the Adopter Admin to publish and map the missing services |
| The services cannot be loaded | Click **Retry** |
| A saved fallback is marked as unavailable | Its service is unpublished or no longer mapped to the tier. Select another service or click **Remove them**, then click **Save changes** |

## Outcome and related task

| | |
|---|---|
| **Outcome** | When a primary service is unavailable, the application's requests are routed to its fallback service. |
| **Related task** | Continue to [Create an API key](../06-api-key-management/01-create-an-api-key.md), or review fallback usage in the [Usage Dashboard](../09-usage-dashboard/05-applications.md). |

---

← [Edit an application](02-edit-an-application.md) &nbsp;|&nbsp; [API Key Management](../06-api-key-management/README.md) →
