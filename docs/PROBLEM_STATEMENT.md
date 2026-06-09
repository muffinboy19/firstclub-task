# Problem Statement: Design a Membership Program with Tiers

You are tasked with designing the backend system for a **Membership Program** for **FirstClub**. The platform aims to offer users subscription-based memberships with tiered benefits, and a smooth experience integrated with the shopping and checkout journey.

---

## Key Requirements

### 1. Membership Plans

- Users can choose from **Monthly**, **Quarterly**, and **Yearly** membership plans.
- Each plan comes with **specific pricing**.

### 2. Membership Benefits *(Optional)*

- Free delivery on eligible orders.
- Extra **X%** discount on selected items or categories.
- Access to exclusive deals and early access to sales.
- Optional: Priority support for premium members.
- Each tier unlocks **additional perks** (e.g., higher discounts, faster delivery, exclusive coupons) — **should be configurable**.

### 3. User Actions

- Get membership plans and tiers to be selected by the user.
- **Subscribe** to a plan (plan + tier).
- **Upgrade**, **downgrade** (membership tier), or **cancel** a subscription.
- Track **current membership** and **expiry**.

### 4. Membership Tiers

Users move through tiers (e.g., **Silver**, **Gold**, **Platinum**) based on criteria like:

- Number of orders more than **X**
- Total order value in a month
- User belonging to a certain **cohort**

---

## Deliverables

- Code should be **running**, **demo-able**, and **APIs should be functional**.

## Evaluation Criteria

You will be evaluated on:

- **Abstractions** created
- **Entity design**
- **Extensibility** and **modularity**
- Best practices for **Java**
- **Bonus:** thinking around **concurrency**

---

*Source: FirstClub assignment brief*
