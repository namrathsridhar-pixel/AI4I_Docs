[Home](../../README.md) › API Key Management

# API Key Management

An API key is a credential that an application uses to authenticate its requests to models. Each key belongs to one application and has its own permissions, budget allocation and expiry.

| | |
|---|---|
| **Role** | Institution Admin: own institution. Adopter Admin: view, rename, rotate and revoke the keys of all institutions, and create keys for the applications of the *default organisation* |
| **Navigation** | **Manage > API Keys** |

## API key lifecycle

![API key status: a new key is Active. It becomes Inactive when it expires, or while its institution is suspended. It returns to Active when the institution is activated. It becomes Revoked when it is revoked, or when its institution is deactivated, also from suspension.](../assets/state-api-key.svg)

| Status | Definition |
|---|---|
| **Active** | The key can authenticate requests |
| **Inactive** | The key has expired, or its institution is suspended |
| **Revoked** | The key is permanently stopped and cannot be reactivated |

## In this section

| Page | Purpose |
|---|---|
| [Create an API key](01-create-an-api-key.md) | Give an application access to models |
| [Send a test request](02-send-a-test-request.md) | Confirm that the key works, with sample requests and responses |
| [Edit an API key](03-edit-an-api-key.md) | Update the name, permissions or budget |
| [Rotate an API key](04-rotate-an-api-key.md) | Replace a key without downtime |
| [Revoke an API key](05-revoke-an-api-key.md) | Stop a key permanently |

## Screen reference

![API Key Management shows how many keys there are, how much budget they hold, a search box, filters, and a list of keys with status, expiry and actions.](../assets/screen-api-keys.svg)

*Illustrative screen with sample data.*

Search by key name, or filter by application, permission or status. Key values are masked.

| Element | Description |
|---|---|
| **API keys** | Number of keys |
| **Allocated** and **Available** | Part of the application budgets that is allocated to active keys, and the part that is not |
| **Permissions** | Number of task types that the key can use |
| **Allocation** | Budget of the key, as a percentage of the application's budget and as an amount |
| **Actions** | **Update key**, **Edit Budget**, **Rotate key** and **Revoke key** icons |

Select a key to view its details: application, permissions, budget, status, **Created At** and **Expires At**. During a rotation, the details also show the masked old key and the date until which it works.

The Adopter Admin sees the keys of all institutions. The totals and the **Application** filter cover only the applications of the *default organisation*. A key of a suspended institution can still be shown to the Adopter Admin as Active, but its requests are blocked.

## Key points

Use a separate key for each part of an application, such as Web App and Mobile App. Usage, budget and access can then be managed separately for each one. Additional keys do not increase the rate limit, which covers all keys of the institution.

---

← [Service fallback](../06-applications/03-service-fallback.md) &nbsp;|&nbsp; [Create an API key](01-create-an-api-key.md) →
