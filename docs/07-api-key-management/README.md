[Home](../../README.md) › API Key Management

![Implementation path, step 5 of 6: Enable applications.](../assets/strip-5.svg)

# API Key Management

An API key authenticates an application and authorises its access to AI services. Each key defines the permitted task types, the budget and the expiry.

| | |
|---|---|
| **Role** | Institution Admin: own institution. Adopter Admin: all institutions |
| **Navigation** | **Manage > API Keys** |

## API key lifecycle

![API key status: a new key is Active. It becomes Inactive when it expires, or while its institution is suspended. It becomes Revoked when it is revoked or its institution is deactivated.](../assets/state-api-key.svg)

| Status | Definition |
|---|---|
| **Active** | The key can authenticate requests |
| **Inactive** | The key has expired, or its institution is suspended |
| **Revoked** | The key is permanently invalid |

## In this section

| Page | Purpose |
|---|---|
| [Create an API key](create-an-api-key.md) | Authorise an application to access AI services |
| [Edit an API key](edit-an-api-key.md) | Update the name, permissions or budget |
| [Rotate an API key](rotate-an-api-key.md) | Replace a key without interrupting the application |
| [Revoke an API key](revoke-an-api-key.md) | Permanently invalidate a key |

## API key list

![API Key Management shows how many keys there are, how much budget they hold, and a list of keys with status, expiry and actions.](../assets/screen-api-keys.svg)

*Illustrative screen with sample data.*

Search by key name, or filter by application, permission or status. Key values are masked.

## Key points

Create a separate key for each client of an application, for example the website and the mobile application. Usage, budget and access can then be controlled separately for each client.

---

← [Service fallback](../06-applications/service-fallback.md) &nbsp;|&nbsp; [Create an API key](create-an-api-key.md) →
