[Home](../../README.md) › [API Key Management](README.md) › Rotate an API key

# Rotate an API key

Rotating replaces a key with a new one. The old key keeps working for a **grace period**, so the application can switch without stopping. Rotate keys on a regular schedule, or when you think one has been exposed.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys**, then the **Rotate key** icon |
| **Before you start** | The key is Active, and the application team is ready to switch |
| **Result** | The application uses a new key, and the old one stops |

## How it works

![Key rotation timeline. Before rotation only the old key works. During the grace period both keys work. After it ends only the new key works.](../assets/pic-key-rotation.svg)

The new key keeps the same application, budget, permissions and expiry date.

## Flow

![Rotate an API key. The Adopter Admin or Institution Admin chooses a grace period and gets a new key. The application team updates the application while both keys work. If more time is needed, the grace period is extended. When it ends, the old key stops.](../assets/flow-rotate-an-api-key.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Click the **Rotate key** icon next to the key.
2. Select a grace period and click **Rotate API Key**.
3. Click **Copy**, store the new key safely, then click **I've saved the new key**.
4. Update the application to use the new key before the grace period ends.

## Fields

![Two dialogs. Rotate: choose a grace period of 1, 3, 7 or 14 days. API Key Rotated: copy the new key, which is shown once.](../assets/screen-rotate-key.svg)

*Illustration with sample data.*

During the grace period, open the key's row in the list to see the new and the old key. These actions are then available:

| Action | What it does |
|---|---|
| **Extend grace period** | Gives you 24 hours, 48 hours, 7 days or a time you choose |
| **Revoke old key** | Stops only the old key, if you finish early |
| **Revoke API key** | Stops **both** keys at once |

## Good to know

- The grace period cannot run past the key's own expiry date.
- Institution Admins get a reminder by email 10, 5 and 1 days before the old key stops.

## If something goes wrong

| What you see | What to do |
|---|---|
| The key cannot be rotated | It is already in a grace period. Wait until it ends, or revoke the old key |
| The application fails after the grace period | It still uses the old key. Update it to use the new one |

## Next

Check that the application works with the new key in the [Logs Dashboard](../13-logs-dashboard/README.md).

---

← [Edit an API key](edit-an-api-key.md) &nbsp;|&nbsp; [Revoke an API key](revoke-an-api-key.md) →
