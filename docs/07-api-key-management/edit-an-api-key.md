[Home](../../README.md) › [API Key Management](README.md) › Edit an API key

# Edit an API key

Update the name, permissions or budget of an API key. The key value does not change, and no update is required in the application.

| | |
|---|---|
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Manage > API Keys**, **Actions** column |
| **Prerequisites** | The key is Active |
| **Outcome** | The updated settings are in effect |

## Process flow

![Edit an API key: locate the key, select the required action, update the values and save. The key value does not change.](../assets/flow-edit-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Locate the key in **Manage > API Keys**.
2. Select the action: **Update key** for the name or permissions, **Edit budget** for its budget, or **Bulk Update Budgets** for several keys.
3. Update the values and save.

## Field reference

| Setting | Action | Validation rule |
|---|---|---|
| Name or permissions | **Update key** | At least one permission is required |
| Budget of one key | **Edit budget** | Cannot be lower than the amount already spent |
| Budgets of several keys | **Bulk Update Budgets** | Active keys of one application |
| Application or expiry | Not editable | Create a new key |

**Bulk Update Budgets**

![The Bulk Update Budgets dialog lists the keys of one application with their allocated, consumed and remaining budget, and a field for each new percentage.](../assets/screen-bulk-budgets.svg)

*Illustrative screen with sample data.*

Select the application and enter the new percentage under **Allocation** for each key. The amount is calculated automatically. Click **Save All Changes** to apply the update.

## Key points

- Only the keys that are changed are saved.
- The total allocation can be lower than 100%.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The actions are disabled | The key is expired or revoked. Create a new key |
| The budget is rejected | The value is outside the **Allowed range** displayed in the dialog |

## Next step

[Rotate the key](rotate-an-api-key.md) on a regular schedule.

---

← [Create an API key](create-an-api-key.md) &nbsp;|&nbsp; [Rotate an API key](rotate-an-api-key.md) →
