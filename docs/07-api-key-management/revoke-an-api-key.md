[Home](../../README.md) › [API Key Management](README.md) › Revoke an API key

# Revoke an API key

Revocation invalidates an API key immediately and permanently. Use it when access must be terminated without delay.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Manage > API Keys**, **Revoke key** icon |
| **Prerequisites** | The application no longer requires the key |
| **Outcome** | Requests that use the key are rejected, and its unused budget is returned to the application |

## Process flow

![Revoke an API key: click Revoke key, review its budget and confirm. The key is rejected immediately and the unused budget is returned to the application.](../assets/flow-revoke-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the **Revoke key** icon next to the key.
2. Review **Total Allocated**, **Already Consumed** and **Unused**.
3. Click **Revoke API Key**.

## Field reference

![The Revoke dialog shows the total allocated, already consumed and unused budget before you confirm.](../assets/screen-revoke-key.svg)

*Illustrative screen with sample data.*

## Key points

- Revocation is irreversible.
- If a grace period is in progress, both the old and the new key are revoked.
- Deactivating an institution automatically revokes all its keys.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The application still requires access | [Create a new key](create-an-api-key.md) and update the application |
| The key must be replaced without interruption | [Rotate the key](rotate-an-api-key.md) instead |

## Next step

[Create a new key](create-an-api-key.md), or return to [API Key Management](README.md).

---

← [Rotate an API key](rotate-an-api-key.md) &nbsp;|&nbsp; [RBAC](../08-rbac/README.md) →
