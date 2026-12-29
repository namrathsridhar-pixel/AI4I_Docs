[Home](../../README.md) › [Introduction](README.md) › End-to-end setup

![Implementation path, step 2 of 6: Plan and prepare.](../assets/strip-2.svg)

# End-to-end setup

This procedure covers the complete sequence from a new platform to the first request from an application. Complete the steps in order. Each step depends on the previous one.

| | |
|---|---|
| **Objective** | Complete the full setup, from the registration of a model to the first request from an application. |
| **Role** | Adopter Admin and Institution Admin |
| **Navigation** | AI4I Orchestrate portal |
| **Prerequisites** | AI4I Orchestrate is deployed, and the implementation team has shared the Adopter Admin credentials. The [Readiness checklist](before-you-begin.md) is complete. |

## Process flow

![End-to-end setup. The Adopter Admin registers a model, creates a tier, creates and publishes a service and onboards the institution. The Institution Admin activates the account. The Adopter Admin assigns a tier and budget. The Institution Admin creates an application and an API key, and the application sends its first request.](../assets/flow-end-to-end-setup.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. **Adopter Admin:** [Register a model](../02-model-management/register-a-model.md).
2. **Adopter Admin:** [Create a tier](../03-tier-management/create-a-tier.md) and activate it.
3. **Adopter Admin:** [Create a service](../04-service-management/create-a-service.md) for the model and publish it.
4. **Adopter Admin:** [Create the institution](../05-multi-tenancy/onboard-an-institution.md).
5. **Institution Admin:** Set a password using the activation email.
6. **Adopter Admin:** [Assign a tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) to the institution.
7. **Institution Admin:** [Create an application](../06-applications/create-an-application.md) and allocate a budget to it.
8. **Institution Admin:** [Create an API key](../07-api-key-management/create-an-api-key.md) for the application.

## Key points

- Repeat steps 1 and 3 for each model. A new tier is required only when different usage limits apply.
- Repeat steps 4 to 8 for each institution.
- The assigned tier must include at least one published service. See [Dependencies](dependencies.md) for the requirements of each step.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Create Service** is not shown | Activate at least one tier (step 2) |
| The institution remains in Pending Activation | The contact has not set a password. Resend the activation email (step 5). If email is not configured, see [Onboard an institution](../05-multi-tenancy/onboard-an-institution.md#procedure) |
| An API key cannot be created | Confirm that the institution has a tier and a current budget, and that the application has a budget allocation (steps 6 and 7) |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The application can access AI models within the quota of its tier and its allocated budget. |
| **Next** | Continue to [Register a model](../02-model-management/register-a-model.md) for the first step. After setup, review platform activity in the [Usage Dashboard](../11-usage-dashboard/README.md) and configure [Alerts & Notifications](../12-alerts-and-notifications/README.md). |

---

← [Readiness checklist](before-you-begin.md) &nbsp;|&nbsp; [Dependencies](dependencies.md) →
