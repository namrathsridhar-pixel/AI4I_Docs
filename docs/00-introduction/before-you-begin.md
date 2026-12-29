[Home](../../README.md) › [Introduction](README.md) › Before you begin

# Before you begin

Collect these details first. Setup then takes only a few steps.

## Checklist for the Adopter Admin

**Access**

- [ ] Your Adopter Admin sign-in details, from your implementation team
- [ ] The portal link, and it opens in your browser
- [ ] The monitoring (Grafana) link and sign-in details

**Models**

- [ ] Each model is hosted and running
- [ ] The platform can reach each model's endpoint
- [ ] Each model's name, version, task type, description, license and training data details

**Services and prices**

- [ ] The unit size and price for each service. An LLM service needs three prices: input, cached input and output tokens
- [ ] The hardware description, for example NVIDIA: RTX 3090
- [ ] The authentication token, if the endpoint needs one

**Tiers**

- [ ] How many tiers you will offer
- [ ] The monthly quota for each task type, and the rate limit, for each tier

**Institutions**

- [ ] Each institution's name, and its contact's name and email address
- [ ] The tier for each institution
- [ ] The budget for each institution, with its start and end dates

## Checklist for the Institution Admin

- [ ] You have set your password from the activation email
- [ ] You have told your Adopter Admin how much you expect to use and spend, so they can choose a tier and budget
- [ ] Your institution has a tier and a budget
- [ ] You have checked how your deployment handles, logs and keeps data. Your institution is responsible for the data its applications send
- [ ] The list of applications that need access, and each one's share of the budget
- [ ] For each API key: its name, permissions, budget share and expiry
- [ ] The name and email address of each user you want to add

## Good to know

- You can onboard an institution before you decide its tier and budget. Its applications cannot use any model until it has both.
- If the same model runs on several machines, register it once. Then create one service for each machine.

## Next

Start the [End-to-end setup](end-to-end-setup.md).

---

← [Roles and menu](roles-and-menu.md) &nbsp;|&nbsp; [End-to-end setup](end-to-end-setup.md) →
