[Home](../../README.md) › [Introduction](README.md) › Readiness checklist

![Implementation path, step 2 of 6: Prepare the implementation.](../assets/strip-2.svg)

# Readiness checklist

Check each item before you start the setup, so that the details needed at each step are available. The Adopter Admin and the Institution Admin each have a separate checklist.

## Adopter Admin

**1. Access**

- [ ] The Adopter Admin credentials are received.
- [ ] The AI4I Orchestrate portal URL is received from the implementation team, and its sign-in page opens in a supported browser.

**2. Models**

- [ ] Each model to be offered is hosted and running on the adopter's infrastructure.
- [ ] The endpoint of each model is available, and the platform can reach it.
- [ ] The details of each model are ready, such as its name, version, task type and endpoint. After sign-in, they are entered in the JSON template downloaded from Model Management.

**3. Services and pricing**

- [ ] For each service (one for each machine a model runs on), the unit size and applicable prices are decided. LLM services need separate input token, cached input token and output token prices.
- [ ] The hardware description of the model host is available, for example NVIDIA: RTX 3090.
- [ ] The authentication token for the model endpoint is available, if the endpoint requires one.

**4. Tiers**

- [ ] The number of tiers to offer is decided. For each tier, the monthly quota for each model task type and the rate limit are decided.

**5. Institutions**

- [ ] The institutions to be onboarded are identified.
- [ ] For each institution, the organisation name and the name and email address of the primary contact are available. A phone number is optional. This contact becomes the Institution Admin.
- [ ] The tier to assign to each institution is decided.
- [ ] The budget of each institution and its *Effective From* and *Effective To* dates are decided.

**6. Monitoring**

- [ ] The Grafana link and sign-in credentials are received from the implementation team.

## Institution Admin

**1. Information to share with the Adopter Admin**

- [ ] The name of the institution.
- [ ] The name and email address of the person who will act as Institution Admin.
- [ ] The expected usage and spend, so that the Adopter Admin can assign a suitable tier and budget.

**2. Access**

- [ ] The AI4I Orchestrate link shared by the Adopter Admin opens in a supported browser.
- [ ] The account is activated and the password is set.
- [ ] The institution has been assigned a tier and budget.

**3. Applications and API keys**

- [ ] The applications that need access are identified, with the budget allocation of each.
- [ ] The name, permissions, budget allocation and expiry of each application's API key are decided.

**4. Institution users**

- [ ] The name and email address of each institution user are available, and the phone number if available.

## Data responsibility

> [!IMPORTANT]
> Each institution is responsible for the data its applications collect, use and share through AI4I Orchestrate. Follow the data-protection requirements of the institution. Confirm the data handling, logging and retention settings of the deployment with the Adopter Admin.

## Key points

An institution can be onboarded before its tier and budget are decided, and they can be assigned later. The applications of the institution cannot access any models until it has both a tier and a budget.

## Next step

Continue to the [End-to-end setup](end-to-end-setup.md).

---

← [Roles and navigation](roles-and-menu.md) &nbsp;|&nbsp; [End-to-end setup](end-to-end-setup.md) →
