[Home](../../README.md) › [API Key Management](README.md) › Edit an API key

# Edit an API key

Update the name, permissions or budget of an API key. The key value does not change, and no update is required in the application.

| | |
|---|---|
| **Objective** | Rename an API key, change its permissions or adjust its budget. |
| **Role** | Institution Admin, Adopter Admin |
| **Navigation** | **Manage > API Keys**, **Actions** column |
| **Prerequisites** | At least one Active API key exists. |

## Process flow

![Edit an API key: locate the key, select the required action, update the values and save. The key value does not change.](../assets/flow-edit-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Manage**, click **API Keys**. Use the search box and the application, permission and status filters to find the key.
2. Click the action you need. **Update key** changes the **Key Name** or **Permissions**. **Edit budget** changes the budget of one key. **Bulk Update Budgets** changes the budgets of several keys of one application.
3. Update the values and save. For a budget, review the **Allocated**, **Consumed** and **Remaining** amounts and enter the new percentage within the **Allowed Range**.

> [!NOTE]
> The application and expiry of a key cannot be changed. Create a new key instead.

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

- In **Bulk Update Budgets**, only the edited keys are updated when you save. Other keys keep their current budgets.
- A part of the application's budget can remain unallocated. The total does not have to reach 100%.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The actions are disabled | The key is expired or revoked. Create a new key |
| The budget is rejected | The value is outside the **Allowed range** displayed in the dialog |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The budget, name or permissions of the selected key are updated. The key value does not change. |
| **Next** | Continue to [Rotate an API key](rotate-an-api-key.md). |

---

← [Create an API key](create-an-api-key.md) &nbsp;|&nbsp; [Rotate an API key](rotate-an-api-key.md) →
