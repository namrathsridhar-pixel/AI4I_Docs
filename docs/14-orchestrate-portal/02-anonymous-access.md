[Home](../../README.md) › [Orchestrate Portal](README.md) › Anonymous access

# Anonymous access

The portal can be explored without a personal account. An anonymous user or a guest opens the [Playground](05-playground.md) and tests published models and services, with a limited number of requests per hour.

| | |
|---|---|
| **Role** | Anonymous user, Guest |
| **Navigation** | Anonymous user: portal home page<br/>Guest: sign-in page, **Sign in as Guest** |

## Access types

| | Anonymous user | Guest |
|---|---|---|
| **Definition** | Uses the portal without signing in | Uses the shared guest account, if enabled for the deployment |
| **Purpose** | Explore a model in the Playground | Explore models and services of several task types in the Playground |
| **Available services** | One published service, already selected (LLM by default) | All published services of the task types enabled for guests: LLM, ASR, TTS and NMT by default |
| **Other task types** | Shown with **Sign in required** | Not shown |
| **Limit** | **5 requests per hour** | **10 requests per hour for each service** |
| **Limit applies to** | LLM and NLP services, with the same value | LLM and NLP services, with the same value |
| **Message in the portal** | “You're using LLM without an account” | “Guest Usage Limit” |

## Explore a service

| Access | Steps |
|---|---|
| **Anonymous user** | On the portal home page, click **Try it now** on **Large Language Model (LLM)**. Enter the text and click **Translate** |
| **Guest** | On the sign-in page, click **Sign in as Guest**. Select a task type, then a service, and run it |

## Key points

- The available services and the limits are default values, and can differ for each deployment.
- When the limit is reached, **Rate Limit Reached** is shown to an anonymous user and the inputs are disabled. Wait up to one hour, continue as Guest, or sign in.
- The guest account is shared. Its profile and password cannot be changed.
- Anonymous users and guests cannot create applications or API keys. For access to every published service, [sign up](01-authentication.md#sign-up) for a personal account.

## Related task

See the available functions in the [Playground](05-playground.md).

---

← [Authentication](01-authentication.md) &nbsp;|&nbsp; [Password management](03-password-management.md) →
