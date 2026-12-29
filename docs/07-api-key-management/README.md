[Home](../../README.md) › API Key Management

# API Key Management

An API key lets one application call services. It identifies the application, decides what it can call and limits what it can spend.

| | |
|---|---|
| **Who** | Institution Admin for their own institution. Adopter Admin for all |
| **Where** | **Manage > API Keys** |

![API key status: a new key is Active. It becomes Inactive when it expires, or while its institution is suspended. It becomes Revoked when it is revoked or its institution is deactivated.](../assets/state-api-key.svg)

## In this section

| Page | What it helps you do |
|---|---|
| [Create an API key](create-an-api-key.md) | Give an application access |
| [Edit an API key](edit-an-api-key.md) | Change its name, permissions or budget |
| [Rotate an API key](rotate-an-api-key.md) | Replace a key without stopping the application |
| [Revoke an API key](revoke-an-api-key.md) | Stop a key for good |

## Status meaning

| Status | Meaning |
|---|---|
| **Active** | The key can send requests |
| **Inactive** | The key has expired, or its institution is suspended |
| **Revoked** | The key has been stopped for good |

## The key list

![API Key Management shows how many keys there are, how much budget they hold, and a list of keys with status, expiry and actions.](../assets/screen-api-keys.svg)

*Illustration with sample data.*

Search by key name, or filter by application, permission or status. Only a few characters of each key are shown.

## Good to know

Create a separate key for each place that calls the services, for example one for the website and one for the mobile app. You can then follow, limit or stop each one on its own.

---

← [Service fallback](../06-applications/service-fallback.md) &nbsp;|&nbsp; [Create an API key](create-an-api-key.md) →
