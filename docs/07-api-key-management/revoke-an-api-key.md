[Home](../../README.md) › [API Key Management](README.md) › Revoke an API key

# Revoke an API key

Revoking stops a key at once and for good. Use it when access must end now.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys**, then the **Revoke key** icon |
| **Before you start** | You are sure that the application no longer needs this key |
| **Result** | Requests with the key fail, and its unused budget returns to the application |

## Flow

![Revoke an API key: click Revoke key, review its budget and confirm. The key stops at once and the unused budget returns to the application.](../assets/flow-revoke-an-api-key.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the **Revoke key** icon next to the key.
2. Review **Total Allocated**, **Already Consumed** and **Unused**.
3. Click **Revoke API Key**.

## Fields

![The Revoke dialog shows the total allocated, already consumed and unused budget before you confirm.](../assets/screen-revoke-key.svg)

*Illustration with sample data.*

## Good to know

- A revoked key cannot be brought back.
- If the key is in a grace period, both the old and the new key stop.
- When an institution is deactivated, all its keys are revoked automatically.

## If something goes wrong

| What you see | What to do |
|---|---|
| The application still needs access | [Create a new key](create-an-api-key.md) and update the application |
| You only want to replace the key | [Rotate it](rotate-an-api-key.md) instead, so the application does not stop |

## Next

[Create a new key](create-an-api-key.md), or go back to [API Key Management](README.md).

---

← [Rotate an API key](rotate-an-api-key.md) &nbsp;|&nbsp; [RBAC](../08-rbac/README.md) →
