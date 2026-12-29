[Home](../../README.md) › [API Key Management](README.md) › Rotate an API key

# Rotate an API key

Rotation replaces an API key with a new key without interrupting the application. The previous key remains valid for a defined **grace period**. Rotate keys on a regular schedule, and whenever a key may have been exposed.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Manage > API Keys**, **Rotate key** icon |
| **Prerequisites** | The key is Active, and the application team is informed |
| **Outcome** | The application uses the new key, and the previous key has expired |

## How it works

![Key rotation timeline. Before rotation, only the old key is valid. During the grace period, both keys are valid. After the grace period, only the new key is valid.](../assets/pic-key-rotation.svg)

The new key retains the application, budget, permissions and expiry date of the previous key.

## Process flow

![Rotate an API key. The Adopter Admin or Institution Admin selects a grace period and receives a new key. The application team updates the application while both keys are valid. If required, the grace period is extended. When it ends, the old key expires.](../assets/flow-rotate-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Click the **Rotate key** icon next to the key.
2. Select a grace period and click **Rotate API Key**.
3. Click **Copy**, store the new key securely, then click **I've saved the new key**.
4. Update the application to use the new key before the grace period ends.

## Field reference

![Two dialogs. Rotate: choose a grace period of 1, 3, 7 or 14 days. API Key Rotated: copy the new key, which is shown once.](../assets/screen-rotate-key.svg)

*Illustrative screen with sample data.*

During the grace period, expand the key in the list to display the new and the old key. The following actions are available:

| Action | Result |
|---|---|
| **Extend grace period** | Extends the validity of the old key by 24 hours, 48 hours, 7 days or a custom duration |
| **Revoke old key** | Invalidates the old key only |
| **Revoke API key** | Invalidates **both** keys immediately |

## Key points

- The grace period cannot extend beyond the expiry date of the key.
- Institution Admins receive an email reminder 10, 5 and 1 days before the old key expires.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The key cannot be rotated | A grace period is already in progress. Wait until it ends, or revoke the old key |
| Requests are rejected after the grace period | The application still uses the old key. Update it with the new key |

## Next step

Verify the application's requests in the [Logs Dashboard](../13-logs-dashboard/README.md).

---

← [Edit an API key](edit-an-api-key.md) &nbsp;|&nbsp; [Revoke an API key](revoke-an-api-key.md) →
