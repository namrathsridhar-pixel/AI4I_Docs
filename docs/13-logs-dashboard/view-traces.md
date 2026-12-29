[Home](../../README.md) › [Logs Dashboard](README.md) › View traces

# View traces

A trace is the step-by-step record of one request. Each step is called a **span**.

| | |
|---|---|
| **Who** | Adopter Admin and Moderator for all institutions. Institution Admin for their own |
| **Where** | **Monitor > Logs**, then click a request |

## On screen

![Trace details: the trace ID, institution, each span with its start time, duration and status, and the span attributes.](../assets/screen-trace.svg)

*Illustration with sample data.*

| # | On screen | What it tells you |
|---|---|---|
| 1 | **Trace ID** | The unique number of this request. Share it when you ask for support |
| 2 | Spans | When each step started, how long it took and whether it worked |
| 3 | **Span attributes** | Details of the request, and the model and service that handled it |

## How to read it

| You want to know | Look at |
|---|---|
| Where the request failed | The **Status** of each span |
| What made it slow | The **Duration** of each span |
| Which model and service handled it | The model section of **Span attributes** |
| Whether a fallback was used | `is_fallback` in the model section |

## Good to know

In the sample above, the request took 247 ms in total. The model took 192 ms of that, and a fallback service handled it.

## Next

If one service fails often, check it in the [service registry](../04-service-management/service-registry.md) or set a [service fallback](../06-applications/service-fallback.md).

---

← [View and filter logs](view-and-filter-logs.md) &nbsp;|&nbsp; [Orchestrate Portal](../14-orchestrate-portal/README.md) →
