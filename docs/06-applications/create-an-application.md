[Home](../../README.md) › [Applications](README.md) › Create an application

# Create an application

Add an application so that it can have its own API keys and its own share of the budget.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | The institution's **Applications** tab |
| **Before you start** | The institution has a tier and a budget |
| **Result** | The application is ready for its first API key |

## Flow

![Create an application: enter its name and, if needed, a share of the budget. AI4I Orchestrate checks both and creates it.](../assets/flow-create-an-application.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open the **Applications** tab and click **Create Application**.
2. Enter the name. Add a description, a domain and a budget share if you want.
3. Click **Create Application**.
4. Set up [service fallbacks](service-fallback.md), or skip this for now.

## Fields

![The Create Application panel with application name, description, domain and budget allocation.](../assets/screen-create-application.svg)

*Illustration with sample data.*

| # | Field | Required | Rule |
|---|---|---|---|
| 1 | **Application name** | Yes | Up to 255 characters. Must be unique in the institution |
| 2 | **Description** | No | Up to 500 characters |
| 3 | **Domain** | No | For example, citizen-services.gov.in. Helps you search later |
| 4 | **Budget allocation** | No | A percentage of the institution's budget |

## Good to know

- If you leave the budget empty, the portal shows **No ceiling**. The institution's budget still applies.
- An application needs a budget share before you can create an API key for it. You can add the share later.

## If something goes wrong

| What you see | What to do |
|---|---|
| The name is refused | Another application in the institution already has it. Capital letters make no difference |
| The budget is refused | It is more than what the institution has left. Enter a smaller percentage, or reduce another application first |

## Next

[Create an API key](../07-api-key-management/create-an-api-key.md) for the application.

---

← [Applications](README.md) &nbsp;|&nbsp; [Edit an application](edit-an-application.md) →
