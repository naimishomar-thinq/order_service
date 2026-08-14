[← Back to PRD index](product-requirements.md)

---

# Pre-Trade Risk & Authorisation

Every check that must pass before an order is released to the exchange, and every consequence of those checks over the order's life: instrument and session eligibility, order parameter validity, affordability against the account's available limit, depository authorisation for a delivery sell, and per-account rate and value limits. Requirement IDs in this file are numbered `REQ-100`–`REQ-199`.

This feature area is the gate that [Order Lifecycle](product-requirements-order-lifecycle.md) and [Advanced Order Types](product-requirements-advanced-orders.md) both call before releasing anything to the exchange. The operator-facing controls that configure and override these limits are owned by [Risk Operations](product-requirements-risk-operations.md). The sellable-quantity figure this area consumes on a delivery sell is owned by [Holdings & Settlement](product-requirements-holdings.md).

## User Personas

Served by the **Retail Self-Trader**, whose orders are the subject of every check, and the **Risk & Compliance Operator**, who owns the limits these checks enforce. Both are defined once in the index — see [User Personas](product-requirements.md#user-personas).

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Retail Self-Trader | Subject of the checks. Never invokes them directly. | To know, before committing, what an order will cost and whether it can be placed — and if it is blocked, exactly which rule blocked it and what to do about it. |
| Risk & Compliance Operator | Owns the limits and the block list the checks enforce. | Confidence that no order reaches the exchange without passing every check, and a record of every block with its reason. |

## User Flows

### Flow 1: Pre-trade check on a buy order

- **Persona:** Retail Self-Trader (as subject)
- **Trigger:** The customer commits a buy order.
- **Preconditions:** The customer is authenticated with an active trading account.

**Main Flow (Happy Path)**

1. Customer commits the order → System confirms the account is active and not blocked by risk operations.
2. System confirms the instrument is tradeable today on its listing exchange and that the current market session accepts this order type and validity.
3. System validates quantity against the instrument's lot size and freeze quantity, and price and trigger price against the instrument's tick size and the day's price band.
4. System checks the order against the account's per-order value limit and the account's order rate limit for the current window.
5. System calculates the funds or margin the order requires under its product type and compares it against the account's most recently refreshed available limit, without calling any external system.
6. Requirement is within the available limit → System returns a pass carrying the calculated requirement and the age of the limit it was checked against, and the order proceeds to release, where the routing partner's risk system decides authoritatively.

**Alternate Flows / Branches**

- **Branch A — intraday product:** The requirement calculated at step 5 is the intraday margin for the instrument rather than the full order value, and the customer is shown which of the two was applied.
- **Branch B — order reduces an existing exposure:** Where the order closes or reduces an open position in the same instrument and product, the requirement is calculated on the net effect rather than gross, and the customer is shown the netted requirement.
- **Branch C — amendment rather than a new order:** Only the difference between the new and the existing requirement is evaluated. An amendment that does not increase the requirement is never blocked on affordability, because the account is already carrying the existing exposure.

**Error / Exception Flows**

- **If the account is blocked** → System fails the check with the reason "trading is blocked on this account" and the operator-supplied note where one exists → Customer contacts support.
- **If the instrument is not tradeable or the session does not accept the order** → System fails the check naming the specific condition, for example "this instrument is suspended today" or "stop-loss orders are not accepted in the pre-open session" → Customer waits or amends the order.
- **If a parameter is invalid** → System fails the check naming the parameter, the rule and the permitted value, for example "quantity must be a multiple of the lot size, 1" → Customer corrects the order.
- **If the per-order value limit or the rate limit is exceeded** → System fails the check stating the limit and the current usage → Customer reduces the order or waits.
- **If the requirement exceeds the known available limit** → System fails the check stating the amount required, the amount available, the shortfall, and when the available amount was last confirmed → Customer adds funds or reduces the order.
- **If the account's available limit is stale beyond its bound** → System does not fail the check. It releases the order, marks the displayed limit as stale, and lets the routing partner's risk system decide, because that system re-checks affordability at submission regardless. See `BR-PT-04`.
- **If the order passes the platform check and the routing partner then rejects it for margin** → System presents the rejection as the market's rather than the platform's, states the reason as received, and records the divergence → Customer sees an honest account of what happened.

**Postconditions / Success State**

Either every eligibility and authorisation check passed and the order was released for the authority to decide, or a check failed, no order was released, and the customer holds a specific reason. The platform never claims an order will be accepted.

**Related Edge Cases**

"Limit snapshot stale at commit", "Platform check passes and the authority rejects".

### Flow 2: Delivery sell with depository authorisation

- **Persona:** Retail Self-Trader
- **Trigger:** The customer commits a sell order with delivery product against shares they hold.
- **Preconditions:** The customer holds a sellable quantity of the instrument.

**Main Flow (Happy Path)**

1. Customer commits a delivery sell → System confirms the sellable quantity, as defined by [Holdings & Settlement](product-requirements-holdings.md), is at least the order quantity.
2. System checks whether a standing depository authorisation covers this account and instrument.
3. Standing authorisation exists → System records the authorisation reference against the order and the check passes.
4. Order proceeds to release with no further customer action.

**Alternate Flows / Branches**

- **Branch A — no standing authorisation:** The System asks the customer to authorise this specific sale through the depository's authorisation journey before the order is released. The order is held in an unreleased state, visibly labelled as awaiting authorisation, until the customer completes or abandons it.
- **Branch B — customer completes the per-transaction authorisation:** The System records the authorisation reference and quantity, and releases the order.
- **Branch C — intraday sell rather than delivery:** No depository authorisation is required, because no shares leave the customer's account; the check is skipped and the order is subject to intraday margin instead.
- **Branch D — partial authorisation:** The customer authorises fewer shares than the order quantity. The System does not release a partially-covered order; it states the authorised quantity and offers to place an order for that quantity instead.

**Error / Exception Flows**

- **If the sellable quantity is less than the order quantity** → System fails the check stating the sellable quantity and how it differs from the total holding, for example shares still awaiting settlement → Customer reduces the order.
- **If the customer abandons the authorisation journey** → System does not release the order, records it as rejected with the reason "not authorised", and tells the customer plainly that no order was placed.
- **If the depository cannot be reached** → System fails the check with the reason "we could not confirm your authorisation", does not release the order, and does not assume authorisation was given → Customer retries.

**Postconditions / Success State**

No delivery sell is ever released to the exchange without a recorded authorisation reference covering at least the order quantity.

**Related Edge Cases**

"Authorisation granted after the order was abandoned", "Sellable quantity changes between check and release".

### Flow 3: Keeping the customer's buying power honest

- **Persona:** Retail Self-Trader (as beneficiary)
- **Trigger:** The customer's available limit changes — because an order was accepted, a trade executed, funds moved, or the risk system revised the account's limits.
- **Preconditions:** The customer has an active account.

**Main Flow (Happy Path)**

1. The account's available limit changes at the authority → System receives the revised limit and records it with the time it was obtained.
2. System updates the customer's displayed buying power and the figure its own affordability check uses.
3. Customer sees their buying power change, with the time it is current as of.

**Alternate Flows / Branches**

- **Branch A — order accepted:** The authority reduces the account's available limit by the margin it blocked. The platform does not predict or pre-apply that reduction; it reflects the authority's revised figure when it arrives, so the displayed figure is never a platform guess.
- **Branch B — order rejected, cancelled or expired:** The authority restores the limit, and the platform reflects it. Because the platform never held anything, there is nothing for it to release and nothing it can leak.
- **Branch C — partial fill:** The authority adjusts the limit as it sees fit for the executed and unexecuted portions. The platform reflects the result rather than modelling the rule.

**Error / Exception Flows**

- **If the limit cannot be refreshed within its staleness bound** → System keeps showing the last known figure, marks it stale with its age, continues to accept orders per `BR-PT-04`, and raises the condition to risk operations → Operator investigates while customers keep trading.
- **If the refreshed limit contradicts what the platform predicted** → System adopts the authority's figure without reconciliation or merging, and records the divergence so that a systematically wrong local calculation becomes visible.
- **If limit refreshes stop entirely across many accounts** → System raises it as a platform incident rather than as many individual stale limits.

**Postconditions / Success State**

The displayed buying power is either the authority's current figure or is explicitly labelled with its age. The platform never presents a figure it computed itself as though the authority had confirmed it.

**Related Edge Cases**

"Limit refresh lost during the open-bell burst", "Displayed limit contradicts an accepted order".

## Functional Requirements

### Must Have Features

#### Feature: Order Parameter & Eligibility Validation (REQ-100)

- **User Story:** As a Retail Self-Trader, I want an invalid order stopped before it costs me anything, so that I learn about the problem from a clear message rather than an exchange rejection.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a customer commits an order, THE SYSTEM SHALL verify the instrument is tradeable on its listing exchange for the current trading day before releasing the order.`
- [ ] `THE SYSTEM SHALL validate quantity against the instrument's lot size and freeze quantity, and price and trigger price against its tick size and the day's price band.`
- [ ] `IF the current market session does not accept the submitted order type or validity, THEN THE SYSTEM SHALL reject the order naming the session and the restriction.`
- [ ] `WHEN a validation fails, THE SYSTEM SHALL name the parameter, the rule and the permitted value in the message returned to the customer.`
- [ ] `THE SYSTEM SHALL apply every validation on the platform before release, and SHALL NOT rely on the exchange rejecting an invalid order.`

#### Feature: Pre-Trade Affordability Check (REQ-101)

> **Requirement changed at iteration 3.** This feature previously specified that the platform reserve funds against an order before releasing it. Investigation at Stage 3 established that no reserve-or-release capability exists in any available funds or risk system: margin is computed and blocked by the order routing partner's own risk system at the moment of submission. Reserve-before-release was therefore not implementable, and the change was authorised explicitly rather than accommodated silently. See [R-10](product-requirements.md#risks) for the resolution record. The platform's obligation is now to give the customer a fast and accurate answer in the common case, while the routing partner remains the authority.

- **User Story:** As a Retail Self-Trader, I want to be told immediately when I cannot afford an order, so that I am not sent to the market only to be rejected.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN an order passes validation, THE SYSTEM SHALL calculate the funds or margin the order requires under its product type and SHALL compare it against the account's most recent known available limit before releasing the order.`
- [ ] `IF the calculated requirement exceeds the account's known available limit, THEN THE SYSTEM SHALL reject the order before release, stating the required amount, the available amount, the shortfall, and the time as of which the available amount is known.`
- [ ] `THE SYSTEM SHALL perform this check without a synchronous call to any external system, so that it adds no external round trip to the order path.`
- [ ] `WHERE an order reduces an existing exposure in the same instrument and product, THE SYSTEM SHALL calculate the requirement on the net effect and SHALL show the customer the netted figure.`
- [ ] `WHEN an order is amended, THE SYSTEM SHALL evaluate only the difference between the new and existing requirement.`
- [ ] `THE SYSTEM SHALL present this check to the customer as an affordability check and SHALL NOT represent it as a guarantee that the order will be accepted.`

#### Feature: Authoritative Margin Outcome & Limit Convergence (REQ-102)

> **Requirement changed at iteration 3**, replacing "Reservation Release on Terminal State". With no reservation taken there is nothing to release; the obligation that replaces it is to keep the platform's view of the customer's available limit converged with the authority's, and to surface the authority's verdict honestly when it differs from the platform's own check.

- **User Story:** As a Retail Self-Trader, I want the buying power I am shown to track reality, and a clear explanation when the market rejects an order my broker's app said I could afford.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL treat the order routing partner's risk system as the authority on whether an account can afford an order, and SHALL NOT override or suppress its verdict.`
- [ ] `WHEN an order is rejected for insufficient margin after release, THE SYSTEM SHALL present the rejection as such, distinguish it from a rejection raised by the platform's own check, and SHALL NOT present it as a platform fault.`
- [ ] `THE SYSTEM SHALL refresh the account's available limit continuously, and SHALL record the time each refresh was obtained.`
- [ ] `WHEN a customer's available limit is displayed, THE SYSTEM SHALL state the time as of which it is current.`
- [ ] `IF the available limit cannot be refreshed for longer than the limit staleness bound, THEN THE SYSTEM SHALL continue to accept orders, SHALL mark the displayed limit as stale, and SHALL raise the condition to risk operations.`
- [ ] `THE SYSTEM SHALL record every instance where its own affordability check passed but the authority subsequently rejected for margin, so that divergence between the two is measurable.`

#### Feature: Depository Authorisation for Delivery Sell (REQ-103)

- **User Story:** As a Retail Self-Trader, I want to authorise the delivery of my shares once and have that honoured, so that selling is not obstructed while my shares stay protected.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a customer commits a delivery sell, THE SYSTEM SHALL confirm a valid depository authorisation covering the account, instrument and at least the order quantity before releasing the order.`
- [ ] `WHERE a standing authorisation covers the sale, THE SYSTEM SHALL release the order without requiring further customer action.`
- [ ] `IF no authorisation covers the sale, THEN THE SYSTEM SHALL hold the order unreleased, present the authorisation journey, and label the order as awaiting authorisation.`
- [ ] `IF the customer authorises fewer shares than the order quantity, THEN THE SYSTEM SHALL NOT release a partially-covered order and SHALL offer an order for the authorised quantity instead.`
- [ ] `WHEN authorisation is obtained, THE SYSTEM SHALL record its reference and covered quantity against the order.`
- [ ] `THE SYSTEM SHALL NOT require depository authorisation for an intraday sell.`

#### Feature: Per-Account Order Rate & Value Limits (REQ-104)

- **User Story:** As a Risk & Compliance Operator, I want a per-account ceiling on order size and order rate, so that one runaway account cannot damage the platform or breach exchange discipline.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL enforce a per-account maximum single-order value and a per-account maximum order submission rate, both configurable by risk operations.`
- [ ] `IF an order exceeds the per-order value limit, THEN THE SYSTEM SHALL reject it stating the limit.`
- [ ] `IF an account exceeds its order submission rate, THEN THE SYSTEM SHALL reject further orders stating the limit and when submission may resume.`
- [ ] `THE SYSTEM SHALL record every order and every resulting trade per account so that the ratio between them can be monitored against exchange discipline expectations.`
- [ ] `WHEN a limit rejection occurs, THE SYSTEM SHALL record it with the account, the limit, the observed value and the time.`

#### Feature: Account Trading Block Check (REQ-105)

- **User Story:** As a Risk & Compliance Operator, I want a blocked account's orders stopped at the first gate, so that a block takes effect immediately and without exception.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE an account is blocked by risk operations, THE SYSTEM SHALL reject every new order and every amendment on that account before any other check runs.`
- [ ] `WHILE an account is blocked, THE SYSTEM SHALL continue to permit withdrawal of the account's working orders.`
- [ ] `WHEN an order is rejected because the account is blocked, THE SYSTEM SHALL state that trading is blocked and include the operator-supplied note where one exists.`

### Should Have Features

#### Feature: Pre-Commit Requirement Preview (REQ-106)

- **User Story:** As a Retail Self-Trader, I want to see what an order will require before I commit to it, so that I am not surprised by a rejection.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE the customer is composing an order, THE SYSTEM SHALL show the estimated funds or margin the order will require and the customer's available amount.`
- [ ] `THE SYSTEM SHALL label the preview as an estimate and SHALL state that the binding figure is calculated at commit.`

### Could Have Features

#### Feature: Shortfall Resolution Prompt (REQ-107)

- **User Story:** As a Retail Self-Trader, I want a direct route to add funds when an order is short, so that I can complete the trade without hunting for the option.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE an order is rejected for a funds shortfall, THE SYSTEM SHALL offer the customer a direct route to add funds and SHALL state the exact shortfall amount.`
- [ ] `THE SYSTEM SHALL state when added funds will become available for trading, and SHALL NOT imply that funding is immediate where it is not.`

The funding journey itself is [Out of Scope](product-requirements.md#out-of-scope); this requirement links out to it rather than implementing it, and is therefore deliverable only once that journey exists.

### Won't Have (This Phase)

Derivatives margin models, collateral valuation and haircuts, and cross-segment margin netting. See [Out of Scope](product-requirements.md#out-of-scope).

## Non-Functional Requirements

- **Performance:** The complete pre-trade check set adds no more than 1 ms at the 99th percentile to the order path, and makes no synchronous external call. Basis: the order write path's total budget is 3 ms, which the platform's own services must share; a check that called an external system could not fit within it at all. This figure replaces the 150 ms target stated before iteration 3, which assumed a reservation round trip that no longer occurs.
- **Reliability:** The account's available limit is refreshed continuously and its age is always known. A limit older than the limit staleness bound of 30 seconds is marked stale to the customer and raised to risk operations, but does not stop the customer trading. Basis: `[PROPOSED: pending eng confirmation]`.
- **Accuracy:** The platform's affordability check disagrees with the authority's verdict in fewer than 1% of orders that pass the platform check, measured monthly. Basis: the check's only justification is that it is usually right; beyond this rate it misleads more than it helps and should be reconsidered. `[PROPOSED: pending eng confirmation]`.
- **Reliability:** Checks fail closed. Where any dependency needed for a check cannot be consulted, the order is rejected rather than released unchecked. Basis: releasing an unchecked order can create an unfunded or unauthorised obligation, which is materially worse for the customer than a rejection they can retry.
- **Security & Privacy (outcomes only):** A customer's available funds, limits and authorisation status are visible only to that customer and to authorised operators. A rejection message states the customer's own shortfall but never any other account's data.
- **Compliance:** No delivery sell is released without a recorded depository authorisation, and every authorisation reference is retained for the regulatory record-keeping period. See [Compliance NFRs](product-requirements.md#non-functional-requirements).

## Detailed Feature Specification

### Feature: Pre-Trade Affordability Check (REQ-101) and Authoritative Margin Outcome (REQ-102)

**Description:** The platform neither holds the customer's money nor decides whether they can afford a trade. The order routing partner's risk system does both, at the moment of submission. What the platform owns is the customer's *experience* of that decision: answering fast and in plain language when the answer is obviously no, keeping its own view of the customer's buying power close to the truth, and being honest when the authority disagrees with it. The rules below are therefore about the honesty of a prediction rather than the integrity of a reservation, which is a materially different obligation from the one this section carried before iteration 3.

**Business Rules:**

- **BR-PT-01 — Check before release; the authority decides.** Every order is checked for affordability before release, and the order routing partner's risk system decides authoritatively at submission. The platform's check exists to give a fast, well-explained answer in the common case, never to substitute for the authority's. A passing platform check is not a promise of acceptance, and the product must never imply that it is.
- **BR-PT-02 — The affordability check adds no external round trip.** The check is computed from data the platform already holds: the account's continuously-refreshed limit and locally-held margin parameters. It never makes a synchronous call to an external system on the order path, because the order path's time budget does not admit one.
- **BR-PT-03 — Divergence is measured, not hidden.** Every case where the platform's check passed and the authority then rejected for margin is recorded. That divergence rate is the measure of whether the platform's check is worth having; an unmeasured check silently drifts into being misleading.
- **BR-PT-04 — Fail closed on eligibility and authorisation; fail open on affordability.** A check that protects against an outcome the platform alone can prevent — an ineligible instrument, a closed session, an invalid parameter, a missing depository authorisation, a blocked account — fails closed: if it cannot be completed, the order is not released. Affordability is the exception, and deliberately so: the authority re-checks it at submission regardless, so refusing to route on a stale limit would deny a customer a trade the market would have accepted, while routing costs only a rejection the authority was always entitled to issue.
- **BR-PT-05 — Netting only against a confirmed exposure.** A reduced requirement is applied only where an existing open position in the same instrument and product is confirmed by [Positions & Intraday P&L](product-requirements-positions.md). An assumed or stale position never reduces a requirement.
- **BR-PT-06 — Blocks are evaluated first.** The account block check runs before every other check, so a blocked account never consumes a rate-limit allowance or reaches the routing partner at all.
- **BR-PT-07 — Limits are per account and operator-owned.** Default limits apply to every account; an operator may raise or lower an individual account's limits, and every such change is recorded with the operator, the previous value, the new value and the time.
- **BR-PT-08 — Authorisation covers quantity.** A depository authorisation is valid for a sale only if it covers the account, the instrument and at least the quantity being sold. A shortfall in covered quantity is a failed check, not a partial release.

**Feature-Specific Edge Cases:**

- Scenario: The platform's check passes but the order cannot be released to the exchange at all → Expected: The order is recorded as rejected with that reason. No buying power was ever consumed, because the platform holds nothing — which is the one respect in which this model is strictly safer than the reservation model it replaced.
- Scenario: The authority accepts an order the platform's check said was unaffordable → Expected: Cannot occur, because the platform does not release an order its own check rejected. This is the model's real cost, and it is stated plainly: a customer whose limit refreshed late may be refused a trade the market would have accepted. It is bounded by the limit staleness bound and measured by the divergence rate.
- Scenario: An amendment is requested while a fill for the same order is being applied → Expected: The requirement is recalculated against the post-fill quantity, so the customer is never assessed against quantity that has already executed.
- Scenario: The sellable quantity falls between the authorisation check and the order release → Expected: The order is rejected rather than released, because the authorisation covered a quantity the customer no longer has available.
- Scenario: An operator lowers an account's per-order value limit while an order composed under the old limit is being committed → Expected: The limit in force at commit applies; the customer is rejected with the new limit stated, and the order is not released.

## Edge Cases

- [ ] Two orders commit concurrently and together exceed available funds, though each alone would pass → Expected behavior: Both pass the platform's check, because the platform holds nothing and cannot serialise against a balance it does not own. Both are released, and the authority accepts one and rejects the other. The customer sees one order rejected for margin by the market. This is a deliberate consequence of the model chosen at iteration 3 and is the clearest case where the previous reservation model would have behaved better.
- [ ] An account is blocked between the block check and the order release → Expected behavior: The order that already passed its checks may complete, and the block takes effect for every subsequent order; the block is recorded with its effective time so the sequence is auditable.
- [ ] The day's price band is revised by the exchange mid-session → Expected behavior: Validation uses the band in force at commit; orders already working are not retrospectively invalidated by the platform.
- [ ] A rate limit window boundary is crossed while a burst of orders is being submitted → Expected behavior: Each order is evaluated against the window in force at its own submission, and the rejection message states when submission may resume.
- [ ] The authority's margin figure for an order differs materially from the platform's own calculation → Expected behavior: The authority's figure governs. The divergence is recorded, and a sustained pattern of it is treated as a defect in the platform's margin parameters rather than as noise.

## Scope

scope: fullstack

**This feature area:** MVP Scope — Phase 1 for REQ-100 through REQ-103; REQ-104 and REQ-105 are Phase 3, delivered with the operator console that configures them. REQ-106 is Should Have (Phase 2) and REQ-107 is Could Have (unscheduled).

Platform-wide phasing is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap).
