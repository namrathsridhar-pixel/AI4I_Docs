[Home](../../README.md) › Usage Dashboard

# Usage Dashboard

The Usage Dashboard shows how much the platform is used, how well requests succeed and how budgets are spent. It is the first page that opens for the Adopter Admin, Institution Admins and Usage Viewers.

| | |
|---|---|
| **Who** | Adopter Admin and Usage Viewer for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Usage** |

![Usage Dashboard for the Adopter Admin. Platform Overview cards, then the date range, the institution filter and the four tabs.](../assets/screen-usage-overview.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | **Platform Overview** | Shows the platform at a glance. For the Adopter Admin and Usage Viewer |
| 2 | Date range | Sets the period: Today, Yesterday, Last 7 Days, Last 30 Days or Custom Range |
| 3 | **Institution** | Shows one institution, or all. For the Adopter Admin and Usage Viewer |
| 4 | Tabs | Open the detailed views |

## In this section

| Page | The question it answers |
|---|---|
| [Key metrics](key-metrics.md) | How is the platform growing? |
| [Institutions](institutions.md) | Who is using it, and are requests succeeding? |
| [Model](model.md) | Which models are used most, and how well do they work? |
| [Budget](budget.md) | Who is spending, and who is close to the limit? |
| [Applications](applications.md) | Which applications are active and healthy? |

## Drill down

Click a name in a table to go one level deeper.

![How to drill down. Budget: institutions, one institution, one application, its API keys. Model: models, one model, its services and tokens. Applications: applications, one application, its API keys.](../assets/drill-usage.svg)

## Good to know

- Requests made with an API key are counted. Trying a service in the Playground is free and is not counted.
- Requests refused before they reach a service are not counted, for example when a key is invalid or a budget is used up.
- On a new platform, the dashboard stays empty until applications start sending requests.

---

← [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) &nbsp;|&nbsp; [Key metrics](key-metrics.md) →
