[Home](../../README.md) › [Logs Dashboard](README.md) › View traces

# View traces

A trace records the complete processing of a request. Each processing stage is a **span**.

| | |
|---|---|
| **Role** | Adopter Admin and Moderator: all institutions. Institution Admin: own institution |
| **Navigation** | **Monitor > Logs**, select a request |

## Screen reference

![Trace details: the trace ID, institution, each span with its start time, duration and status, and the span attributes.](../assets/screen-trace.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **Trace ID** | Unique identifier of the request. Include it in support requests |
| 2 | Spans | Start time, duration and status of each processing stage |
| 3 | **Span attributes** | Details of the request, and of the model and service that processed it |

## Trace analysis

| Objective | Reference |
|---|---|
| Identify the stage that failed | **Status** of each span |
| Identify the cause of a delay | **Duration** of each span |
| Identify the model and service | Model section of **Span attributes** |
| Confirm the use of a fallback | `is_fallback` in the model section |

## Key points

In the example above, the request was completed in 247 ms, of which the model accounted for 192 ms. The request was processed by a fallback service.

## Next step

If a service fails repeatedly, review its availability in the [Service registry](../04-service-management/service-registry.md) and configure a [Service fallback](../06-applications/service-fallback.md).

---

← [View and filter logs](view-and-filter-logs.md) &nbsp;|&nbsp; [Orchestrate Portal](../14-orchestrate-portal/README.md) →
