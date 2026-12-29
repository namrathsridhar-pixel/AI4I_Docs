[Home](../../README.md) › [Introduction](README.md) › Key terms

# Key terms

Short definitions of the words used across this documentation.

## People and organisations

| Term | Meaning |
|---|---|
| **Adopter** | The organisation that runs AI4I Orchestrate. It hosts models and onboards institutions |
| **Institution** | An organisation onboarded by the adopter to use its models. Also called a tenant |
| **Default institution** | The adopter's own space on the platform. The portal shows it as *default organisation* |
| **Application** | A solution built by an institution that uses models through an API key |

## Models and services

| Term | Meaning |
|---|---|
| **Model** | An AI model registered on the platform |
| **Model task type** | The kind of work a model does, such as translation or speech to text |
| **Service** | A registered model on a specific machine, available through its endpoint, with its own price and tiers |
| **Endpoint** | The address where a model is hosted |
| **Service fallback** | A backup service, used when an application's main service is unavailable |

## Limits and money

| Term | Meaning |
|---|---|
| **Tier** | A named set of usage limits assigned to an institution |
| **Quota** | The most an institution can use of one task type in a month. Set on the tier. Starts again on the 1st |
| **Rate limit** | The most requests allowed per minute (RPM). Set on the tier. Each API key has its own count |
| **Budget** | The most an institution, application or API key can spend |
| **Price** | What a service charges for each unit size, for example for 1,000,000 tokens |
| **Metering** | Recording how much is used and what it costs |

## Access

| Term | Meaning |
|---|---|
| **API key** | The credential an application sends with each request |
| **Key rotation** | Replacing an API key with a new one without stopping the application |
| **Grace period** | How long the old key keeps working after a rotation |

## Monitoring

| Term | Meaning |
|---|---|
| **Trace** | The step-by-step record of one request |
| **Monitoring** | Following the platform's health: response time, errors, CPU, memory and disk use |

## Good to know

AI4I Orchestrate calculates charges. Invoices and payments are handled outside the platform.

## Next

See how these fit together in [How access works](how-access-works.md).

---

← [End-to-end setup](end-to-end-setup.md) &nbsp;|&nbsp; [Model Hosting](../01-model-hosting/README.md) →
