[Home](../../README.md) › [RBAC](README.md) › User and role assignment

# User and role assignment

You give a role when you add a user, and you can change it later.

| | |
|---|---|
| **Who** | Adopter Admin, Institution Admin |
| **Where** | The institution's **Users** tab |
| **Before you start** | The user already exists. To add one, see [Institution users](../05-multi-tenancy/institution-users.md) |
| **Result** | The user has the new role the next time they sign in |

## Who can assign what

| Who | To whom | Roles |
|---|---|---|
| **Adopter Admin** | The adopter's own staff | Adopter Admin, Moderator, Usage Viewer, User |
| **Adopter Admin** | Users of any institution | Institution Admin, User |
| **Institution Admin** | Users of their own institution | Institution Admin, User |

## Flow

![Change a user role: edit the user, select the new role and save. The change is refused if the institution would have no active Institution Admin.](../assets/flow-change-a-role.svg)

*Each column shows who acts. The blue numbers match the steps below.*

## Steps

1. Open the **Users** tab and click the edit icon next to the user.
2. Select the new **Role**.
3. Click **Save Changes**.

## Another way for the adopter's staff

The Adopter Admin can also open **Profile > Roles**.

![The Roles tab on the Profile page. Select a user, then click Manage Roles.](../assets/screen-manage-roles.svg)

*Illustration with sample data.*

| # | On screen | What it does |
|---|---|---|
| 1 | **User** | Selects a person from the adopter's own staff |
| 2 | **Manage Roles** | Opens the list of roles. Select one, then click **Save Changes** |

## Good to know

- When the role of an institution's user changes, the user is signed out and signs in again with the new access.
- People who sign up by themselves get the User role at first. The Adopter Admin can change it later, in the same way as for any other user.

## If something goes wrong

| What you see | What to do |
|---|---|
| The change is refused | The institution would have no active Institution Admin. Give the role to someone else first |
| You cannot find the person under **Profile > Roles** | That list shows only the adopter's own staff. For other people, open their institution's **Users** tab |

## Next

See what the role allows in the [Role and permission mapping](permission-mapping.md).

---

← [Role and permission mapping](permission-mapping.md) &nbsp;|&nbsp; [Resource-level access control](resource-access.md) →
