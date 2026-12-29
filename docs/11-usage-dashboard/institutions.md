[Home](../../README.md) › [Usage Dashboard](README.md) › Institutions

# Institutions

The **Institution** tab reports request volume, success rate and quota usage.

| | |
|---|---|
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Institution** tab |

## Adopter view

![The Institution tab in the Adopter view: total, successful and failed requests, average requests per second, and Usage Concentration ranking institutions by requests.](../assets/screen-usage-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Request metrics | Total, successful and failed requests, and average requests per second |
| 2 | **Usage Concentration** | The 10 or 25 institutions with the highest request volume |

**Request Volume & Health** displays successful and failed requests over the selected period. To review one institution, select it in the **Institution** filter.

## Institution view

![The Usage Dashboard for an Institution Admin: total, successful, failed and fallback requests, average requests per second, and monthly quota use for each task type.](../assets/screen-usage-my-institution.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Fallback metrics | Requests routed to a [fallback service](../06-applications/service-fallback.md), and their result |
| 2 | **Monthly Quota Utilisation** | Quota used in the current month for each task type |

**Quota status**

| Status | Quota used |
|---|---|
| **Within Limit** | Below 80% |
| **Nearing Exhaustion** | 80% to below 100% |
| **Exhausted** | 100% |

## Key points

- In the institution view, this tab can be labelled **Overview**.
- Fallback requests are included in the total number of requests.
- Quota utilisation always refers to the current calendar month. The selected date range does not affect it.

## Next step

Review usage by model in the [Model](model.md) report.

---

← [Key metrics](key-metrics.md) &nbsp;|&nbsp; [Model](model.md) →
