[Home](../../README.md) › [Usage Dashboard](README.md) › Model

# Model

The **Model** tab reports the usage and success rate of each model and service, across all institutions that use it. An Institution Admin sees only the usage of their own institution.

| | |
|---|---|
| **Objective** | Review model usage and request performance for the selected period. |
| **Role** | Adopter Admin and Usage Viewer: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Usage > Model** tab |
| **Prerequisites** | Adopter Admin and Usage Viewer: at least one institution with an assigned tier and budget is using a published service. Institution Admin: the institution has at least one application in use. |

## Procedure

1. Click the **Model** tab to see the **Overall Success Rate** and the **Most Used Model**.
2. In **Model Consumption**, review the models ranked by request volume to compare demand. Switch between **Top 5** and **Top 10** to change how many are shown.
3. Scroll down to **Model Consumption Drill Down** to see total requests and success rate for each model and service. Use the **Task Type** filter to narrow the results. It applies to both **Model Consumption** and this table, and several task types can be selected.
4. To see the input, cached input and output tokens of an LLM row, click the arrow (›) at the start of the row to expand it.

> [!NOTE]
> One model can be available through several services, each with its own hosted endpoint. This view groups those services under the model they use.

## Screen reference

![The Model tab: overall success rate, most used model, models ranked by requests, and a table with each model, service, requests and success rate. The first LLM row is expanded and shows input, cached input and output tokens.](../assets/screen-usage-model.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | Summary metrics | Overall success rate across all models, and the model with the highest request volume |
| 2 | **Model Consumption** | The 5 or 10 models with the highest request volume |
| 3 | **Model Consumption Drill Down** | Requests, success rate and units consumed for each model and service |
| 4 | Token breakdown | Input, cached input and output tokens of an LLM row. Click the arrow (›) to show it |

An Institution Admin also sees two totals. **Total Models** counts all model versions, including deprecated versions. **Active Models** counts the model versions with requests in the selected period.

## Token breakdown

The total of an LLM service is the sum of three types of tokens. Each token is counted in one type only. Each type has its [own price](../04-service-management/01-create-a-service.md#screen-reference).

| Token type | Definition | Example |
|---|---|---|
| **Input tokens** | Tokens in the text that the application sends to the model, without the cached tokens | 27.8M (67.5%) |
| **Cached input tokens** | Tokens in the text sent that the model already processed in an earlier request and uses again. Shown only if there are any | 5.2M (12.6%) |
| **Output tokens** | Tokens in the text that the model generates | 8.2M (19.9%) |

The total, 41.2M in this example, is shown in the LLM row itself. It counts against the monthly LLM quota.

## Key points

- **Total Native Units** shows a number without a unit. The unit depends on the task type, for example tokens for LLM and characters for NMT.
- **Successful** and **Failed** show the percentage of requests with each result.
- **Overall Success Rate** and **Most Used Model** always cover all task types.

## Outcome and related task

| | |
|---|---|
| **Outcome** | Demand and performance can be compared across models and services. |
| **Related task** | Continue to the [Budget](04-budget.md) report. |

---

← [Institutions](02-institutions.md) &nbsp;|&nbsp; [Budget](04-budget.md) →
