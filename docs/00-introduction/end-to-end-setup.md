[Home](../../README.md) › [Introduction](README.md) › End-to-end setup

# End-to-end setup

This is the full path from a new platform to the first request from an application. Follow the steps in order, because each one needs the step before it.

| | |
|---|---|
| **Who** | Adopter Admin and Institution Admin |
| **Where** | The AI4I Orchestrate portal |
| **Before you start** | Complete the [checklist](before-you-begin.md) |
| **Result** | An application can call an AI model with its own API key |

## Flow

![End-to-end setup. The Adopter Admin registers a model, creates a tier, creates and publishes a service and onboards the institution. The Institution Admin activates the account. The Adopter Admin assigns a tier and budget. The Institution Admin creates an application and an API key, and the application sends its first request.](../assets/flow-end-to-end-setup.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. **Adopter Admin:** [register a model](../02-model-management/register-a-model.md).
2. **Adopter Admin:** [create a tier](../03-tier-management/create-a-tier.md) and activate it.
3. **Adopter Admin:** [create a service](../04-service-management/create-a-service.md) for the model and publish it.
4. **Adopter Admin:** [create the institution](../05-multi-tenancy/onboard-an-institution.md).
5. **Institution Admin:** set a password from the activation email.
6. **Adopter Admin:** [assign a tier and budget](../05-multi-tenancy/assign-tier-and-budget.md) to the institution.
7. **Institution Admin:** [create an application](../06-applications/create-an-application.md) and give it a share of the budget.
8. **Institution Admin:** [create an API key](../07-api-key-management/create-an-api-key.md) and give it to the application.

## Good to know

- Repeat steps 1 and 3 for each model you offer. You need a new tier only when you want different limits.
- Repeat steps 4 to 8 for each institution.
- An institution's tier must include at least one published service. Otherwise there is nothing for its applications to call.

## If something goes wrong

| What you see | What to do |
|---|---|
| **Create Service** is not shown | Activate at least one tier (step 2) |
| The institution stays Pending Activation | Its contact has not set a password yet. Send the email again (step 5). If email is not set up, see [Onboard an institution](../05-multi-tenancy/onboard-an-institution.md#steps) |
| An API key cannot be created | Check that the institution has a tier and a current budget, and that the application has a budget share (steps 6 and 7) |

## Next

After setup, follow the platform in the [Usage Dashboard](../11-usage-dashboard/README.md) and turn on [alerts](../12-alerts-and-notifications/README.md).

---

← [Before you begin](before-you-begin.md) &nbsp;|&nbsp; [Key terms](key-terms.md) →
