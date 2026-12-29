[Home](../../README.md) › [Introduction](README.md) › Key terms

# Key terms

The following terms are used throughout this documentation.

## Organisations and roles

| Term | Definition |
|---|---|
| **Adopter** | The organisation that deploys and governs an AI4I Orchestrate instance. It hosts models and onboards institutions that use them |
| **Institution** | An organisation onboarded by the adopter to use its hosted models. It receives a tier and budget, and creates applications that operate within those limits. Also referred to as a tenant |
| **Default organisation** | The adopter's own organisation in AI4I Orchestrate. It contains the adopter's users and applications |
| **Adopter Admin** | The administrator of the adopter organisation, who governs AI4I Orchestrate for all institutions |
| **Institution Admin** | The administrator of one institution, who manages its users, applications and API keys |
| **Implementation team** | The team that deploys AI4I Orchestrate for the adopter organisation. It shares the Adopter Admin credentials |

## Applications and access

| Term | Definition |
|---|---|
| **Application** | A solution built by an institution to use models through an API key. An institution can create one or more applications |
| **API key** | A credential an institution creates for an application to authenticate its requests to models. Each key belongs to one application and receives an allocation from that application's budget |
| **Key rotation** | Replacing an API key with a new one while keeping its application, budget, permissions and expiry. The old key keeps working for a selected grace period, so applications can switch over without downtime |
| **Service fallback** | A backup service set for an application. If the primary service is unavailable, requests from every API key of that application are sent to the fallback service |

## Models and services

| Term | Definition |
|---|---|
| **Model** | An AI model hosted by the adopter and registered in AI4I Orchestrate |
| **LLM** | Large language model. Generates text, such as answers, summaries and translations. Measured in tokens |
| **NLP model** | A model for one language, speech or image task, such as translation, speech recognition, text to speech or text extraction (OCR) |
| **Model task type** | The type of task a model performs, such as translation or speech recognition |
| **Service** | A model hosted on a specific machine and made available through the endpoint of that machine, with its own pricing and the tiers allowed to use it. A model can have more than one service |
| **Endpoint** | The address where a model is hosted on a specific machine |

## Limits and pricing

| Term | Definition |
|---|---|
| **Tier** | A named set of usage limits assigned to an institution, with quotas for the model task types it covers and a configurable request rate limit. Tiers allow the adopter to share its model capacity fairly, giving each institution capacity matched to its use case, criticality and scale |
| **Quota** | The maximum usage allowed each month for a model task type, set on the tier and measured in the unit of that task type, for example tokens for LLM, characters for translation and audio minutes for speech recognition. Quotas reset automatically at the start of each month. When the quota of one task type is used, that task type is blocked for the rest of the month while other task types keep working |
| **Rate limit** | The maximum number of requests allowed per minute (RPM), set on the tier and applied to each institution. Requests from all API keys of the institution are counted together. The count resets every minute. The rate limit protects AI4I Orchestrate from request bursts |
| **Budget** | A monetary spending limit assigned to an institution along with its tier. The *Effective From* and *Effective To* dates define when it applies. The budget is shared between the applications of the institution and their API keys, and is checked for each key. It limits spend independently of the remaining quota |
| **Pricing** | The price of a service per unit size, set when the service is created. LLM services are priced in tokens, with three prices (input, cached input and output). Other task types are priced in their own unit, for example characters for translation. A price change applies from the moment it is saved |
| **Metering** | The recording of model usage across institutions, including the combined usage of each institution's applications. Usage is tracked against the assigned budget |

## Observability

| Term | Definition |
|---|---|
| **Trace** | The complete record of the processing of one request |
| **Span** | One processing stage within a trace |
| **Monitoring** | The ongoing tracking of platform and application performance, including response time, error rates, request and response sizes, and CPU, memory and disk usage |

## Key points

- Quota protects the capacity of AI4I Orchestrate. It ensures that no single institution exhausts platform capacity.
- Quota limits total monthly usage. The rate limit controls how quickly requests are sent.
- AI4I Orchestrate calculates spend only. Invoicing and payment collection happen outside AI4I Orchestrate.

## Related task

See [How access works](01-how-access-works.md) for the relationship between these terms.

---

← [Dependencies](05-dependencies.md) &nbsp;|&nbsp; [Troubleshooting](07-troubleshooting.md) →
