[Home](../../README.md) › Usage Dashboard

# Usage Dashboard

The Usage Dashboard reports usage, request performance, budgets and spend **across all institutions and their applications**. The Adopter Admin and Usage Viewer see every institution. An Institution Admin sees only the applications and API keys of their own institution. For these three roles, it is the first page after sign-in.

| | |
|---|---|
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage** |

## Screen reference

![Usage Dashboard for the Adopter Admin. Platform Overview cards, then the date range, the institution filter and the four tabs.](../assets/screen-usage-overview.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Platform Overview** | Platform-wide indicators. Shown to the Adopter Admin and Usage Viewer |
| 2 | Date range | Reporting period: Today, Yesterday, Last 7 Days, Last 30 Days or Custom Range |
| 3 | **Institution** | Select one institution, or **All Institutions** for the platform totals. Shown to the Adopter Admin and Usage Viewer |
| 4 | Tabs | Detailed reports by institution, model, budget and application |

## Set the reporting period

The dashboard opens on **Today**. **Last 7 Days** and **Last 30 Days** include today. Select a preset period, or click **Custom Range**, select a start and end date up to today, then click **Apply**. To return to **Today**, click **Clear custom range**. The dates are calendar days in India Standard Time (IST).

**Last refreshed** shows when the data was loaded. The Adopter Admin and Usage Viewer can click **Refresh** to load it again. An Institution Admin reloads the page.

Request and spending figures show the change from the previous period of the same length, for example **↑ 12.5%**. For **Last 7 Days**, this is the 7 days before.

## In this section

| Page | Purpose |
|---|---|
| [Key metrics](01-key-metrics.md) | Assess adoption and growth across all institutions and models |
| [Institutions](02-institutions.md) | Compare request volume and success rate across institutions, and review the quota usage of one institution |
| [Model](03-model.md) | Compare usage and success rate across models and their services |
| [Budget](04-budget.md) | Track budgets, spend and budget risk by institution, application and API key |
| [Applications](05-applications.md) | Review the activity and request health of applications across institutions |

## Drill-down paths

Each tab starts with a summary. From there, open more detail in two steps.

![How to open more detail in each tab. Institution: all institutions, then one institution. An Institution Admin also sees fallback requests and monthly quota usage. Model: models, the services of a model, and for LLM the input, cached input and output tokens. Budget: institutions, the applications of an institution, the API keys of an application. Applications: all applications, one application, its API keys.](../assets/drill-usage.svg)

| Tab | Start | Next level | Most detailed level |
|---|---|---|---|
| **[Institution](02-institutions.md)** | Request volume, success rate and **Request Volume & Health** of all institutions | Select an institution in the **Institution** filter to see its own requests, success rate and **Request Volume & Health** | Institution Admin only: how requests were served, and the quota used this month for each task type |
| **[Model](03-model.md)** | Request volume of each model | The table lists every service of a model, with its requests, success rate and units consumed | Click the arrow (›) of an LLM row to see its **input**, **cached input** and **output** tokens |
| **[Budget](04-budget.md)** | Allocated, spent and remaining budget of each institution | Click an institution to see the budgets of its applications | Click an application to see the budgets of its API keys |
| **[Applications](05-applications.md)** | Requests and request health of each application | Click an application to see its total, successful and fallback requests | The same page lists its API keys, with the requests and budget status of each |

An Institution Admin starts with their own institution. On the **Budget** tab, the first level is the list of applications.

The **Institution** filter applies to all four tabs. To return from an institution to the platform totals, select **All Institutions**. To return from an application, click **‹ Back**.

## Usage report by email

Every active Usage Viewer receives a report by email, with a PDF attached. It covers the last complete period (monthly by default): platform health, models used, active institutions and requests served. The implementation team sets how often it is sent.

## Key points

- Only requests authenticated with an API key are counted. Playground requests are excluded.
- Requests are not counted or listed if they are blocked because the API key is invalid, or because the rate limit, budget or quota is reached. Requests that fail a later check are counted as **failed**: an invalid request format (`400`), a service that is not mapped to the tier (`403`), or a service that does not exist or is not published (`404`).
- On a new platform, the dashboard shows no data until applications send requests.

---

← [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) &nbsp;|&nbsp; [Key metrics](01-key-metrics.md) →
