[Home](../../README.md) › [RBAC](README.md) › User and role assignment

# User and role assignment

A role is assigned when a user is added and can be changed later.

| | |
|---|---|
| **Role** | Adopter Admin, Institution Admin |
| **Navigation** | **Users** tab of the institution |
| **Prerequisites** | The user exists. To add a user, see [Institution users](../05-multi-tenancy/institution-users.md) |
| **Outcome** | The new role applies from the user's next sign-in |

## Assignment authority

| Assigned by | Assigned to | Available roles |
|---|---|---|
| **Adopter Admin** | Users of the adopter organisation | Adopter Admin, Moderator, Usage Viewer, User |
| **Adopter Admin** | Users of any institution | Institution Admin, User |
| **Institution Admin** | Users of their own institution | Institution Admin, User |

## Process flow

![Change a user role: edit the user, select the new role and save. The change is rejected if the institution would have no active Institution Admin.](../assets/flow-change-a-role.svg)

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
| 2 | **Manage Roles** | Displays the available roles. Select a role and click **Save Changes** |

## Key points

- When the role of an institution user changes, the user is signed out and must sign in again.
- Self-registered users are assigned the User role by default. The Adopter Admin can change it later.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The change is rejected | The institution would have no active Institution Admin. Assign the role to another user first |
| The user is not listed under **Profile > Roles** | The list contains only users of the adopter organisation. For other users, open the **Users** tab of their institution |

## Next step

Review the permissions of the role in the [Role and permission mapping](permission-mapping.md).

---

← [Role and permission mapping](permission-mapping.md) &nbsp;|&nbsp; [Resource-level access control](resource-access.md) →
