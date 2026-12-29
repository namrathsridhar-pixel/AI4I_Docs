[Home](../../README.md) › Logs Dashboard

# Logs Dashboard

The Logs Dashboard lists individual requests and shows what happened to each one. Use it to investigate a failed or slow request.

| | |
|---|---|
| **Who** | Adopter Admin and Moderator: all institutions. Institution Admin: their own |
| **Where** | **Monitor > Logs** |

![Layout of the Logs Dashboard](../assets/logs-dashboard.svg)

*Sample layout. Your portal shows live requests.*

## Investigate a request

```mermaid
flowchart TB
  S([Start]) --> A[Set the time range]
  A --> B[Search or filter]
  B --> C[Open the request]
  C --> D[Review its trace]
  D --> E{Found the cause?}
  E -->|No| B
  E -->|Yes| F([Act on it]):::ok
  class S start
  class A,B,C,D step
  class E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## View logs

At the top, you see **Total Requests**, **Success** and **Failures** for the selected time.

| Shown by default | Turn on under **Columns** |
|---|---|
| Status, Timestamp, Task Type, URL, Institution | Status Code, Error, Model, Latency, Application, End User, Metadata, Method |

## Filter logs

| Filter | Options |
|---|---|
| **Time range** | Last 1 hour, Last 24 hours, Last 7 days, Last 30 days, or your own start and end. Opens on the last 30 minutes |
| **Search** | Any word in the request's details |
| **Institution** | Adopter Admin and Moderator only |
| **Task Type** | For example, LLM or ASR |
| **Status** | Success or Failure |

Turn on **Auto-refresh** to keep loading new requests while you watch.

> [!TIP]
> For chat requests, applications can send their own **end user** and **metadata** values. Both can be searched here, which makes it easy to find one user's requests.

## View traces

Open a request to see its trace: each step, when it started, how long it took and whether it worked.

![A sample trace shown as a timeline](../assets/sample-trace.svg)

*Sample trace, for illustration.*

| Look at | To find out |
|---|---|
| **Status** of each step | Where the request failed |
| **Duration** of each step | What made it slow |
| **Model and service** | What handled the request |
| **Fallback** mark | Whether a backup service was used |

---

← [How emails are sent](../12-alerts-and-notifications/delivery.md) &nbsp;|&nbsp; [Orchestrate Portal](../14-orchestrate-portal/README.md) →
