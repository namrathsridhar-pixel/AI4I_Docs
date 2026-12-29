[Home](../../README.md) › [API Key Management](README.md) › Rotate an API key

# Rotate an API key

Key rotation replaces an API key with a new one, for example on a regular security schedule, or if the key was lost or may have been exposed. The old key keeps working for a selected **grace period**, so applications can switch over without downtime.

| | |
|---|---|
| **Objective** | Replace an API key with a new one while its application, budget, permissions and expiry are kept. |
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Manage > API Keys**, **Rotate key** icon |
| **Prerequisites** | The key is Active, and the application can be updated with the new key during the grace period. |

## Conditions

| Condition | If it is not met |
|---|---|
| The key is **Active** | The **Rotate key** icon is disabled |
| No other rotation of the key is in its grace period | The key cannot be rotated. Wait until the grace period ends, or revoke the old key |
| The grace period ends before the expiry date of the key | The grace period cannot be selected. Choose a shorter one |

## Rotate or revoke

| Situation | Action |
|---|---|
| The key is lost, or was not copied | Rotate the key. The applications that use the old key keep working during the grace period |
| The key was exposed | Rotate the key, then click **Revoke old key**. The old key stops immediately, and the applications work again when they use the new key |
| The key is replaced on a regular schedule | Rotate the key |
| The application no longer needs access | [Revoke the key](05-revoke-an-api-key.md) |

Rotation keeps the name, permissions, budget and expiry of the key. After a revocation, a new key must be created and configured.

## How it works

![Key rotation timeline. Before rotation, only the old key works. During the grace period, both keys work. After the grace period, only the new key works.](../assets/pic-key-rotation.svg)

The new key keeps the application, budget, permissions and expiry date of the previous key.

## Process flow

![Rotate an API key. The Adopter Admin or Institution Admin selects a grace period and receives a new key. The application is updated while both keys work. If required, the grace period is extended. When it ends, the old key stops.](../assets/flow-rotate-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In API Key Management, find the key and click the **Rotate key** icon in its **Actions** column.
2. In the **Rotate** dialog, select a **Grace period**: 1 day, 3 days, 7 days (default) or 14 days. The old key keeps working for this period, then it stops. Click **Rotate API Key**.
3. Copy the new key and store it securely. It is shown only once. The dialog also shows the date and time until which the old key keeps working. Click **I've saved the new key** to close the dialog.
4. Update the application to use the new key before the grace period ends.

> [!IMPORTANT]
> Update your applications to use the new key before the grace period ends. **Revoke API Key** stops both the old and the new key immediately. To stop only the old key, use **Revoke old key**.

## Screen reference

![Two dialogs. Rotate: choose a grace period of 1, 3, 7 or 14 days. API Key Rotated: copy the new key, which is shown once.](../assets/screen-rotate-key.svg)

*Illustrative screen with sample data.*

During the grace period, the list shows two rows below the key: **New Key** and **Old Key**. The following actions are available:

| Action | Row | Result |
|---|---|---|
| **Extend grace period** | **Old Key** | Adds time to the current end of the grace period. Select 24 hours, 48 hours (default), 7 days or a custom end time, then click **Extend grace period** to confirm |
| **Revoke old key** | **Old Key** | Stops only the old key. Click **Revoke Old Key** to confirm. The new key keeps working |
| **Revoke API key** | **New Key** | Stops **both** the old and the new key immediately. Click **Revoke API Key** to confirm |

## Key points

- The grace period cannot extend beyond the expiry date of the key. If more time is required, create a new key before that date.
- Institution Admins receive an email when a key is rotated, and reminders before the old key stops: 10, 5 and 1 days before with a grace period of 14 days, 5 and 1 days before with 7 days, and 1 day before with 3 days. With a grace period of 1 day, no reminder is sent.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The key cannot be rotated | A grace period is already in progress. Wait until it ends, or revoke the old key |
| Requests are blocked after the grace period | The application still uses the old key. Update it with the new key |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The new key replaces the old key after the grace period. |
| **Related task** | Continue to [Logs Dashboard](../13-logs-dashboard/README.md) to verify the application's requests with the new key. |

---

← [Edit an API key](03-edit-an-api-key.md) &nbsp;|&nbsp; [Revoke an API key](05-revoke-an-api-key.md) →
