# FirstClub Membership Program — Task Understanding

> Document purpose: Capture requirements, domain model, design intent, and evaluation criteria before implementation.

---

## 1. Problem Summary

Design and build a **backend system** for FirstClub's **subscription-based membership program** with **tiered benefits
**. The system must integrate with the shopping/checkout journey and expose **functional, demo-able APIs**.

**Tech expectation:** Java backend, with emphasis on clean abstractions, entity design, extensibility, modularity, and
concurrency awareness.

---

## 2. Core Concepts (Two Orthogonal Dimensions)

Membership is modeled along **two independent axes** that users combine at subscribe time:

| Dimension                | What it means            | Examples                   |
|--------------------------|--------------------------|----------------------------|
| **Plan (billing cycle)** | How often the user pays  | Monthly, Quarterly, Yearly |
| **Tier (loyalty level)** | What perks the user gets | Silver, Gold, Platinum     |

A user **subscribes to a Plan + Tier** combination. Tier can change over time (upgrade/downgrade) independent of billing
cycle, though business rules may constrain valid combinations.

```
User Subscription = Plan (billing) + Tier (benefits) + Status + Expiry
```

---

## 3. Functional Requirements

### 3.1 Membership Plans

- Offer **Monthly**, **Quarterly**, and **Yearly** plans.
- Each plan has **specific pricing** (configurable, not hard-coded in business logic).
- Plans define **billing duration** and **renewal behavior**.

### 3.2 Membership Benefits (Configurable Per Tier)

Benefits are **optional and configurable** — the system should not assume fixed perk sets.

| Benefit          | Description                                                 |
|------------------|-------------------------------------------------------------|
| Free delivery    | On eligible orders (eligibility rules should be extensible) |
| Extra discount   | X% off selected items or categories                         |
| Exclusive deals  | Access to member-only offers                                |
| Early access     | Sales/events before general public                          |
| Priority support | Optional premium perk                                       |

**Key design note:** Higher tiers unlock **additional or enhanced** perks (e.g., higher discount %, faster delivery SLA,
exclusive coupons). Benefit definitions must be **data-driven / configurable**, not buried in `if (tier == GOLD)` logic.

### 3.3 User Actions (API Surface)

| Action                     | Description                                                                   |
|----------------------------|-------------------------------------------------------------------------------|
| **List plans & tiers**     | Return available plans, tiers, pricing, and benefits for user selection       |
| **Subscribe**              | User selects plan + tier; create active subscription                          |
| **Upgrade tier**           | Move to a higher tier (may trigger proration / immediate effect rules)        |
| **Downgrade tier**         | Move to a lower tier (may apply at period end or immediately — policy-driven) |
| **Cancel**                 | End subscription (immediate vs end-of-period is a business rule)              |
| **Get current membership** | Return active plan, tier, status, expiry/renewal date                         |

### 3.4 Tier Progression Criteria

Users **earn or qualify** for tiers based on configurable criteria:

- **Order count** — e.g., more than X orders in a period
- **Order value** — e.g., total spend in a month exceeds threshold
- **Cohort membership** — e.g., user belongs to a marketing/loyalty cohort

**Design implication:** Tier eligibility should use a **strategy/rule engine** pattern so new criteria can be added
without modifying core subscription logic.

---

## 4. Domain Entities (Proposed)

### 4.1 Catalog / Configuration (mostly static, admin-managed)

```
MembershipPlan
  - id, name (MONTHLY | QUARTERLY | YEARLY)
  - price, currency, durationInDays
  - active

MembershipTier
  - id, name (SILVER | GOLD | PLATINUM)
  - rank / level (for upgrade/downgrade ordering)
  - active

Benefit
  - id, type (FREE_DELIVERY | DISCOUNT | EXCLUSIVE_DEAL | EARLY_ACCESS | PRIORITY_SUPPORT)
  - config (JSON/map: discountPercent, categoryIds, minOrderValue, etc.)

TierBenefit (join)
  - tierId, benefitId, overrideConfig (tier-specific params)
```

### 4.2 User / Runtime (transactional)

```
UserMembership
  - userId
  - planId, tierId
  - status (ACTIVE | CANCELLED | EXPIRED | PENDING)
  - startDate, expiryDate, autoRenew
  - cancelledAt (nullable)

MembershipHistory / Audit
  - userId, action (SUBSCRIBED | UPGRADED | DOWNGRADED | CANCELLED | RENEWED)
  - fromPlan, toPlan, fromTier, toTier
  - timestamp, metadata
```

### 4.3 Tier Qualification (evaluation inputs)

```
TierEligibilityRule
  - tierId
  - ruleType (ORDER_COUNT | ORDER_VALUE | COHORT)
  - threshold / parameters
  - evaluationWindow (MONTHLY | LIFETIME | etc.)

UserOrderStats (or external service contract)
  - userId, orderCount, totalOrderValue, period

UserCohort (or external service contract)
  - userId, cohortIds
```

---

## 5. API Endpoints (Draft)

