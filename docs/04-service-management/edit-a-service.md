[Home](../../README.md) › [Service Management](README.md) › Edit a service

# Edit a service

A service can be edited while it is published. Institutions retain access during the update.

| | |
|---|---|
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Services**, edit icon |
| **Prerequisites** | If the endpoint changes, the new endpoint is running |
| **Outcome** | The service uses the updated configuration |

## Process flow

![Edit a service: click the edit icon, change the settings and save. A new endpoint is tested before it is saved.](../assets/flow-edit-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the edit icon next to the service.
2. Update the required settings.
3. Click **Save Changes**.

## Field reference

| Editable | Not editable |
|---|---|
| Description, endpoint, authentication token, hardware description, unit size, price, tiers | Service name, Service ID, task type, model |

## Effective date of changes

| Change | Effective |
|---|---|
| Price | Immediately. Earlier requests retain the previous price and are not recalculated |
| Tiers | From the next request. Institutions on an unmapped tier lose access |
| Endpoint | From the next request, after verification |

## Key points

If the authentication token field is left empty, the saved token is retained.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The changes are not saved | The new endpoint did not respond. Verify the address and save again |
| A different model or Service ID is required | These values are not editable. [Create a new service](create-a-service.md) |

## Next step

Review the updated configuration in the [Service registry](service-registry.md).

---

← [Service status](service-status.md) &nbsp;|&nbsp; [Multi Tenancy](../05-multi-tenancy/README.md) →
