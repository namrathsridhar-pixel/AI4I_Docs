[Home](../../README.md) › [Introduction](README.md) › Readiness checklist

![Implementation path, step 2 of 6: Prepare the implementation.](../assets/strip-2.svg)

# Readiness checklist

Confirm each item before you start the implementation. The Adopter Admin and the Institution Admin each have a separate checklist.

## Adopter Admin

**Access**

- [ ] Adopter Admin credentials received from the implementation team
- [ ] Portal URL received, and the sign-in page opens in a supported browser
- [ ] Grafana URL and credentials received

**Models**

- [ ] Each model is hosted and running
- [ ] The platform can reach the endpoint of each model
- [ ] The name, version, task type, description, license and training data details of each model are available

**Services and pricing**

- [ ] The unit size and price of each service are approved. LLM services require separate prices for input, cached input and output tokens
- [ ] The hardware description of each model host is available, for example NVIDIA: RTX 3090
- [ ] The authentication token is available for each endpoint that requires one

**Tiers**

- [ ] The number of tiers is approved
- [ ] The monthly quota for each task type and the rate limit are approved for each tier

**Institutions**

- [ ] The name of each institution, and the name and email address of its primary contact, are available
- [ ] The tier for each institution is approved
- [ ] The budget for each institution is approved, with its start and end dates

## Institution Admin

- [ ] Account activated and password set
- [ ] Expected usage and spending communicated to the Adopter Admin
- [ ] Tier and budget assigned to the institution
- [ ] Applications identified, with the budget allocation for each
- [ ] Name, permissions, budget allocation and expiry defined for each API key
- [ ] Name and email address available for each institution user
- [ ] Data handling, logging and retention settings confirmed with the Adopter Admin

## Key points

- An institution can be onboarded before its tier and budget are approved. Its applications cannot access any service until both are assigned.
- When a model runs on multiple machines, register it once and create one service for each machine.
- Each institution is responsible for the data that its applications collect, use and share through AI4I Orchestrate.

## Next step

Proceed to the [End-to-end setup](end-to-end-setup.md).

---

← [Roles and navigation](roles-and-menu.md) &nbsp;|&nbsp; [End-to-end setup](end-to-end-setup.md) →
