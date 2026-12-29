[Home](../../README.md) › [Applications](README.md) › Service fallback

# Service fallback

A service fallback keeps an application running when its main service has a problem. You choose a primary service and a backup. AI4I Orchestrate switches to the backup automatically.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | The institution's **Applications** tab, then the **Service fallbacks** icon |
| **Before you start** | The tier includes at least two published services of the same task type |
| **Result** | Every API key of the application uses the fallback when needed |

## How it works

![How a fallback works. The application sends a request. AI4I Orchestrate sends it to the primary service. If that service responds, the application gets the response. If not, AI4I Orchestrate sends the request to the fallback service. If that one does not respond either, the application gets an error.](../assets/flow-how-a-fallback-works.svg)

*Each column shows who acts.*

Nothing changes in the application itself. It keeps calling the same service.

## Flow

![Set a service fallback: open Service fallbacks, add a fallback, choose the primary and fallback services, and save.](../assets/flow-set-a-fallback.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the **Service fallbacks** icon next to the application.
2. Click **Add fallback**.
3. Select the **Primary service**, then the **Fallback service**.
4. Click **Save changes**.

## Fields

![The Service fallbacks dialog shows the tier and one fallback with its primary and fallback service.](../assets/screen-service-fallbacks.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | **Primary service** | The service the application normally calls |
| 2 | **Fallback service** | The backup. It must be published, in the same tier and of the same task type |
| 3 | **Add fallback** | Adds another pair, for another primary service. Use **Remove** to delete a pair |

## When a fallback is used

| Situation | Is the fallback used? |
|---|---|
| The primary service takes too long, cannot be reached or has a server error | Yes |
| The request itself is wrong, for example a field is missing | No |
| The primary service is unpublished or no longer in the tier | No |

## Good to know

- With the same model, the output stays consistent. With a different model, the output may differ, so choose one that suits the application.
- A fallback does not guarantee that every request succeeds. The backup can have a problem too.

## If something goes wrong

| What you see | What to do |
|---|---|
| **Save changes** is disabled | Every fallback needs both a primary and a fallback service |
| No other service can be selected | The tier has only one published service of this task type |
| A saved fallback is marked as no longer available | Its service was unpublished or left the tier. Replace or remove it, then save |

## Next

See how often fallbacks are used in the [Usage Dashboard](../11-usage-dashboard/applications.md).

---

← [Edit an application](edit-an-application.md) &nbsp;|&nbsp; [API Key Management](../07-api-key-management/README.md) →
