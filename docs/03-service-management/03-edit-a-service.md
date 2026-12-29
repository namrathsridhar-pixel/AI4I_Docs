[Home](../../README.md) › [Service Management](README.md) › Edit a service

# Edit a service

A service can be edited while it is published. Institutions keep access during the update. A change applies to every institution that uses the service.

| | |
|---|---|
| **Objective** | View a service and edit its settings. |
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Services**, edit icon |
| **Prerequisites** | At least one service exists. If the endpoint changes, the new endpoint is running. |

## Conditions

| Condition | If it is not met |
|---|---|
| At least one Active tier stays selected | The changes cannot be saved |
| A new endpoint can be reached by AI4I Orchestrate | An error is shown, and the changes are not saved |

## Process flow

![Edit a service: click the edit icon, change the settings and save. A new endpoint is tested before it is saved.](../assets/flow-edit-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Catalog**, click **Services** to open Services Management. Click the name of a service to see its configuration. To change its settings, click the edit icon in its **Actions** column.
2. In the edit form, update the **Endpoint**, **Authentication Token**, **Hardware Description**, pricing or **Tier** as needed. For LLM services, review the **Input Token Price**, **Cached Input Token Price** and **Output Token Price** for the selected **Unit Size**.
3. Click **Save Changes**.

> [!NOTE]
> A price change applies from the moment it is saved. Earlier requests keep the old price, later requests use the new price, and past spend is never recalculated.

## Editable settings

| Editable | Not editable |
|---|---|
| Description, endpoint, authentication token, hardware description, unit size, price, tiers | Service name, Service ID, task type, model |

For a description of each field, see [Create a service](01-create-a-service.md#screen-reference).

## Effective date of changes

| Change | Effective |
|---|---|
| Price | Immediately. Earlier requests keep the previous price and are not recalculated |
| Tiers | From the next request. Institutions on an unmapped tier lose access |
| Endpoint | From the next request, after verification |

## Key points

- If the authentication token field is left empty, the saved token is kept. A saved token can be replaced, but not removed.
- The endpoint is tested only when the endpoint is changed. After you change only the token, send a [test request](../06-api-key-management/02-send-a-test-request.md).

## Troubleshooting

| Issue | Resolution |
|---|---|
| The changes are not saved | The new endpoint did not respond. Check the endpoint, then click **Save Changes** again |
| A different model or Service ID is required | These values are not editable. [Create a new service](01-create-a-service.md) |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The changes are saved to the service, and its status is unchanged. |
| **Related task** | Continue to [Service registry](02-service-registry.md) to review the updated configuration. |

---

← [Service registry](02-service-registry.md) &nbsp;|&nbsp; [Service status](04-service-status.md) →
