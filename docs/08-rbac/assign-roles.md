[Home](../../README.md) › [RBAC](README.md) › User and role assignment

# User and role assignment

A role is assigned when a user is added by an administrator, and can be changed later. The role of a self-registered user is always **User** and cannot be changed.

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
| To remove the Institution Admin role from a user: another Institution Admin is active | The change is not allowed. Assign the role to another user first |
| To remove the Institution Admin role from a user: the user is not the primary contact | The change is not allowed. The Adopter Admin clicks **Change contact** in the [institution details](../05-multi-tenancy/view-and-edit-institutions.md#editable-details) and selects another Institution Admin first |
| To remove the Adopter Admin role from a user: another Adopter Admin is active | The change is not allowed. Assign the role to another user of the adopter organisation first |
| The user was added by an administrator, and did not sign up | The role cannot be changed. Self-registered users always have the User role |
| The user belongs to the organisation for which the role is available | The role is not listed. See the table above |

## Process flow

![Change a user role: edit the user, select the new role and save. To remove the Institution Admin role, another Institution Admin must be active and the user must not be the primary contact.](../assets/flow-change-a-role.svg)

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
| 1 | **User** | Selects a user of the adopter organisation. The current role is shown below |
| 2 | **Manage Roles** | Shows the available roles. Select a different role and click **Save Changes** |

## Key points

- When the role of an institution user changes, the user is signed out and must sign in again. An adopter user is not signed out, and the new role applies within 60 minutes.
- In the role list of the portal, the Adopter Admin role is shown as **Admin**.
- Self-registered users stay in the **User** role. For another role, the Adopter Admin adds the person as a new user with an email address that is not registered yet.

## Troubleshooting

| Issue | Resolution |
|---|---|
| The change is not allowed | The user is the only active administrator, or the primary contact of the institution. See [Conditions](#conditions) |
| The user is not listed under **Profile > Roles** | The list contains only users of the adopter organisation. For other users, open the **Users** tab of their institution |

## Outcome and next step

| | |
|---|---|
| **Outcome** | The role of the user is updated and applies from the next sign-in. |
| **Next** | Continue to [Role and permission mapping](permission-mapping.md) to review the permissions of the role. |

---

← [Role and permission mapping](permission-mapping.md) &nbsp;|&nbsp; [Resource-level access control](resource-access.md) →
