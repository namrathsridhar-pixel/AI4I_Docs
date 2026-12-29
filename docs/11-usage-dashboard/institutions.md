[Home](../../README.md) › [Usage Dashboard](README.md) › Institutions

# Institutions

This tab shows how many requests were made and how many succeeded.

| | |
|---|---|
| **Who** | Adopter Admin and Usage Viewer for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Usage > Institution** tab |

## What the adopter sees

![The Institution tab in the Adopter view: total, successful and failed requests, average requests per second, and Usage Concentration ranking institutions by requests.](../assets/screen-usage-institution.svg)

*Illustration with sample data.*

| # | On screen | What it means |
|---|---|---|
| 1 | Request cards | Total, successful and failed requests, and the average per second |
| 2 | **Usage Concentration** | The 10 or 25 institutions with the most requests |

**Request Volume & Health** below shows successful and failed requests over time. Select one institution in the filter to see only its use.

## What an institution sees

![The Usage Dashboard for an Institution Admin: total, successful, failed and fallback requests, average requests per second, and monthly quota use for each task type.](../assets/screen-usage-my-institution.svg)

*Illustration with sample data.*

| # | On screen | What it means |
|---|---|---|
| 1 | Fallback cards | Requests sent to a [fallback service](../06-applications/service-fallback.md), and whether they succeeded |
| 2 | **Monthly Quota Utilisation** | How much of each quota is used this month |

**Quota status**

| Status | Quota used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% |

## Good to know

- For an institution, this tab can also be named **Overview**.
- Fallback requests are part of the total. They are not added to it.
- The quota follows the calendar month. The date range does not change it.

## Next

Open the [Model](model.md) tab to see which models are used.

---

← [Key metrics](key-metrics.md) &nbsp;|&nbsp; [Model](model.md) →
