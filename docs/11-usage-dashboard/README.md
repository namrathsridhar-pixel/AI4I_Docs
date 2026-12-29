[Home](../../README.md) › Usage Dashboard

# Usage Dashboard

The Usage Dashboard reports usage, request performance, budgets and spend **across all institutions and their applications**. The Admin and Usage Viewer see every institution. An Institution Admin sees only the applications and API keys of their own institution. For these three roles, it is the first page after sign-in.

| | |
|---|---|
| **Role** | Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage** |

![Usage Dashboard for the Admin. Platform Overview cards, then the date range, the institution filter and the four tabs.](../assets/screen-usage-overview.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Platform Overview** | Platform-wide indicators. Shown to the Admin and Usage Viewer |
| 2 | Date range | Reporting period: Today, Yesterday, Last 7 Days, Last 30 Days or Custom Range |
| 3 | **Institution** | Select one institution, or **All Institutions** for the platform totals. Shown to the Admin and Usage Viewer |
| 4 | Tabs | Detailed reports by institution, model, budget and application |

## Set the reporting period

Select a preset period, or click **Custom Range**, select a start and end date up to today, then click **Apply**. To remove the range, click **Clear custom range**. The dates are calendar days in India Standard Time (IST).

**Last refreshed** shows when the data was loaded. Click **Refresh** to load it again.

## In this section

| Page | Purpose |
|---|---|
| [Key metrics](key-metrics.md) | Assess adoption and growth across all institutions and models |
| [Institutions](institutions.md) | Compare request volume and success rate across institutions, and review the quota usage of one institution |
| [Model](model.md) | Compare usage and success rate across models and their services |
| [Budget](budget.md) | Track budgets, spend and budget risk by institution, application and API key |
| [Applications](applications.md) | Review the activity and request health of applications across institutions |

## Drill-down paths

Each tab starts with a summary. From there, open more detail in two steps.

![How to open more detail in each tab. Institution: all institutions, one institution, its fallback requests and monthly quota usage. Model: models, the services of a model, and for LLM the input, cached input and output tokens. Budget: institutions, the applications of an institution, the API keys of an application. Applications: all applications, one application, its API keys.](../assets/drill-usage.svg)

| Tab | Start | Next level | Most detailed level |
|---|---|---|---|
| **[Institution](institutions.md)** | Request volume, success rate and **Request Volume & Health** of all institutions | Select an institution in the **Institution** filter to see its own requests | Its fallback requests, and the quota used this month for each task type |
| **[Model](model.md)** | Request volume of each model | The table lists every service of a model, with its requests, success rate and units consumed | Click the arrow (›) of an LLM row to see its **input**, **cached input** and **output** tokens |
| **[Budget](budget.md)** | Allocated, spent and remaining budget of each institution | Click an institution to see the budgets of its applications | Click an application to see the budgets of its API keys |
| **[Applications](applications.md)** | Requests and request health of each application | Click an application to see its total, successful and fallback requests | The same page lists its API keys, with the requests and budget status of each |

An Institution Admin starts with their own institution. On the **Budget** tab, the first level is the list of applications.

## Key points

- Only requests authenticated with an API key are counted. Playground requests are excluded.
- Requests blocked before they reach a service are excluded, for example when the API key is invalid or the budget is exhausted.
- On a new platform, the dashboard shows no data until applications send requests.

---

← [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) &nbsp;|&nbsp; [Key metrics](key-metrics.md) →
