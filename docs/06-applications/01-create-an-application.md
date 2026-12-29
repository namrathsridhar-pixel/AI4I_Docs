[Home](../../README.md) › [Applications](README.md) › Create an application

# Create an application

Create an application under an institution so that it can receive API keys and a percentage of the institution's budget.

| | |
|---|---|
| **Objective** | Onboard an application under an institution and allocate a percentage of the institution's budget to it. |
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Applications** tab of the institution |
| **Prerequisites** | The institution has an assigned tier and budget. The name of the application is available. A description, domain and budget allocation percentage are optional. |

## Conditions

| Condition | If it is not met |
|---|---|
| The application name is unique within the institution | An error is shown. Enter another name |
| To allocate a budget: the institution has a budget | The percentage is saved without an amount, and API keys cannot be created. Leave the field blank, and [allocate the budget](02-edit-an-application.md) after the Adopter Admin assigns one |
| To allocate a budget: enough of the institution's budget is unallocated | An error is shown. Enter a lower percentage |
| To configure a service fallback: the tier includes at least two published services of the same model task type | A fallback is not possible. Click **Skip for now**. See [Service fallback](03-service-fallback.md#conditions) |

## Process flow

![Create an application: enter its name and an optional budget allocation, and create it. If the tier includes two published services of the same model task type, a service fallback can be configured. Otherwise, click Skip for now. A budget is required before an API key can be created.](../assets/flow-create-an-application.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. **Institution Admin:** In the left navigation, under **Manage**, click **Institution**. **Adopter Admin:** Click **Institutions** and open the institution. Click the **Applications** tab to see its applications and budget allocation, then click **Create Application**.
2. Enter the **Application name**. The name must be unique within the institution. Add a **Description**, **Domain** and **Budget allocation** if needed.
3. Click **Create Application**.
4. The portal asks whether to set up service fallbacks. This is possible only if the tier includes at least two published services of the same model task type. If it does, click **Configure fallbacks** to set up a [service fallback](03-service-fallback.md). Otherwise, click **Skip for now**. A fallback can be added later.

> [!NOTE]
> Budget allocation is optional and is a percentage of the institution's budget. If it is blank, no separate spending ceiling applies to the application, and the institution's budget still applies. The allocation can be set or changed later.

## Screen reference

![The Create Application panel with application name, description, domain and budget allocation.](../assets/screen-create-application.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Requirement |
|---|---|---|---|
| 1 | **Application name** | Yes | Up to 255 characters. Must be unique within the institution. Not case-sensitive |
| 2 | **Description** | No | Up to 500 characters |
| 3 | **Domain** | No | Used for search, for example citizen-services.gov.in |
| 4 | **Budget allocation** | No | Percentage of the institution's budget |

## Key points

- A budget allocation greater than 0% is required before an API key can be created for the application.
- The Adopter Admin creates the adopter's own applications under *default organisation*.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown for the application name | Another application in the institution uses this name. Enter a unique name |
| An error is shown for the budget allocation | The value exceeds the unallocated budget of the institution. Enter a lower percentage, or reduce the allocation of another application |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The application is onboarded under the institution, with a budget allocation if one was entered. |
| **Related task** | If a budget is allocated, continue to [Create an API key](../07-api-key-management/01-create-an-api-key.md). If not, [allocate a budget](02-edit-an-application.md) first. |

---

← [Applications](README.md) &nbsp;|&nbsp; [Edit an application](02-edit-an-application.md) →
