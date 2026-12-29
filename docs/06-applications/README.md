[Home](../../README.md) › Applications

![Implementation path, step 5 of 6: Onboard applications.](../assets/strip-5.svg)

# Applications

An application is a solution built by an institution that uses AI services. Each application has its own API keys, budget allocation and service fallbacks.

| | |
|---|---|
| **Role** | Institution Admin: own institution. Admin: any institution, including the default organisation |
| **Navigation** | Institution Admin: **Manage > Institution > Applications** tab<br/>Admin: **Manage > Institutions**, select the institution, **Applications** tab |

## Budget allocation

![Budget allocation. The institution budget of 10,00,000 rupees is allocated 40 percent to Farmer Helpline and 30 percent to Crop Advisory, with 30 percent unallocated. Farmer Helpline allocates 50 and 30 percent to its two API keys, with 20 percent unallocated.](../assets/pic-budget-sharing.svg)

The total allocation to applications cannot exceed 100% of the institution's budget. The total allocation to API keys cannot exceed 100% of the application's budget. A portion can remain unallocated.

## In this section

| Page | Purpose |
|---|---|
| [Create an application](create-an-application.md) | Register an application and allocate its budget |
| [Edit an application](edit-an-application.md) | Update the details or budget allocation |
| [Service fallback](service-fallback.md) | Maintain availability when a service is unavailable |

## Application list

![The Applications tab shows how many applications there are, how much of the budget is allocated and available, and a list of applications with actions.](../assets/screen-applications.svg)

*Illustrative screen with sample data.*

| # | Action | Description |
|---|---|---|
| 1 | Edit icon | Updates the name, description or domain |
| 2 | **Edit budget** icon | Updates the budget allocation |
| 3 | **Service fallbacks** icon | Sets the fallback services |

Search by name or domain. Select an application to view its details, budget, active API keys and fallbacks.

**No ceiling** indicates that no budget is allocated to the application. Click the **Edit budget** icon and allocate a budget before you create an API key for it.

## Key points

The Admin manages the adopter's own applications under *default organisation*.

---

← [Audit logs](../05-multi-tenancy/audit-logs.md) &nbsp;|&nbsp; [Create an application](create-an-application.md) →
