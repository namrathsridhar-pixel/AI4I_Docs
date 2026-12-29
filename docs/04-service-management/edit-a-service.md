[Home](../../README.md) › [Service Management](README.md) › Edit a service

# Edit a service

You can change a service while it is published. Institutions keep their access while you edit.

| | |
|---|---|
| **Who** | Adopter Admin, Moderator |
| **Where** | **Catalog > Services**, then the edit icon |
| **Before you start** | If the endpoint changes, the new one is running |
| **Result** | The service uses the new settings |

## Flow

![Edit a service: click the edit icon, change the settings and save. A new endpoint is tested before it is saved.](../assets/flow-edit-a-service.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the edit icon next to the service.
2. Change the settings you need.
3. Click **Save Changes**.

## Fields

| Can be changed | Cannot be changed |
|---|---|
| Description, endpoint, authentication token, hardware description, unit size, price, tiers | Service name, Service ID, task type, model |

## When a change applies

| Change | Applies |
|---|---|
| Price | As soon as you save. Earlier requests keep the old price and are never calculated again |
| Tiers | From the next request. Institutions on a tier you remove lose access |
| Endpoint | From the next request, after it has been tested |

## Good to know

Leave the authentication token empty to keep the saved one.

## If something goes wrong

| What you see | What to do |
|---|---|
| The changes are not saved | The new endpoint did not respond. Check the address and try again |
| You need another model or Service ID | These cannot be changed. [Create a new service](create-a-service.md) |

## Next

Check the result in the [service registry](service-registry.md).

---

← [Service status](service-status.md) &nbsp;|&nbsp; [Multi Tenancy](../05-multi-tenancy/README.md) →
