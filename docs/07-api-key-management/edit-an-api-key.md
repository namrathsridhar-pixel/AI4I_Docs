[Home](../../README.md) › [API Key Management](README.md) › Edit an API key

# Edit an API key

Change a key's name, permissions or budget. The application keeps using the same key, so nothing changes on its side.

| | |
|---|---|
| **Who** | Institution Admin, Adopter Admin |
| **Where** | **Manage > API Keys**, in the **Actions** column |
| **Before you start** | The key is Active |
| **Result** | The change applies, and the key keeps working |

## Flow

![Edit an API key: find the key, choose the right action, make the change and save it. The application keeps using the same key.](../assets/flow-edit-an-api-key.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Find the key in **Manage > API Keys**.
2. Click **Update key** for its name or permissions, **Edit budget** for its budget, or **Bulk Update Budgets** for several keys.
3. Make the change and save it.

## Fields

| To change | Use | Rule |
|---|---|---|
| Name or permissions | **Update key** | Keep at least one permission |
| The budget of one key | **Edit budget** | Not below what the key has already spent |
| The budgets of several keys | **Bulk Update Budgets** | For the active keys of one application |
| Application or expiry | Cannot be changed | Create a new key |

**Bulk Update Budgets**

![The Bulk Update Budgets dialog lists the keys of one application with their allocated, consumed and remaining budget, and a field for each new percentage.](../assets/screen-bulk-budgets.svg)

*Illustration with sample data.*

Select the application, then change the percentage under **Allocation** for each key you need. The amount updates as you type. Click **Save All Changes** when you are done.

## Good to know

- Only the keys you change are saved. The others keep their budgets.
- The total does not have to reach 100%.

## If something goes wrong

| What you see | What to do |
|---|---|
| The actions are disabled | The key is expired or revoked. Create a new one |
| The budget is refused | It is outside the **Allowed range** shown in the dialog |

## Next

[Rotate the key](rotate-an-api-key.md) on a regular schedule to keep it safe.

---

← [Create an API key](create-an-api-key.md) &nbsp;|&nbsp; [Rotate an API key](rotate-an-api-key.md) →
