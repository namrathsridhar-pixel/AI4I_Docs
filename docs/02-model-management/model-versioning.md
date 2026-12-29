[Home](../../README.md) › [Model Management](README.md) › Model versioning

# Model versioning

To release a new version, register the model again with the **same name** and a **new version**. Both versions can run side by side while applications move over.

| | |
|---|---|
| **Who** | Adopter Admin. A Moderator can register and deprecate versions |
| **Where** | **Catalog > Models** and **Catalog > Services** |
| **Before you start** | The new version is hosted and running |
| **Result** | Applications use the new version, and the old one is retired |

## Flow

![Release a new version. The Adopter Admin registers it with the same name and publishes a service for it. The application team switches to the new Service ID. When all applications have switched, the Adopter Admin unpublishes the old services and deprecates the old version.](../assets/flow-release-a-new-version.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. [Register](register-a-model.md) the new version with the same model name.
2. [Create and publish a service](../04-service-management/create-a-service.md) for it.
3. Give the application teams the new Service ID and ask them to switch.
4. When all applications have switched, [unpublish](../04-service-management/service-status.md) the old services.
5. [Deprecate](model-status.md) the old version.

## Good to know

- A new version never changes an earlier one. Each version has its own Model ID and its own services.
- Up to 5 versions of a model can be active at once, unless your deployment sets another limit.

## If something goes wrong

| What you see | What to do |
|---|---|
| The version is refused | It already exists, or too many versions are active. Use a new version, or deprecate an old one |
| You cannot tell if the old version is still used | Check its services in the [Model tab](../11-usage-dashboard/model.md) of the Usage Dashboard |

## Next

[Create a service](../04-service-management/create-a-service.md) for the new version.

---

← [View models](view-models.md) &nbsp;|&nbsp; [Model status](model-status.md) →
