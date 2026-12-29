[Home](../../README.md) › [Orchestrate Portal](README.md) › Platform monitoring

# Platform monitoring

Two preconfigured Grafana dashboards report the health of the platform and its services: response time, error rate and resource utilisation.

| | |
|---|---|
| **Role** | Adopter Admin |
| **Navigation** | Grafana URL provided by the implementation team |
| **Prerequisites** | The Grafana URL and credentials are available |
| **Outcome** | The performance and capacity of each service are verified |

## Process flow

![Check platform health: open the Grafana link and sign in, open Dashboards, choose a dashboard and set the time range.](../assets/flow-check-platform-health.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the Grafana URL, enter the credentials and click **Log in**.
2. Click **Dashboards**.
3. Open a dashboard and set the time range and refresh interval.

## Dashboards

![Two monitoring dashboards. LLM Operations shows latency, payload size, error rate and errors by status code. Pod Resources shows CPU, memory and disk use by service.](../assets/pic-monitoring.svg)

| Dashboard | Purpose |
|---|---|
| **AI4ICore LLM Operations Dashboard** | Analyse response times and failed requests |
| **Pod Resources (Service-aware)** | Assess CPU, memory and disk utilisation for each service |

## Key points

- The implementation team configures Grafana and these dashboards. Additional dashboards can be configured in Grafana.
- Grafana reports platform health. The [Usage Dashboard](../11-usage-dashboard/README.md) reports usage and spending.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Sign-in is rejected | Grafana uses separate credentials. Contact the implementation team |
| A dashboard displays no data | Select a longer time range. If no data is displayed, contact the implementation team |

## Next step

Configure [monitoring alerts](../12-alerts-and-notifications/configure-alerts.md#monitoring-alerts) to receive performance notifications by email.

---

← [User guides](user-guides.md)
