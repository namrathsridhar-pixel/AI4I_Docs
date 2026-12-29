[Home](../../README.md) › [RBAC](README.md) › User and role assignment

# User and role assignment

A role is assigned when a user is added and can be changed later.

| | |
|---|---|
| **Objective** | Assign or change the role of a user. |
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Users** tab of the institution |
| **Prerequisites** | The user already exists. To add a user, see [Institution users](../05-multi-tenancy/institution-users.md). |

## Assignment authority

| Assigned by | Assigned to | Available roles |
|---|---|---|
| **Adopter Admin** | Users of the adopter organisation | Adopter Admin, Moderator, Usage Viewer, User |
| **Adopter Admin** | Users of any institution | Institution Admin, User |
| **Institution Admin** | Users of their own institution | Institution Admin, User |

## Conditions

| Condition | If it is not met |
|---|---|
| Another Institution Admin stays active in the institution | The change is not allowed. Assign the role to another user first |
| The user belongs to the organisation for which the role is available | The role is not listed. See the table above |

## Process flow

![Change a user role: edit the user, select the new role and save. The change is not allowed if the institution would have no active Institution Admin.](../assets/flow-change-a-role.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Users** tab and click the edit icon next to the user.
2. Select the new **Role**.
3. Click **Save Changes**.

## Assignment through the Profile page

For users of the adopter organisation, the Adopter Admin can also open **Profile > Roles**.

![The Roles tab on the Profile page. Select a user, then click Manage Roles.](../assets/screen-manage-roles.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **User** | Selects a user of the adopter organisation |
| 2 | **Manage Roles** | Shows the available roles. Select a role and click **Save Changes** |

## Key points

- When the role of an institution user changes, the user is signed out and must sign in again.
- Self-registered users are assigned the User role by default. The Adopter Admin can change it later.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The change is not allowed | The institution would have no active Institution Admin. Assign the role to another user first |
| The user is not listed under **Profile > Roles** | The list contains only users of the adopter organisation. For other users, open the **Users** tab of their institution |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The role of the user is updated and applies from the next sign-in. |
| **Next** | Continue to [Role and permission mapping](permission-mapping.md) to review the permissions of the role. |

---

← [Role and permission mapping](permission-mapping.md) &nbsp;|&nbsp; [Resource-level access control](resource-access.md) →
