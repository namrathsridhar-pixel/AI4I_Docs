[Home](../../README.md) › [Introduction](README.md) › End-to-end setup

# End-to-end setup

This procedure covers the complete sequence from a new deployment to the first request from an application. Complete the steps in order. Each step depends on the previous one.

| | |
|---|---|
| **Objective** | Complete the full setup, from the registration of a model to the first request from an application. |
| **Role** | Adopter Admin and Institution Admin |
| **Navigation** | AI4I Orchestrate portal |
| **Prerequisites** | AI4I Orchestrate is deployed, and the implementation team has shared the Adopter Admin credentials. The Adopter Admin part of the [Readiness checklist](03-before-you-begin.md) is complete. The Institution Admin completes the other part during steps 5 to 7. |

## Process flow

![End-to-end setup. The Adopter Admin registers a model, creates a tier, publishes a service and creates the institution. The Institution Admin sets a password from the activation email. The Adopter Admin assigns a tier and budget. The Institution Admin creates an application and an API key and adds the key to the application, which sends a test request.](../assets/flow-end-to-end-setup.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. **Adopter Admin:** [Register a model](../01-model-management/01-register-a-model.md).
2. **Adopter Admin:** [Create a tier](../02-tier-management/01-create-a-tier.md) and activate it.
3. **Adopter Admin:** [Create a service](../03-service-management/01-create-a-service.md) for the model and publish it.
4. **Adopter Admin:** [Create the institution](../04-multi-tenancy/01-onboard-an-institution.md).
5. **Institution Admin:** Set a password using the activation email. Continue when the institution is **Active**.
6. **Adopter Admin:** [Assign a tier and budget](../04-multi-tenancy/02-assign-tier-and-budget.md) to the institution.
7. **Institution Admin:** [Create an application](../05-applications/01-create-an-application.md) and allocate a budget to it.
8. **Institution Admin:** [Create an API key](../06-api-key-management/01-create-an-api-key.md) for the application.
9. **Institution Admin:** Add the API key to the application, with the [other information that the application needs](../06-api-key-management/01-create-an-api-key.md#information-for-the-application). Share the key only through a secure channel.
10. **Institution Admin:** [Send a test request](../06-api-key-management/02-send-a-test-request.md) with the API key. When the response is received, confirm that the request is listed in the [Logs Dashboard](../11-logs-dashboard/README.md).

> [!NOTE]
> If email is not configured for the deployment, the Adopter Admin activates the institution in step 5 and shares the sign-in credentials with the Institution Admin directly.

## Key points

- Repeat steps 1 and 3 for each model. Use an existing tier only if it has a quota for the task type of the model. Task types cannot be added to a tier after it is created, so a new task type requires a new tier (step 2).
- Repeat steps 4 to 10 for each institution.
- The assigned tier must include at least one published service. See [Dependencies](05-dependencies.md) for the requirements of each step.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Create Service** is not shown | Activate at least one tier (step 2) |
| The institution remains in Pending Activation | The contact has not set a password. Resend the activation email (step 5). If email is not configured, see [Onboard an institution](../04-multi-tenancy/01-onboard-an-institution.md#procedure) |
| An API key cannot be created | Confirm that the institution has a tier and a current budget, and that the application has a budget allocation (steps 6 and 7) |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The application can access AI models within the quota of its tier and its allocated budget. |
| **Related task** | Continue to [Register a model](../01-model-management/01-register-a-model.md) for the first step. After setup, review platform activity in the [Usage Dashboard](../09-usage-dashboard/README.md) and configure [Alerts & Notifications](../10-alerts-and-notifications/README.md). |

---

← [Readiness checklist](03-before-you-begin.md) &nbsp;|&nbsp; [Dependencies](05-dependencies.md) →
