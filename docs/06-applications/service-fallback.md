[Home](../../README.md) › [Applications](README.md) › Service fallback

# Service fallback

A service fallback maintains application availability when a primary service is unavailable. AI4I Orchestrate automatically routes the application's requests to the configured fallback service.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Applications** tab of the institution, **Service fallbacks** icon |
| **Prerequisites** | The tier includes at least two published services of the same task type |
| **Outcome** | The fallback applies to all API keys of the application |

## How it works

![How a fallback works. The application sends a request. AI4I Orchestrate sends it to the primary service. If that service responds, the application receives the response. If not, AI4I Orchestrate sends the request to the fallback service. If the fallback service also fails, the application receives an error.](../assets/flow-how-a-fallback-works.svg)

*Each column identifies who performs the action.*

No change is required in the application. It continues to call the primary service.

## Process flow

![Set a service fallback: open Service fallbacks, add a fallback, choose the primary and fallback services, and save.](../assets/flow-set-a-fallback.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the **Service fallbacks** icon next to the application.
2. Click **Add fallback**.
3. Select the **Primary service**, then the **Fallback service**.
4. Click **Save changes**.

## Field reference

![The Service fallbacks dialog shows the tier and one fallback with its primary and fallback service.](../assets/screen-service-fallbacks.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Primary service** | The service that the application calls |
| 2 | **Fallback service** | The secondary service. Must be published, mapped to the same tier and of the same task type |
| 3 | **Add fallback** | Adds a fallback for another primary service. **Remove** deletes a fallback |

## Fallback conditions

| Condition | Fallback used |
|---|---|
| The primary service times out, is unreachable or returns a server error | Yes |
| The request is invalid, for example a required field is missing | No |
| The primary service is unpublished or no longer mapped to the tier | No |

## Key points

- When both services use the same model, the output remains consistent. When the models differ, the output may differ. Select a model that is suitable for the application.
- A fallback does not guarantee that every request succeeds. The request fails if the fallback service is also unavailable.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Save changes** is disabled | Select both a primary and a fallback service for every fallback |
| No fallback service is listed | The tier includes only one published service of this task type |
| A saved fallback is marked as unavailable | Its service is unpublished or no longer mapped to the tier. Replace or remove the fallback, then save |

## Next step

Review fallback usage in the [Usage Dashboard](../11-usage-dashboard/applications.md).

---

← [Edit an application](edit-an-application.md) &nbsp;|&nbsp; [API Key Management](../07-api-key-management/README.md) →
