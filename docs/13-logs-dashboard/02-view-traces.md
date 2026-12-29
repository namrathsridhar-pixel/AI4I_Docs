[Home](../../README.md) › [Logs Dashboard](README.md) › View traces

# View traces

A trace records the complete processing of one request: which institution sent it, which model and service processed it, and how long each stage took. Each processing stage is a **span**.

| | |
|---|---|
| **Objective** | Review the trace of a request to see its details, timing and result. |
| **Role** | Adopter Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs**, select a request |
| **Prerequisites** | At least one request is listed in the Logs Dashboard. |

## Procedure

1. In the Logs Dashboard, click a request to open its trace details.
2. Review the **Trace ID**, service, institution and environment. The environment is the deployment that processed the request.
3. Review each span: its timestamp, duration, status and attributes.
4. Under **Span attributes**, the *request* section describes the API call: its status code, method, URL, total time, service, task type, tier ID and status. The *model* section describes what handled the request: the model and service used, and `is_fallback`, which shows whether a fallback service served the request.

## Screen reference

![Trace details: the trace ID, institution, each span with its timestamp, duration and status, and the span attributes.](../assets/screen-trace.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Trace ID** | Unique identifier of the request. Include it in support requests |
| 2 | Spans | Timestamp, duration and status of each processing stage. The timestamp is the time at which the log was recorded, so compare the stages by **Duration** |
| 3 | **Span attributes** | Details of the request, and of the model and service that processed it |

## Trace analysis

| Objective | Reference |
|---|---|
| Identify the stage that failed | **Status** of each span |
| Identify the cause of a delay | **Duration** of each span |
| Identify the model and service | Model section of **Span attributes** |
| Confirm the use of a fallback | The **Fallback** badge next to the span, or `is_fallback: true` in the model section |

## Key points

- In the example above, the request was completed in 247 ms, of which the model accounted for 192 ms. The spans overlap, so their durations are not added together. The request was processed by a fallback service.
- A dash (—) under **Status** indicates that the span does not report a status.
- The example shows a selection of the attributes. A trace contains more, such as the method and URL.

## Outcome and related task

| | |
|---|---|
| **Outcome** | The request can be traced, and its timing reviewed, when an application issue is investigated. |
| **Related task** | If a service fails repeatedly, the Adopter Admin or a Moderator reviews it in the [Service registry](../04-service-management/02-service-registry.md). The Adopter Admin or Institution Admin can configure a [Service fallback](../06-applications/03-service-fallback.md). |

---

← [View and filter logs](01-view-and-filter-logs.md) &nbsp;|&nbsp; [Orchestrate Portal](../14-orchestrate-portal/README.md) →
