[Home](../../README.md) › [RBAC](README.md) › User and role assignment

# User and role assignment

| Who assigns | To whom | Roles available | Where |
|---|---|---|---|
| Adopter Admin | Adopter staff, in the Default Institution | Admin, Moderator, Usage Viewer, User | **Profile > Roles**, or the institution's **Users** tab |
| Adopter Admin | Users of any institution | Institution Admin, User | The institution's **Users** tab |
| Institution Admin | Users of their own institution | Institution Admin, User | The **Users** tab |

## Change a role

```mermaid
flowchart TB
  S([Open the Users tab]) --> A[Click Edit on the user]
  A --> B[Select the new role]
  B --> C[Click Save Changes]
  C --> D{Allowed?}
  D -->|No| E[Refused. The institution<br/>needs at least one admin]:::warn
  D -->|Yes| F[Role changed]:::ok
  F --> G([User signs in again<br/>with the new access])
  class S,G start
  class A,B,C step
  class D ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Rules

- Each user has one role.
- People who sign up by themselves can only hold the User role.
- The last Institution Admin of an institution cannot be given a lower role.
- When an institution user's role changes, they are signed out and must sign in again.

---

← [Role and permission mapping](permission-mapping.md) &nbsp;|&nbsp; [Resource-level access control](resource-access.md) →
