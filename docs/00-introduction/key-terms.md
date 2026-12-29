[Home](../../README.md) › [Introduction](README.md) › Key terms

# Key terms

Definitions of the terms used throughout this documentation.

## Organisations

| Term | Definition |
|---|---|
| **Adopter** | The organisation that deploys and governs an AI4I Orchestrate instance. It hosts models and onboards institutions |
| **Institution** | An organisation onboarded by the adopter to use its hosted models. Also referred to as a tenant |
| **Default organisation** | The adopter's own organisation on the platform. It contains the adopter's users |
| **Application** | A solution built by an institution that uses models through an API key |

## Models and services

| Term | Definition |
|---|---|
| **Model** | An AI model registered on the platform |
| **Model task type** | The category of task a model performs, such as translation or speech recognition |
| **Service** | A registered model hosted on a specific machine and available through its endpoint, with its own price and permitted tiers |
| **Endpoint** | The network address at which a model is hosted |
| **Service fallback** | A secondary service that receives an application's requests when the primary service is unavailable |

## Limits and pricing

| Term | Definition |
|---|---|
| **Tier** | A named set of usage limits assigned to an institution |
| **Quota** | The maximum monthly usage for a task type. Defined on the tier. Resets on the first day of each month |
| **Rate limit** | The maximum number of requests per minute (RPM). Defined on the tier and counted separately for each API key |
| **Budget** | The maximum amount that an institution, application or API key can spend |
| **Price** | The charge for each unit size of a service, for example for 1M tokens |
| **Metering** | The recording of usage and charges for each institution |

## Access

| Term | Definition |
|---|---|
| **API key** | The credential that authenticates an application's requests |
| **Key rotation** | The replacement of an API key with a new key, without interruption to the application |
| **Grace period** | The period after a rotation during which both the old and the new key are valid |

## Observability

| Term | Definition |
|---|---|
| **Trace** | The complete record of the processing stages of a request |
| **Span** | One processing stage within a trace |
| **Monitoring** | The measurement of platform health: response time, error rate, CPU, memory and disk utilisation |

## Key points

AI4I Orchestrate calculates charges. Invoicing and payment collection take place outside the platform.

## Next step

See [How access works](how-access-works.md) for the relationship between these terms.

---

← [End-to-end setup](end-to-end-setup.md) &nbsp;|&nbsp; [Documentation conventions](documentation-conventions.md) →