| Method | Endpoint                                        | Purpose                              |
|--------|-------------------------------------------------|--------------------------------------|
| `GET`  | `/api/membership/catalog`                       | List plans, tiers, benefits, pricing |
| `GET`  | `/api/membership/plans`                         | List plans only                      |
| `GET`  | `/api/membership/tiers`                         | List tiers with benefits             |
| `POST` | `/api/membership/subscribe`                     | `{ userId, planId, tierId }`         |
| `GET`  | `/api/membership/users/{userId}`                | Current membership + expiry          |
| `POST` | `/api/membership/users/{userId}/upgrade`        | `{ targetTierId }`                   |
| `POST` | `/api/membership/users/{userId}/downgrade`      | `{ targetTierId }`                   |
| `POST` | `/api/membership/users/{userId}/cancel`         | Cancel subscription                  |
| `GET`  | `/api/membership/users/{userId}/eligible-tiers` | Tiers user qualifies for (optional)  |

---

## 6. Design Principles & Abstractions

### 6.1 Separation of Concerns

| Layer          | Responsibility                              |
|----------------|---------------------------------------------|
| **Controller** | HTTP, validation, DTO mapping               |
| **Service**    | Orchestration, business rules, transactions |
| **Domain**     | Entities, enums, invariants                 |
| **Repository** | Persistence                                 |
| **Strategy**   | Tier eligibility rules, benefit resolution  |
| **Policy**     | Upgrade/downgrade/cancel timing rules       |

### 6.2 Extensibility Hooks

1. **Benefit type registry** — new benefit types via enum + handler without changing subscription core.
2. **Tier eligibility strategies** — `TierEligibilityEvaluator` interface with pluggable implementations.
3. **Billing policy** — abstract proration / effective-date rules for tier changes.
4. **External integrations** — order stats and cohort data via interfaces (mock in demo).

### 6.3 Concurrency Considerations

- **Subscribe / upgrade / downgrade** on same `userId` must be **serialized** (DB row lock, optimistic versioning, or
  distributed lock).
- **Idempotency** on subscribe to prevent duplicate active memberships.
- **Invariant:** At most one `ACTIVE` membership per user (unless product says otherwise).
- **Tier re-evaluation** (batch job) vs **on-demand** (at checkout) — document race conditions and use eventual
  consistency where appropriate.

### 6.4 Checkout Integration (Future / Boundary)

At checkout, the system should answer:

- Is user an active member?
- What benefits apply to this cart? (free delivery, discount %)
- Which tier-qualified perks are unlocked?

Expose a **`MembershipBenefitResolver`** service that checkout calls with `(userId, cartContext)`.

---

## 7. State Machine — User Membership

```
                    subscribe
         [NONE] ──────────────────► [ACTIVE]
                                        │
                    ┌───────────────────┼───────────────────┐
                    │ upgrade/downgrade │ cancel          │ expiry (no renew)
                    ▼                   ▼                 ▼
               [ACTIVE]            [CANCELLED]        [EXPIRED]
               (tier changed)      (may retain        (terminal)
                                    access until
                                    period end)
```

Status transitions should be **explicit** and **audited**.

---

## 8. Non-Functional / Demo Requirements

- Application must **run locally** (e.g., Spring Boot + H2/PostgreSQL).
- APIs must be **testable** via curl/Postman/OpenAPI.
- Seed data for plans, tiers, and sample benefits.
- Sample user flows documented in README.

---

## 9. Evaluation Criteria (What Reviewers Care About)

| Area              | Expectation                                                 |
|-------------------|-------------------------------------------------------------|
| **Entity design** | Clear model; plan vs tier separation; configurable benefits |
| **Abstractions**  | Strategy/policy patterns; not monolithic god services       |
| **Extensibility** | New tier rules and benefit types without core rewrites      |
| **Modularity**    | Layered packages; single responsibility                     |
| **Concurrency**   | Safe concurrent updates; documented locking approach        |
| **API quality**   | RESTful, consistent errors, functional end-to-end           |

---

## 10. Open Questions / Assumptions (To Confirm During Build)

1. Can a user switch **plan** (Monthly → Yearly) or only **tier**? — *Assume both may be needed; tier change is
   required, plan change is nice-to-have.*
2. On cancel, does access continue until `expiryDate`? — *Assume yes (standard subscription behavior).*
3. Is tier auto-upgraded when eligibility criteria are met, or manual only? — *Support both: auto-evaluation + manual
   upgrade within eligible set.*
4. Payment integration? — *Out of scope for demo; subscribe marks membership active.*
5. Single currency? — *Assume INR or generic currency field.*

---

## 11. Suggested Implementation Phases

1. **Phase 1 — Foundation:** Project scaffold, entities, repositories, seed data.
2. **Phase 2 — Catalog APIs:** List plans, tiers, benefits.
3. **Phase 3 — Subscription lifecycle:** Subscribe, get status, cancel.
4. **Phase 4 — Tier changes:** Upgrade, downgrade with validation.
5. **Phase 5 — Eligibility engine:** Rule strategies + eligible-tiers endpoint.
6. **Phase 6 — Polish:** Concurrency guards, audit log, OpenAPI, demo script.

---

## 12. Glossary

| Term             | Meaning                                         |
|------------------|-------------------------------------------------|
| **Plan**         | Billing frequency (Monthly/Quarterly/Yearly)    |
| **Tier**         | Loyalty level determining benefit package       |
| **Benefit**      | A perk attached to a tier (configurable)        |
| **Subscription** | User's active plan + tier binding with expiry   |
| **Eligibility**  | Rules determining which tiers a user can attain |

---

*Last updated: 2026-06-07*
