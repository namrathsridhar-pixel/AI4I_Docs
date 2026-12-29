[Home](../../README.md) › [Model Management](README.md) › Model versioning

# Model versioning

A new version is registered with the **same model name** and a **new version identifier**. Both versions can be used while applications switch over.

| | |
|---|---|
| **Objective** | Release a new version of a model, switch applications to it and deprecate the earlier version. |
| **Role** | Adopter Admin, Moderator |
| **Navigation** | **Catalog > Models** and **Catalog > Services** |
| **Prerequisites** | The new version is hosted and running on your servers. |

## Conditions

| Condition | If it is not met |
|---|---|
| The model name is the same, and the version is new | An error is shown. Enter a version that is not registered yet |
| The model has fewer than five active versions (default limit) | An error is shown. Deprecate an earlier version first |
| The new version has its own published service in the tiers of the institutions | Applications cannot switch to the new version |

## Process flow

![Release a new version. The Adopter Admin or Moderator registers it with the same name and publishes a service for it. The application is changed to the new Service ID. When all applications have switched, the Adopter Admin or Moderator unpublishes the old services and deprecates the old version.](../assets/flow-release-a-new-version.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. [Register](01-register-a-model.md) the new version with the same model name.
2. In **Catalog > Models**, click the new version, then click **Create Service**. The form opens with this version selected. [Create and publish the service](../03-service-management/01-create-a-service.md).
3. **Adopter Admin or Moderator:** In **Catalog > Services**, click **Columns** and select **Service ID**. Share the new Service ID with the Institution Admins. **Institution Admin:** Change the application to the new Service ID, test it and confirm the change to the Adopter Admin or Moderator.
4. When all applications have switched, [unpublish](../03-service-management/04-service-status.md) the services of the earlier version.
5. [Deprecate](04-model-status.md) the earlier version.

## Key points

- Registering a new version does not affect earlier versions. Each version has its own Model ID and services.
- By default, a model can have up to five active versions.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown for the version | The version is already registered, or the limit of active versions is reached. Enter a new version, or deprecate an earlier one |
| It is unclear whether the earlier version is in use | Review the requests for its services in the [Model tab](../09-usage-dashboard/03-model.md) of the Usage Dashboard |

## Outcome and related task

| | |
|---|---|
| **Outcome** | Applications use the new version, and the earlier version is **Deprecated**. |
| **Related task** | Continue to [Model status](04-model-status.md) for the conditions of deprecation. |

---

← [View models](02-view-models.md) &nbsp;|&nbsp; [Model status](04-model-status.md) →
