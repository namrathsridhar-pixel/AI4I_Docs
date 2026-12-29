[Home](../../README.md) › [API Key Management](README.md) › Edit an API key

# Edit an API key

Update the name, permissions or budget of an API key. The key value does not change, and no update is required in the application.

| | |
|---|---|
| **Objective** | Rename an API key, change its permissions or adjust its budget. |
| **Role** | Institution Admin: keys of own institution. Adopter Admin: name and permissions of any key, and budgets of keys of the *default organisation* |
| **Navigation** | **Manage > API Keys**, **Actions** column |
| **Prerequisites** | At least one Active API key exists. |

## Conditions

| Condition | If it is not met |
|---|---|
| The key is **Active** | The **Update key**, **Edit Budget** and **Rotate key** icons are disabled. An expired or revoked key cannot be edited |
| At least one permission stays selected | The changes cannot be saved |
| The new budget is within the **Allowed Range** | An error is shown, and the budget is not changed |

## Process flow

![Edit an API key: find the key, open it with the Update key icon, the Edit Budget icon or Bulk Update Budgets, make the change and click Save Changes or Save All Changes. The key value does not change.](../assets/flow-edit-an-api-key.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, under **Manage**, click **API Keys**. Use the search box and the application, permission and status filters to find the key.
2. To rename the key or change its permissions, click the **Update key** icon in its **Actions** column. To change its budget, click the **Edit Budget** icon next to it. To change the budgets of several keys of one application, click **Bulk Update Budgets** at the top of the page.
3. Make the change and save it:
   - **Name or permissions:** update the **Key Name** or **Permissions**, then click **Save Changes**.
   - **Budget of one key:** review the **Allocated**, **Consumed** and **Remaining** amounts. Enter the new allocation as a percentage of the application's budget, within the **Allowed Range**, then click **Save Changes**.
   - **Budgets of several keys:** select the **Application**. For each key to update, enter the new percentage in **Allocation**, then click **Save All Changes**.

> [!NOTE]
> The application and expiry of a key cannot be changed. Create a new key instead.

## Screen reference

| To change | Open with | Save with | Requirement |
|---|---|---|---|
| Name or permissions | **Update key** icon | **Save Changes** | At least one permission is required |
| Budget of one key | **Edit Budget** icon | **Save Changes** | Cannot be lower than the amount already spent |
| Budgets of several keys | **Bulk Update Budgets** button | **Save All Changes** | Active keys of one application |
| Application or expiry | Cannot be changed | - | Create a new key |

**Bulk Update Budgets**

![The Bulk Update Budgets dialog lists the keys of one application with their allocated, consumed and remaining budget, and a field for each new percentage.](../assets/screen-bulk-budgets.svg)

*Illustrative screen with sample data.*

In **Edit Budget**, **Remaining** is the budget of the application that is not allocated to any key. In **Bulk Update Budgets**, **Remaining** is the unused part of the allocation of each key. The **Allowed Range** starts at the amount that the key has already spent.

**Allocated** keeps showing the current allocation of the key until you save, and **Budget (INR)** updates automatically as you change the percentage in **Allocation**.

## Key points

- In **Bulk Update Budgets**, only the edited keys are updated when you save. Other keys keep their current budgets.
- A part of the application's budget can remain unallocated. The total does not have to reach 100%.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The icons are disabled | The key is not Active. If its institution is suspended, the key returns to Active when the Adopter Admin reactivates the institution. If the key is expired, revoke it to return its unused budget, then create a new key. If it is revoked, create a new key |
| An error is shown for the budget | The value is outside the **Allowed Range** shown in the dialog |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The budget, name or permissions of the selected key are updated. The key value does not change. |
| **Related task** | Continue to [Rotate an API key](04-rotate-an-api-key.md). |

---

← [Send a test request](02-send-a-test-request.md) &nbsp;|&nbsp; [Rotate an API key](04-rotate-an-api-key.md) →
