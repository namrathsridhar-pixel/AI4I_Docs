[Home](../../README.md) › Usage Dashboard

![Implementation path, step 6 of 6: Monitor and track.](../assets/strip-6.svg)

# Usage Dashboard

The Usage Dashboard reports platform usage, request performance and budget consumption. It is the landing page for the Admin, Institution Admins and Usage Viewers.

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
| [Key metrics](key-metrics.md) | Assess platform adoption and growth |
| [Institutions](institutions.md) | Review request volume and success rate by institution |
| [Model](model.md) | Compare usage and performance across models and services |
| [Budget](budget.md) | Track allocation, spending and budget risk |
| [Applications](applications.md) | Review the activity and request health of applications |

## Drill-down paths

On the **Budget** and **Applications** tabs, select a name in a table to open the next level of detail. On the **Model** tab, click the arrow (›) of an LLM row to see its tokens.

![How to drill down. Budget: institutions, one institution, one application, its API keys. Model: models, one model, its services and tokens. Applications: applications, one application, its API keys.](../assets/drill-usage.svg)

## Key points

- Only requests authenticated with an API key are counted. Playground requests are excluded.
- Requests blocked before they reach a service are excluded, for example when the API key is invalid or the budget is exhausted.
- On a new platform, the dashboard shows no data until applications send requests.

---

← [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) &nbsp;|&nbsp; [Key metrics](key-metrics.md) →
