[← Back to PRD index](product-requirements.md)

---

# Order Lifecycle

Everything about placing, amending, withdrawing and following a regular equity cash order, from the moment a customer commits to an order until that order reaches a terminal state. Requirement IDs in this file are numbered `REQ-001`–`REQ-099`.

Advanced order families (after-market, cover, bracket) are a separate feature area — see [Advanced Order Types](product-requirements-advanced-orders.md). The checks that run before an order is released to the exchange are owned by [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md). Live delivery of status changes to the customer's screen is owned by [Realtime Updates & Degradation](product-requirements-realtime-updates.md).

## User Personas

This feature area serves the **Retail Self-Trader** as its primary persona, and the **Risk & Compliance Operator** as a read-only observer. Both personas are defined once in the index — see [User Personas](product-requirements.md#user-personas). They are not restated here.

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Retail Self-Trader | Primary actor. Places, amends, withdraws and monitors their own orders. | Certainty that an order was received exactly once, an unambiguous current status, and a plain-language reason whenever an order does not proceed. |
| Risk & Compliance Operator | Observer. Sees the same order records across all accounts. | A complete, immutable history of every order and every state change, with attribution. |

## User Flows

### Flow 1: Place a regular equity order

- **Persona:** Retail Self-Trader
- **Trigger:** The customer has decided to buy or sell a listed equity and commits the order.
- **Preconditions:** The customer is authenticated with an active trading account, has completed second-factor authentication for the current trading session, and the account is not blocked by risk operations.

**Main Flow (Happy Path)**

1. Customer selects an instrument and opens the order form → System presents the order form with the instrument's current traded price, the permitted order types for that instrument, and the permitted product types.
2. Customer enters side (buy or sell), quantity, product type (delivery or intraday), order type (market, limit, stop-loss limit or stop-loss market), price and trigger price where the order type requires them, and validity (day or immediate-or-cancel) → System validates each field against the instrument's trading parameters as the customer types, and shows the estimated order value and the estimated funds or margin required.
3. Customer commits the order → System runs the pre-trade checks defined in [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md), including the affordability check, and records the order as *submitted* with a customer-visible order reference before it leaves the platform.
4. System releases the order to the exchange → System records the order as *pending acknowledgement*.
5. Exchange acknowledges the order → System records the order as *open* and pushes the change to the customer's screen.
6. Customer sees the order in their order book with status *open*, the exchange-assigned order number, and the timestamp the exchange received it.

**Alternate Flows / Branches**

- **Branch A — market order:** No price is captured at step 2. At step 5 the exchange may return a price confirmation before the order is reported as open; the System records the confirmed price and shows it against the order.
- **Branch B — stop-loss order:** At step 5 the order is recorded as *trigger pending* rather than *open*. When the market reaches the trigger price the exchange reports the order as triggered; the System records it as *open* and pushes the change. Until triggered, the order is not working in the market and the order book states this in plain language.
- **Branch C — order fills immediately and fully:** Steps 5 and 6 are followed immediately by a fill report; the System records the order as *filled*, records the trade in the trade book with its exchange trade reference, price and time, and emits the fill for downstream position and holding updates.
- **Branch D — order fills partially:** The System records the filled quantity and the average traded price, keeps the order in an *open* state for the remaining quantity, and shows both figures separately. Each additional fill updates the filled quantity and recomputes the average traded price.
- **Branch E — immediate-or-cancel validity, no match:** The exchange cancels the unfilled portion immediately. The System records the order as *cancelled* with the reason "not matched within validity".
- **Branch F — customer retries a commit after a timeout:** The customer's client resubmits the same order reference. The System recognises the reference as already accepted and returns the existing order rather than creating a second order. See Business Rule BR-OL-01.

**Error / Exception Flows**

- **If a field fails validation at step 2** → System blocks the commit, marks the offending field, and states the specific violated rule (for example, "price must be a multiple of the tick size, 0.05") → Customer corrects the field and commits again.
- **If pre-trade checks fail at step 3** → System does not create the order and returns the specific failing check with a plain-language reason and, where applicable, the shortfall amount → Customer resolves the shortfall or amends the order.
- **If the platform cannot reach the exchange at step 4** → System holds the order in *submitted* state, does not silently drop it, retries release for a bounded period, and shows the customer that the order has not yet reached the exchange → If the bounded period elapses, the System records the order as *rejected* with the reason "could not be released to the exchange" and notifies the customer.
- **If the exchange or its risk system rejects the order at step 5** → System records the order as *rejected*, stores the rejection reason and the rejecting party verbatim, and pushes the rejection to the customer's screen with the reason shown in plain language. Where the rejecting party is the routing partner's risk system, the rejection is presented as a margin rejection by the market rather than as a platform fault. See `REQ-102`.
- **If a status update is received out of order or a second time** → System applies only updates that are newer than the order's current recorded update, discards the stale or duplicated update, and never regresses an order's state. See Business Rule BR-OL-03.

**Postconditions / Success State**

The order exists exactly once with a customer-visible reference and an exchange-assigned order number; its status reflects the most recent exchange report; every state change is recorded in an immutable history; and every fill has been emitted for downstream position and holding processing. No funds were held by the platform at any point, because the platform holds none.

**Related Edge Cases**

"Duplicate commit across two devices", "Order commit lands exactly at market close", "Fill report arrives before the acknowledgement" — see [Edge Cases](#edge-cases) below and [cross-cutting Edge Cases](product-requirements.md#edge-cases) in the index.

### Flow 2: Amend a working order

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to change the price, quantity, trigger price or validity of an order that has not reached a terminal state.
- **Preconditions:** The order is in *open* or *trigger pending* state, the instrument's exchange permits amendment of that attribute, and the market session permits amendment.

**Main Flow (Happy Path)**

1. Customer opens a working order from the order book and chooses to amend it → System presents the current values and indicates which attributes the exchange permits to be changed.
2. Customer changes one or more permitted attributes → System validates the new values against the same rules applied at placement and recalculates the funds or margin requirement.
3. Customer commits the amendment → System checks affordability of any increase in requirement, records an *amendment requested* entry in the order's history, and releases the amendment to the exchange.
4. Exchange acknowledges the amendment → System records the amended values as current, records the amendment in the order history with both the previous and new values, and pushes the change to the customer's screen.

**Alternate Flows / Branches**

- **Branch A — quantity reduced below the already-filled quantity:** System blocks the amendment before it is released, stating the filled quantity that cannot be withdrawn.
- **Branch B — order fills completely while the amendment is in flight:** The exchange rejects the amendment as no longer applicable. The System records the amendment as *rejected*, leaves the order as *filled*, and explains to the customer that the order had already completed.
- **Branch C — amendment increases the requirement:** The increase is checked for affordability before the amendment is released. If the check fails, the amendment is not released and the original order is left working on its existing terms.

**Error / Exception Flows**

- **If the exchange rejects the amendment** → System records the rejection with its reason, keeps the original order values as current, and shows the customer the reason → Customer may amend again or withdraw the order.
- **If the amendment cannot be released to the exchange** → System records the amendment as failed, leaves the original order working and unchanged, and tells the customer that the order still stands on its original terms.

**Postconditions / Success State**

Either the amended values are current and the order history shows the change with both old and new values, or the original order is intact and unchanged with a recorded and explained failed amendment. No intermediate state is ever presented as final.

**Related Edge Cases**

"Amendment and fill race", "Amendment during a market halt".

### Flow 3: Withdraw a working order

- **Persona:** Retail Self-Trader
- **Trigger:** The customer no longer wants an order that has not reached a terminal state.
- **Preconditions:** The order is in *open* or *trigger pending* state.

**Main Flow (Happy Path)**

1. Customer chooses to withdraw a working order → System asks for confirmation, showing the order's current filled and unfilled quantities.
2. Customer confirms → System records a *withdrawal requested* entry and releases the withdrawal to the exchange.
3. Exchange confirms the withdrawal → System records the order as *cancelled*, retains any completed fills as trades, and pushes the change to the customer's screen. The account's available limit is restored by the authority and reflected per `REQ-102`.

**Alternate Flows / Branches**

- **Branch A — order partially filled before withdrawal:** The filled quantity remains as executed trades and continues to affect positions and holdings; only the unfilled quantity is cancelled. The order book shows both plainly.
- **Branch B — order completes before the withdrawal reaches the exchange:** The exchange rejects the withdrawal. The System records the withdrawal as rejected, leaves the order *filled*, and explains that the order had already completed.

**Error / Exception Flows**

- **If the exchange rejects the withdrawal for any other reason** → System records the rejection and its reason, leaves the order working, and shows the customer the reason → Customer may retry the withdrawal.
- **If the withdrawal cannot be released to the exchange** → System leaves the order working, records the failure, and explicitly tells the customer the order has not been withdrawn, so the customer is never left believing an order is dead when it is still in the market.

**Postconditions / Success State**

The order is either cancelled, or still working with the customer correctly informed. The customer is never shown a withdrawal as successful unless the exchange confirmed it.

**Related Edge Cases**

"Withdrawal confirmed after a fill for the same quantity", "Withdrawal at end of session against day-order expiry".

### Flow 4: Review the order book and trade book

- **Persona:** Retail Self-Trader, Risk & Compliance Operator
- **Trigger:** The customer or operator wants to see what has happened to their orders.
- **Preconditions:** Authenticated session.

**Main Flow (Happy Path)**

1. Customer opens the order book → System lists every order for the current trading day with its side, instrument, quantity, filled quantity, price, average traded price, product type, validity, current status and last update time, most recent first. This is the order book's default ordering; the single exception to it is the pinning of linked orders whose protective leg is not in the market, defined in [Advanced Order Types](product-requirements-advanced-orders.md#functional-requirements) under `REQ-203`.
2. Customer opens a specific order → System shows its full history: every state change with its timestamp, the party responsible, and the reason where one applies.
3. Customer opens the trade book → System lists every executed trade for the day with its instrument, side, quantity, price, exchange trade reference and execution time.

**Alternate Flows / Branches**

- **Branch A — no activity for the day:** System shows an explicit empty state that distinguishes "you placed no orders today" from "we could not load your orders".
- **Branch B — historical period requested:** System serves orders and trades for a past date range within the retention window, clearly labelled as historical rather than live.
- **Branch C — operator viewing another account:** System shows the same records for the selected account and records that the operator viewed them. See [Risk Operations](product-requirements-risk-operations.md).

**Error / Exception Flows**

- **If the order records cannot be loaded** → System states that the order book is temporarily unavailable, does not present a partial list as if it were complete, and offers a retry → Customer retries.
- **If live updates are unavailable but stored records are readable** → System shows the stored records with an explicit "not live" indicator and the time they were last refreshed. See [Realtime Updates & Degradation](product-requirements-realtime-updates.md).

**Postconditions / Success State**

The customer has seen a complete and correctly-labelled view of their order and trade activity, or has been told clearly that the view is incomplete.

**Related Edge Cases**

"Order book read during a projection lag", "Trade book totals disagree with position quantity".

## Functional Requirements

### Must Have Features

#### Feature: Order Placement (REQ-001)

- **User Story:** As a Retail Self-Trader, I want to submit a buy or sell order for a listed equity, so that I can take or exit a position in the market.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a customer commits an order that passes all pre-trade checks, THE SYSTEM SHALL create exactly one order record with a customer-visible reference before releasing it to the exchange.`
- [ ] `WHEN a customer commits an order carrying an order reference that has already been accepted, THE SYSTEM SHALL return the existing order and SHALL NOT create a second order.`
- [ ] `IF any submitted field violates the instrument's trading parameters, THEN THE SYSTEM SHALL reject the commit, name the violated rule, and SHALL NOT release the order.`
- [ ] `WHEN the exchange acknowledges an order, THE SYSTEM SHALL record the exchange-assigned order number and the exchange receipt time against that order.`
- [ ] `THE SYSTEM SHALL support order types market, limit, stop-loss limit and stop-loss market, restricted per instrument to those the listing exchange accepts.`
- [ ] `THE SYSTEM SHALL support product types delivery and intraday, and validity day and immediate-or-cancel.`

#### Feature: Order Amendment (REQ-002)

- **User Story:** As a Retail Self-Trader, I want to change the price, quantity, trigger or validity of an order that has not completed, so that I can respond to the market without withdrawing and re-entering.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE an order is in open or trigger-pending state, THE SYSTEM SHALL permit amendment of those attributes the listing exchange allows to be amended.`
- [ ] `IF an amendment would reduce quantity below the quantity already filled, THEN THE SYSTEM SHALL reject the amendment before releasing it and SHALL state the filled quantity.`
- [ ] `IF an amendment increases the funds or margin requirement, THEN THE SYSTEM SHALL check the increase for affordability before releasing the amendment, and SHALL abandon the amendment if that check fails.`
- [ ] `WHEN an amendment is rejected, THE SYSTEM SHALL keep the order's previous values current and SHALL leave the original order working on its existing terms.`
- [ ] `WHEN an amendment succeeds, THE SYSTEM SHALL record both the previous and the new values in the order's history.`

#### Feature: Order Withdrawal (REQ-003)

- **User Story:** As a Retail Self-Trader, I want to withdraw an order that has not completed, so that I am not exposed to a trade I no longer want.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE an order is in open or trigger-pending state, THE SYSTEM SHALL permit the customer to request its withdrawal.`
- [ ] `WHEN the exchange confirms a withdrawal, THE SYSTEM SHALL cancel only the unfilled quantity and SHALL retain every completed fill as an executed trade.`
- [ ] `IF a withdrawal request fails or is rejected, THEN THE SYSTEM SHALL state explicitly that the order is still working and SHALL NOT present the order as cancelled.`

#### Feature: Order State & History (REQ-004)

- **User Story:** As a Retail Self-Trader, I want an unambiguous current status and a complete history for every order, so that I always know what my order did and why.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL represent every order in exactly one of these states: submitted, pending acknowledgement, open, trigger pending, partially filled, filled, cancelled, rejected, expired.`
- [ ] `WHEN a status update is received whose sequence is not newer than the order's current recorded sequence, THE SYSTEM SHALL discard it and SHALL NOT change the order's state.`
- [ ] `WHEN an order reaches a terminal state, THE SYSTEM SHALL NOT permit any further transition out of it.`
- [ ] `THE SYSTEM SHALL record every state change with its timestamp, the responsible party, and the reason where one applies, in a record that cannot be altered or deleted after it is written.`
- [ ] `WHEN an order is rejected, THE SYSTEM SHALL store the rejection reason and the rejecting party as received, and SHALL present the customer a plain-language rendering of that reason.`

#### Feature: Order Book & Trade Book (REQ-005)

- **User Story:** As a Retail Self-Trader, I want to see all my orders and executed trades for the day, so that I can confirm what happened without contacting support.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present every order for the current trading day with side, instrument, ordered quantity, filled quantity, price, average traded price, product, validity, status and last update time.`
- [ ] `THE SYSTEM SHALL present every executed trade with instrument, side, quantity, traded price, exchange trade reference and execution time.`
- [ ] `IF stored order records cannot be read, THEN THE SYSTEM SHALL state that the view is unavailable and SHALL NOT present a partial list as complete.`
- [ ] `WHERE live updates are unavailable, THE SYSTEM SHALL show stored records with an explicit indication that they are not live and the time they were last refreshed.`

### Should Have Features

#### Feature: Historical Order & Trade Search (REQ-006)

- **User Story:** As a Retail Self-Trader, I want to look up orders and trades from past dates, so that I can reconcile my own records without raising a request.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE a customer requests a past date range within the retention window, THE SYSTEM SHALL return the orders and trades for that range labelled as historical.`
- [ ] `IF a requested range falls outside the retention window, THEN THE SYSTEM SHALL state the window rather than returning an empty result.`

### Could Have Features

#### Feature: Repeat an Earlier Order (REQ-007)

- **User Story:** As a Retail Self-Trader, I want to start a new order pre-filled from a previous one, so that I can re-enter a familiar trade quickly.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE a customer chooses to repeat a past order, THE SYSTEM SHALL open a new order form pre-filled with that order's attributes and SHALL re-run every validation and pre-trade check as though it were a fresh order.`

### Won't Have (This Phase)

Basket and multi-leg orders, spread orders, auction orders, and orders in segments other than equity cash. See [Out of Scope](product-requirements.md#out-of-scope) for the rationale.

## Non-Functional Requirements

- **Performance:** The platform's own services consume no more than 3 ms at the 99th percentile on the order write path, measured from the edge receiving the commit to the order being handed to the routing partner, and excluding time spent inside the routing partner or on the customer's network. This is the binding engineering target, set at iteration 3 in place of the previous customer-perceived figure of 500 ms. Basis: the reference architecture's stated budget, adopted as normative.
- **Performance:** No stage of the order write path makes a synchronous call to an external system, because the 3 ms budget above cannot accommodate one. Any check requiring external data is served from continuously-refreshed local state. Basis: follows directly from the budget above.
- **Performance:** A status change reported by the exchange is reflected in the customer's order book within 1 second at the 99th percentile. Basis: matches the persona's stated expectation that an order confirmation feels immediate rather than polled.
- **Reliability/Availability:** The order write path is available 99.95% of market hours per month. Basis: an unavailable write path during market hours means a customer cannot exit a position, which carries direct financial loss; this is a stricter bar than the platform-wide target in the index.
- **Reliability:** No committed order is lost. Every commit that returned an order reference to the customer is either released to the exchange or recorded as rejected with a stated reason within a release retry window of 30 seconds. Basis: `[PROPOSED: pending eng confirmation]`.
- **Security & Privacy (outcomes only):** A customer can see and act on only their own orders. An operator can see orders across accounts but cannot place, amend or withdraw an order on a customer's behalf in this phase.
- **Compliance:** Every order and every state change is retained and remains readable for the full regulatory record-keeping period, and cannot be altered or deleted within it. See [Compliance NFRs](product-requirements.md#non-functional-requirements).

## Detailed Feature Specification

### Feature: Order State & History (REQ-004)

**Description:** Every order carries a single current state, a monotonically increasing update sequence, and an append-only history. The customer sees the current state; the operator and the auditor see the history. The correctness of this section is what makes every other statement in the platform trustworthy: a position, a holding, and a customer's understanding of their own exposure are all derived from it.

**Business Rules:**

- **BR-OL-01 — Exactly-once placement.** An order commit carries a customer-supplied reference that is unique within the account for the trading day. The first commit for a reference creates the order. Any subsequent commit for the same reference returns the existing order unchanged. A commit that fails validation does not consume its reference.
- **BR-OL-02 — Check before release; the authority decides.** Owned by [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md#detailed-feature-specification) as `BR-PT-01`. Stated there, not here. This rule was rewritten at iteration 3 when reserve-before-release proved unimplementable — which is exactly why it is stated in one place only. Had it been duplicated here, one of the two copies would now be wrong.
- **BR-OL-03 — Monotonic state.** Each update reported for an order carries a sequence that increases with each update to that order. An update whose sequence is not greater than the order's current recorded sequence is discarded without effect. State never moves backwards, and a terminal state is never left.
- **BR-OL-04 — Terminal states.** Filled, cancelled, rejected and expired are terminal. Reaching a terminal state ends the order's claim on the account's available limit; that limit is restored by the authority and reflected per `REQ-102`, not adjusted by the platform.
- **BR-OL-05 — Fill accumulation.** Filled quantity only increases. Average traded price is recomputed as the quantity-weighted average of all fills received for the order, and is derived only from fills, never from the order's requested price.
- **BR-OL-06 — Exact price handling.** Prices and quantities are held and compared exactly, with no rounding introduced anywhere between customer entry, exchange release, fill recording and display. A displayed price always equals the price acted on.
- **BR-OL-07 — Day-order expiry.** An order with day validity that is still working at the close of its session is recorded as expired on the same trading day, and never carried into the next.
- **BR-OL-08 — Rejection attribution.** A rejection is recorded with the reason and the rejecting party exactly as received, and separately with a plain-language rendering for the customer. The received text is never overwritten by the rendering.

**Feature-Specific Edge Cases:**

- Scenario: A fill report arrives before the acknowledgement for the same order → Expected: The order is recorded as acknowledged and filled, ordered by the reported sequence, and the customer never sees a fill against an order shown as not yet accepted.
- Scenario: The same fill is reported twice with the same exchange trade reference → Expected: The trade is recorded once; filled quantity and average price are unaffected by the repeat.
- Scenario: A status update arrives for an order the platform has no record of → Expected: The update is retained for investigation and surfaced to risk operations as a break; it is never discarded silently and never creates a customer-visible order.
- Scenario: Two commits for the same reference arrive concurrently from two devices → Expected: Exactly one order is created; both requests receive the same order reference and the same status.
- Scenario: An order is acknowledged by the exchange but the acknowledgement never reaches the platform → Expected: The order remains in pending acknowledgement, is surfaced to risk operations as a break at end of session, and is reconciled against the exchange record before the customer's day is closed. See [Holdings & Settlement](product-requirements-holdings.md) for the reconciliation obligation.

## Edge Cases

- [ ] Order commit lands in the same instant as the market session closing → Expected behavior: The order is either accepted and released, or rejected with the reason "market closed"; it is never accepted, held, and silently expired without a recorded reason.
- [ ] A withdrawal is confirmed by the exchange for a quantity that has just filled → Expected behavior: The fill stands, the cancellation applies only to the remaining quantity, and the customer's order book shows both without contradiction.
- [ ] The order book is read while the stored view lags the latest reported state → Expected behavior: The view states the time it is current as of; it never presents a stale state as live.
- [ ] The instrument is suspended by the exchange between order entry and release → Expected behavior: The order is rejected with the reason "instrument suspended" and never reaches the market.
- [ ] A customer holds an order across a trading holiday → Expected behavior: Day orders do not survive the session; the customer is shown the expiry and the reason, and no order is carried forward implicitly.

## Scope

scope: fullstack

**This feature area:** MVP Scope — Phase 1, with the exception of REQ-006 (Should Have, Phase 2) and REQ-007 (Could Have, unscheduled).

Phasing for the platform as a whole is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap). Features excluded from this delivery entirely are listed in [Out of Scope](product-requirements.md#out-of-scope).
