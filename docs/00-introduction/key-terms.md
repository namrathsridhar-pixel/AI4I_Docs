[Home](../../README.md) › [Introduction](README.md) › Key terms

# Key terms

| Term | Meaning |
|---|---|
| **Adopter** | The organisation that deploys and governs Orchestrate. It hosts models and onboards institutions |
| **Institution** | An organisation that uses the adopter's models. Also called a tenant |
| **Application** | A solution built by an institution that calls models |
| **API key** | The credential an application uses to authenticate its requests |
| **Model** | An AI model registered on the platform |
| **Model task type** | The kind of work a model does, such as translation or speech to text |
| **Service** | A registered model made available through one endpoint, with its own price and tiers. One model can have several services |
| **Tier** | A named set of usage limits assigned to institutions |
| **Quota** | The most an institution can use of one task type in a month. Resets on the 1st |
| **Rate limit** | The most requests allowed per minute (RPM). Set on the tier |
| **Budget** | The most an institution, application or API key can spend |
| **Budget period** | The start and end dates between which an institution's budget can be used |
| **Service fallback** | A backup service used when an application's main service is unavailable |
| **Key rotation** | Replacing an API key with a new one while the old one keeps working for a short time |
| **Grace period** | How long the old key keeps working after a rotation |
| **Metering** | Recording how much each institution uses and what it costs |
| **Trace** | The step-by-step record of one request |
| **Playground** | The portal area for trying services. Called Explore for users without an admin role |

Orchestrate calculates charges. Invoicing and payment collection happen outside the platform.

---

← [Roles and menu](roles-and-menu.md) &nbsp;|&nbsp; [Model Hosting](../01-model-hosting/README.md) →
