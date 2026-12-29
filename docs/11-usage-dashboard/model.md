[Home](../../README.md) › [Usage Dashboard](README.md) › Model

# Model

The **Model** tab reports the usage and success rate of each model and service, across all institutions that use it. An Institution Admin sees only the usage of their own institution.

| | |
|---|---|
| **Objective** | Review model usage and request performance for the selected period. |
| **Role** | Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Model** tab |
| **Prerequisites** | Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Click the **Model** tab to see the **Overall Success Rate** and the **Most Used Model**.
2. In **Model Consumption**, review the models ranked by request volume to compare demand. Switch between **Top 5** and **Top 10** to change how many are shown.
3. Scroll down to **Model Consumption Drill Down** to see total requests and success rate for each model and service. Use the **Task Type** filter to narrow the results.
4. To see the token breakdown of an LLM row, click the arrow (›) at the start of the row to expand it.

> [!NOTE]
> One model can be available through several services, each with its own hosted endpoint. This view groups those services under the model they use.

## Screen reference

![The Model tab: overall success rate, most used model, models ranked by requests, and a table with each model, service, requests and success rate.](../assets/screen-usage-model.svg)

*Illustrative screen with sample data.*

| # | Element | Definition |
|---|---|---|
| 1 | Summary metrics | Overall success rate across all models, and the model with the highest request volume |
| 2 | **Model Consumption** | The 5 or 10 models with the highest request volume |
| 3 | **Model Consumption Drill Down** | Requests, success rate and units consumed for each model and service |

An Institution Admin also sees two totals. **Total Models** counts the registered model versions, including deprecated versions. **Active Models** counts the model versions with requests in the selected period.

## Key points

- Consumption is shown in the native unit of the task type, such as tokens or characters.
- Expand an LLM row to see its input and output tokens. Cached input tokens are shown if there are any.
- **Successful** and **Failed** show the percentage of requests with each result.
- Use the **Task Type** filter to limit the table to specific task types.

## Outcome and next step

| | |
|---|---|
| **Outcome** | Demand and performance can be compared across models and services. |
| **Next** | Continue to the [Budget](budget.md) report. |

---

← [Institutions](institutions.md) &nbsp;|&nbsp; [Budget](budget.md) →
