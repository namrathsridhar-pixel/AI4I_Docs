[Home](../../README.md) › [Orchestrate Portal](README.md) › Platform monitoring

# Platform monitoring

Two preconfigured Grafana dashboards report the health of AI4I Orchestrate across all institutions: the response time, error rate and size of **LLM requests**, and the CPU, memory and disk usage of each service. They are available to the Adopter Admin only.

| | |
|---|---|
| **Objective** | Check platform health and performance using the Grafana dashboards provided with the deployment. |
| **Role** | Adopter Admin |
| **Navigation** | Grafana URL provided by the implementation team |
| **Prerequisites** | The Grafana link and sign-in credentials are available. |

## Process flow

![Check platform health: open the Grafana link and sign in, open Dashboards, choose a dashboard and set the time range.](../assets/flow-check-platform-health.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the Grafana link shared by the implementation team. Enter the credentials, then click **Log in**.
2. Click **Dashboards** to see the available dashboards.
3. Click **AI4ICore LLM Operations Dashboard** to view latency, errors and payload size for LLM requests across AI4I Orchestrate. Choose the time range and refresh interval. To view CPU, memory and disk usage by service, click **Dashboards** in the breadcrumb or the left menu, then click **Pod Resources — Service-aware**.

> [!NOTE]
> The implementation team sets up Grafana and the default dashboards, then shares the access link and sign-in credentials with the Adopter Admin. Additional metrics and dashboards can be configured directly in Grafana.

## Dashboards

![Two monitoring dashboards. LLM Operations shows latency, payload size, error rate and errors by status code. Pod Resources shows CPU, memory and disk use by service.](../assets/pic-monitoring.svg)

| Dashboard | Purpose |
|---|---|
| **AI4ICore LLM Operations Dashboard** | Analyse response times and failed LLM requests |
| **Pod Resources — Service-aware** | Assess CPU, memory and disk utilisation for each service |

## Key points

- Monitoring is part of the responsibilities of the Adopter Admin. It covers response time, error rates, request and response sizes, and CPU, memory and disk usage.
- Grafana reports platform health. The [Usage Dashboard](../11-usage-dashboard/README.md) reports usage and spending.

## Troubleshooting

| Issue | Resolution |
|---|---|
| An error is shown at sign-in | Grafana uses separate credentials. Contact the implementation team |
| A dashboard shows no data | Select a longer time range. If no data is shown, contact the implementation team |

## Outcome and related task

| | |
|---|---|
| **Outcome** | Request performance can be reviewed in the LLM Operations Dashboard, and resource usage in the Pod Resources dashboard. |
| **Related task** | Continue to the [Usage Dashboard](../11-usage-dashboard/README.md). |

---

← [User guides](06-user-guides.md)
