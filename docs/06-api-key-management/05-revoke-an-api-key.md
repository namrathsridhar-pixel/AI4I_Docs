[Home](../../README.md) › [API Key Management](README.md) › Revoke an API key

# Revoke an API key

Revoking a key stops it immediately and permanently. The unused budget of the key returns to the application.

| | |
|---|---|
| **Objective** | Stop an API key from authenticating requests, immediately and permanently. |
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Manage > API Keys**, **Revoke key** icon |
| **Prerequisites** | The application no longer needs the key. |

## Process flow

![Revoke an API key: click Revoke key, review its budget and confirm. The key immediately stops authenticating requests, and the unused budget returns to the application.](../assets/flow-revoke-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In API Key Management, click the **Revoke key** icon in the **Actions** column of the key. During a rotation, the icon is on the **New Key** row.
2. In the confirmation dialog, review the **Total Allocated**, **Already Consumed** and **Unused** amounts. The unused amount returns to the application.
3. Click **Revoke API Key** to confirm.

> [!IMPORTANT]
> Revoking a key is permanent. A revoked key cannot be reactivated. If the application still needs access, create a new key and update the application to use it.

## Screen reference

![The Revoke dialog shows the total allocated, already consumed and unused budget before you confirm.](../assets/screen-revoke-key.svg)

*Illustrative screen with sample data.*

## Key points

- For a rotated key, revoking stops both the current and previous keys.
- An expired key keeps its budget allocation until it is revoked.
- Deactivating an institution automatically revokes all its keys.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The application still requires access | [Create a new key](01-create-an-api-key.md) and update the application |
| The key was lost or exposed, or must be replaced | [Rotate the key](04-rotate-an-api-key.md#rotate-or-revoke) instead |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The key immediately stops authenticating requests, and its unused budget returns to the application. |
| **Related task** | Continue to [Create an API key](01-create-an-api-key.md) if the application still needs access. |

---

← [Rotate an API key](04-rotate-an-api-key.md) &nbsp;|&nbsp; [RBAC](../07-rbac/README.md) →
