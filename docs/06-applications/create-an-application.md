[Home](../../README.md) › [Applications](README.md) › Create an application

# Create an application

Register an application so that it can receive API keys and a budget allocation.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Applications** tab of the institution |
| **Prerequisites** | The institution has a tier and a budget |
| **Outcome** | The application is registered and ready for its first API key |

## Process flow

![Create an application: enter its name and an optional budget allocation. AI4I Orchestrate checks both and creates it.](../assets/flow-create-an-application.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Applications** tab and click **Create Application**.
2. Enter the application name. The description, domain and budget allocation are optional.
3. Click **Create Application**.
4. Configure [service fallbacks](service-fallback.md), or skip this step.

## Field reference

![The Create Application panel with application name, description, domain and budget allocation.](../assets/screen-create-application.svg)

*Illustrative screen with sample data.*

| # | Field | Required | Validation rule |
|---|---|---|---|
| 1 | **Application name** | Yes | Up to 255 characters. Must be unique within the institution. Not case-sensitive |
| 2 | **Description** | No | Up to 500 characters |
| 3 | **Domain** | No | Used for search, for example citizen-services.gov.in |
| 4 | **Budget allocation** | No | Percentage of the institution's budget |

## Key points

- If no budget is allocated, the portal displays **No ceiling** and the institution's budget applies.
- A budget allocation is required before an API key can be created for the application. It can be added later.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The application name is rejected | Another application in the institution uses this name. Enter a unique name |
| The budget allocation is rejected | The value exceeds the unallocated budget of the institution. Enter a lower percentage, or reduce the allocation of another application |

## Next step

[Create an API key](../07-api-key-management/create-an-api-key.md) for the application.

---

← [Applications](README.md) &nbsp;|&nbsp; [Edit an application](edit-an-application.md) →
