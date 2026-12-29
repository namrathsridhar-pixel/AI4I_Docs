[Home](../../README.md) › [Applications](README.md) › Service fallback

# Service fallback

A service fallback keeps an application working when one of its services is unavailable. If the primary service is unavailable, requests from every API key of the application are sent to the fallback service.

| | |
|---|---|
| **Objective** | Set the service that receives an application's requests when its primary service is unavailable. |
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Applications** tab of the institution, **Service fallbacks** icon |
| **Prerequisites** | The institution has at least one onboarded application, and its tier includes at least two published services of the same task type. |

## How it works

![How a fallback works. The application sends a request. AI4I Orchestrate sends it to the primary service. If that service responds, the application receives the response. If not, AI4I Orchestrate sends the request to the fallback service. If the fallback service also fails, the application receives an error.](../assets/flow-how-a-fallback-works.svg)

*Each column identifies who performs the action.*

No change is required in the application. It continues to call the primary service.

## Process flow

![Set a service fallback: open Service fallbacks, add a fallback, choose the primary and fallback services, and save.](../assets/flow-set-a-fallback.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the **Applications** tab, find the application and click the **Service fallbacks** icon in its **Actions** column. The tooltip shows whether fallbacks are configured.
2. In the **Service fallbacks** dialog, check the tier of the application, then click **Add fallback**.
3. Under **Fallback 1**, select the **Primary service**, then select the **Fallback service** to use when the primary service is unavailable. To add another pair, click **Add fallback**. To remove a pair, click **Remove**.
4. Click **Save changes**. You can save only when every fallback has both a primary and a fallback service selected.

> [!NOTE]
> If the fallback service uses a different model from the primary service, the dialog shows “Different model. Output may differ when used.” Select a fallback whose output is acceptable for the application. With the same model, the output stays consistent.

## Field reference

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
- A fallback does not guarantee that every request succeeds. The request fails if the fallback service is also unavailable.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Save changes** is disabled | Select both a primary and a fallback service for every fallback |
| No fallback service is listed | The tier includes only one published service of this task type |
| A saved fallback is marked as unavailable | Its service is unpublished or no longer mapped to the tier. Select another service or click **Remove**, then click **Save changes** |

## Outcome and next step

| | |
|---|---|
| **Outcome** | When a primary service is unavailable, the application's requests are routed to its fallback service. |
| **Next** | Continue to [Create an API key](../07-api-key-management/create-an-api-key.md), or review fallback usage in the [Usage Dashboard](../11-usage-dashboard/applications.md). |

---

← [Edit an application](edit-an-application.md) &nbsp;|&nbsp; [API Key Management](../07-api-key-management/README.md) →
