[Home](../../README.md) › [Orchestrate Portal](README.md) › Platform monitoring

# Platform monitoring

Check that the platform and its services are healthy. Two ready-made dashboards in Grafana show response times, errors and resource use.

| | |
|---|---|
| **Who** | Adopter Admin |
| **Where** | The Grafana link from your implementation team |
| **Before you start** | You have the link and your sign-in details |
| **Result** | You know whether services are fast, healthy and have enough capacity |

## Flow

![Check platform health: open the Grafana link and sign in, open Dashboards, choose a dashboard and set the time range.](../assets/flow-check-platform-health.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open the Grafana link, enter your sign-in details and click **Log in**.
2. Click **Dashboards**.
3. Open a dashboard, then set the time range and how often it refreshes.

## The dashboards

![Two monitoring dashboards. LLM Operations shows latency, payload size, error rate and errors by status code. Pod Resources shows CPU, memory and disk use by service.](../assets/pic-monitoring.svg)

| Dashboard | Look at it when |
|---|---|
| **AI4ICore LLM Operations Dashboard** | Responses are slow or requests are failing |
| **Pod Resources (Service-aware)** | You want to know if a service needs more CPU, memory or disk |

## Good to know

- Your implementation team sets up Grafana and these dashboards. More can be added in Grafana.
- Grafana shows the health of the platform. The [Usage Dashboard](../11-usage-dashboard/README.md) shows usage and spending.

## If something goes wrong

| What you see | What to do |
|---|---|
| You cannot sign in | Grafana has its own sign-in details. Ask your implementation team |
| A dashboard is empty | Choose a longer time range. If it stays empty, contact your implementation team |

## Next

Turn on [monitoring alerts](../12-alerts-and-notifications/configure-alerts.md) to be told about problems by email.

---

← [User guides](user-guides.md)
