[Home](../../README.md) › Service Management

![Implementation path, step 3 of 6: Set up models, tiers and services.](../assets/strip-3.svg)

# Service Management

A service makes a registered model available to institutions. It connects the model to its endpoint, defines the price and specifies the allowed tiers.

| | |
|---|---|
| **Role** | Admin: create and manage. Moderator: manage |
| **Navigation** | **Catalog > Services** |

## Service lifecycle

![Service status: a new service is Unpublished. Publish makes it available. Unpublish stops it. Only an unpublished service can be deleted.](../assets/state-service.svg)

## In this section

| Page | Purpose |
|---|---|
| [Create a service](create-a-service.md) | Offer a model to institutions at a defined price |
| [Service registry](service-registry.md) | Find a service and review its configuration |
| [Service status](service-status.md) | Publish, unpublish or delete a service |
| [Edit a service](edit-a-service.md) | Update the endpoint, price or tiers |

## Key points

- A model can have multiple services. Create one service for each machine on which the model is hosted.
- Access to services is granted through the tier. The tier determines which published services are available to an institution. To use a service, the institution also needs a quota for its task type, a current budget and an API key with permission.

---

← [Tier status](../03-tier-management/tier-status.md) &nbsp;|&nbsp; [Create a service](create-a-service.md) →
