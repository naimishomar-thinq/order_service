[← Back to PRD index](product-requirements.md)

---

# Advanced Order Types

The three order families that behave differently from a plain equity order because they are either time-shifted or multi-legged: after-market orders, cover orders and bracket orders. Requirement IDs in this file are numbered `REQ-200`–`REQ-299`.

Everything these orders share with a plain order — validation, affordability checking, state, history, order book presentation — is owned by [Order Lifecycle](product-requirements-order-lifecycle.md) and [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md) and is not restated here. This file owns only what is different.

## User Personas

Served by the **Retail Self-Trader**. The **Risk & Compliance Operator** has a specific stake because a multi-leg order carries an obligation the platform must be able to unwind. Both are defined once in the index — see [User Personas](product-requirements.md#user-personas).

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Retail Self-Trader | Places after-market orders outside trading hours and uses cover and bracket orders to define an exit at the moment of entry. | Certainty about when a queued order will actually reach the market, and confidence that a protective leg is genuinely working rather than merely promised. |
| Risk & Compliance Operator | Accountable for exposure created by a multi-leg order whose protective leg has failed. | Visibility of every multi-leg order whose protective leg is not confirmed working, and a means to act on it. |

## User Flows

### Flow 1: Place and release an after-market order

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to place an order while the market is closed.
- **Preconditions:** The customer is authenticated; the current time falls inside the platform's after-market acceptance window for the instrument's exchange.

**Main Flow (Happy Path)**

1. Customer composes an order while the market is closed → System indicates the market is closed and that the order will be queued for the next session's open, and states the expected release time.
2. Customer commits the order → System runs every validation that does not depend on live market data, records the order as *queued for market open*, and shows it in the order book under that status. Affordability is not assessed at this point, because the account's limit at the next open cannot be known while the market is closed.
3. Market opens → System releases the queued order to the exchange, re-running the checks that depend on live market data immediately before release.
4. Exchange acknowledges the order → System records the order as *open* and pushes the change; from this point the order behaves exactly as a regular order.

**Alternate Flows / Branches**

- **Branch A — customer amends a queued order:** The customer may amend a queued order at any time before release. The amendment updates the queued order in place and does not create a second order.
- **Branch B — customer withdraws a queued order:** The order is cancelled before it ever reaches the exchange. No exchange interaction takes place.
- **Branch C — commit lands after the acceptance window:** The System states the window has closed and declines to queue the order, rather than accepting it for an indeterminate release.

**Error / Exception Flows**

- **If a check that depends on live market data or on the account's limit fails at release** (for example the price now falls outside the day's price band, or the account can no longer afford the order) → System does not release the order, records it as rejected with that specific reason, and notifies the customer → Customer places a fresh order.
- **If the exchange rejects the released order** → System records the rejection with its reason exactly as for a regular order, and makes clear in the order book that this was a queued order that has now been rejected, not one still waiting.
- **If the instrument is suspended before the market opens** → System does not release the order and rejects it with the reason "instrument suspended".
- **If release cannot be attempted at market open** → System retries within a bounded window and, failing that, rejects the order with a stated reason rather than leaving it queued into the session.

**Postconditions / Success State**

Every queued order is, by the end of the opening window, either working in the market or rejected with a recorded reason. No order stays queued into a live session.

**Related Edge Cases**

"Queued order for an instrument that stops trading overnight", "Corporate action between queueing and release".

### Flow 2: Place a cover order

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to enter an intraday position with a compulsory stop-loss defined at entry.
- **Preconditions:** The market session accepts cover orders for the instrument.

**Main Flow (Happy Path)**

1. Customer chooses a cover order and enters the entry order details plus the stop-loss trigger price → System validates the stop-loss trigger against the permitted range for the entry price and side, and shows the maximum loss the stop implies.
2. Customer commits → System checks affordability of the covered exposure and submits the entry **carrying its stop-loss price**, as a single order.
3. Order is accepted → System shows the customer one cover order with its entry and protective leg, each leg's status reported by the market rather than asserted by the platform.
4. Entry fills → The protective leg is already in place, because it was created when the order was accepted. The System reflects the reported leg status.
5. Either the stop-loss triggers and fills, or the customer exits the cover order → System reflects the outcome and records the cover order as complete.

**Alternate Flows / Branches**

- **Branch A — entry fills partially:** The protective leg tracks the executed quantity. This is handled where the order is executed, not by the platform, so there is no interval in which a partially-filled entry is unprotected.
- **Branch B — customer exits early:** The customer exits the whole cover order in one action. The System exits the order as a unit and never attempts to withdraw a leg individually.
- **Branch C — customer moves the stop:** The customer may amend the stop-loss trigger within the permitted range while the position is open; the entry is unaffected.
- **Branch D — entry order is never filled:** The customer withdraws the cover order; nothing was executed and nothing needs unwinding.

**Error / Exception Flows**

- **If the market reports that the protective leg is no longer working while the position is open** → System marks the position unprotected, tells the customer explicitly that their stop is not in the market, raises it to risk operations, and offers to re-place the protective leg → Operator or customer acts.
- **If the stop-loss trigger is outside the permitted range** → System rejects the order at commit stating the permitted range, and submits nothing.
- **If the position remains open at the end of the session** → System squares it off in line with the intraday square-off obligation, and records the square-off as the cause of closure. See [Risk Operations](product-requirements-risk-operations.md).

**Postconditions / Success State**

A cover order is never accepted without a stop-loss price, so a filled entry always has a protective leg unless the market reports otherwise — and where it does, both the customer and risk operations have been told.

**Related Edge Cases**

"Stop-loss leg rejected by the exchange", "Entry and stop fill in the same instant".

### Flow 3: Place a bracket order

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to enter an intraday position with both a target and a stop-loss defined at entry.
- **Preconditions:** The market session accepts bracket orders for the instrument.

**Main Flow (Happy Path)**

1. Customer enters the entry order plus a target price and a stop-loss trigger → System validates both against the permitted ranges and shows the implied maximum gain and maximum loss.
2. Customer commits → System checks affordability and submits the entry **carrying both its target price and its stop-loss price**, as a single order.
3. Order is accepted → System shows one bracket order with three legs, each leg's status reported by the market.
4. One protective leg executes → The other is cancelled where the order is executed. The System reflects that outcome and records the bracket order complete.

**Alternate Flows / Branches**

- **Branch A — trailing stop requested:** Where the customer enabled a trailing stop, the stop-loss trigger moves as the market moves in the customer's favour, by the trailing step the customer set, and never against the customer.
- **Branch B — customer amends target or stop:** Either protective price may be amended within its permitted range while the position is open; the other and the position are unaffected.
- **Branch C — customer exits early:** The System exits the bracket order as a unit and never withdraws legs individually.

**Error / Exception Flows**

- **If the market reports a state in which both protective legs appear to have executed** → System raises it to risk operations as a possible reversed position and warns the customer, because a second executed leg opens a position rather than closing one. The System does not attempt a corrective cancellation of its own.
- **If the market reports a protective leg is not working while the position is open** → System raises the order as unprotected exactly as for a cover order, naming which leg, and offers to re-place it.
- **If the target and stop would cross** → System rejects the order at commit stating that the target and stop-loss must lie on opposite sides of the entry price, and submits nothing.

**Postconditions / Success State**

Exactly one of the two protective legs executes and the other is cancelled. Where the customer is left with an unintended reversed position, they and risk operations have both been told.

**Related Edge Cases**

"Both protective legs report fills", "Trailing stop update races a fill".

## Functional Requirements

### Must Have Features

#### Feature: After-Market Orders (REQ-200)

- **User Story:** As a Retail Self-Trader, I want to place an order when the market is closed, so that I can act on an overnight decision without being at my desk at the open.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE the market is closed and the after-market acceptance window is open, THE SYSTEM SHALL accept an order and record it as queued for market open.`
- [ ] `THE SYSTEM SHALL state to the customer that a queued order's affordability is assessed at release rather than at commit, so that a queued order is never understood as already funded.`
- [ ] `THE SYSTEM SHALL state, at the point of commit, the session at which a queued order is expected to be released.`
- [ ] `WHEN the market opens, THE SYSTEM SHALL re-run every check that depends on live market data immediately before releasing a queued order.`
- [ ] `IF a check fails at release, THEN THE SYSTEM SHALL reject the order with that specific reason and notify the customer.`
- [ ] `WHILE an order is queued, THE SYSTEM SHALL permit the customer to amend it in place or withdraw it without any exchange interaction.`
- [ ] `THE SYSTEM SHALL leave no order in a queued state once the opening window has passed.`

#### Feature: Cover Orders (REQ-201)

- **User Story:** As a Retail Self-Trader, I want to enter an intraday position with a compulsory stop-loss attached, so that my downside is defined before I am exposed.

##### Acceptance Criteria (EARS Format)

> **Requirement changed at iteration 17.** This feature previously specified that the platform arm the stop-loss leg after the entry filled, amend it as fills accumulated, and cancel it on closure. Investigation at Stage 5a against the order routing partner's specification established that this is not how cover orders work: the protective price is supplied **on the entry order itself** and the partner creates and manages the leg. There is no leg the platform can address — the partner's exit and regenerate calls take only the parent order number. The previous criteria were therefore unimplementable, and the change was authorised explicitly rather than reinterpreted. The revision **reduces** customer risk: the protective leg exists from placement, so the window in which a filled entry had no protection is eliminated rather than minimised.

- [ ] `WHEN a customer places a cover order, THE SYSTEM SHALL submit the entry and its stop-loss price as a single order, and SHALL NOT submit it unless a valid stop-loss trigger is supplied.`
- [ ] `THE SYSTEM SHALL validate the stop-loss trigger against the permitted range for the entry price and side, and SHALL reject the order stating that range if it falls outside.`
- [ ] `THE SYSTEM SHALL present the cover order to the customer as one order with its entry and protective leg shown separately, deriving each leg's status from what the routing partner reports rather than from the platform's own actions.`
- [ ] `IF the routing partner reports that the protective leg is not working while the position is open, THEN THE SYSTEM SHALL mark the position unprotected, notify the customer explicitly, and raise it to risk operations.`
- [ ] `WHEN a customer exits a cover order, THE SYSTEM SHALL exit the order as a whole and SHALL NOT attempt to withdraw individual legs.`
- [ ] `WHILE a cover order position is open, THE SYSTEM SHALL permit the customer to amend the stop-loss trigger within its permitted range.`

#### Feature: Bracket Orders (REQ-202)

- **User Story:** As a Retail Self-Trader, I want to set my target and my stop at the same time as my entry, so that the trade manages itself once I have placed it.

##### Acceptance Criteria (EARS Format)

> **Requirement changed at iteration 17**, for the same reason as `REQ-201`. The routing partner requires both the target and the stop-loss price on the entry order and performs the one-cancels-the-other itself. The platform never releases, amends or withdraws an individual leg, so the criteria that specified it have been replaced.

- [ ] `WHEN a customer places a bracket order, THE SYSTEM SHALL submit the entry, target price and stop-loss price as a single order.`
- [ ] `IF the target and the stop-loss do not lie on opposite sides of the entry price, THEN THE SYSTEM SHALL reject the order stating that requirement.`
- [ ] `THE SYSTEM SHALL present the bracket order as one order with all three legs shown separately, deriving each leg's status from what the routing partner reports.`
- [ ] `WHEN the routing partner reports that one protective leg has executed and the other has been cancelled, THE SYSTEM SHALL reflect that outcome and SHALL NOT attempt any cancellation of its own.`
- [ ] `IF the routing partner reports a state in which both protective legs appear to have executed, THEN THE SYSTEM SHALL warn the customer of a possible reversed position and SHALL raise it to risk operations.`
- [ ] `WHERE a trailing stop is enabled, THE SYSTEM SHALL move the stop-loss trigger only in the customer's favour and only by the configured step.`

#### Feature: Linked Order Presentation (REQ-203)

- **User Story:** As a Retail Self-Trader, I want a multi-leg order shown as one thing with its parts, so that I can tell at a glance whether my protection is actually in the market.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present a cover or bracket order as a single entry in the order book with each leg's own status shown beneath it.`
- [ ] `THE SYSTEM SHALL state plainly, for each protective leg, whether it is pending entry, working in the market, or not in the market.`
- [ ] `WHILE any protective leg is marked not in the market, THE SYSTEM SHALL show that state on the order book entry itself, without the customer scrolling and without opening a detail view, and SHALL convey it by more than colour alone.`
- [ ] `WHILE any protective leg is marked not in the market, THE SYSTEM SHALL pin that linked order above the order book's default ordering, and SHALL apply the default ordering within the pinned group and within the unpinned group separately.`

Pinning is a stated exception to the order book's default most-recent-first ordering, which is defined once in [Order Lifecycle](product-requirements-order-lifecycle.md#flow-4-review-the-order-book-and-trade-book) as part of `REQ-005`. It is the only exception to that default in this document set.
- [ ] `THE SYSTEM SHALL permit the customer to exit an entire linked order in one action.`

### Should Have Features

#### Feature: After-Market Order Status Visibility (REQ-204)

- **User Story:** As a Retail Self-Trader, I want to see clearly which of my orders are still waiting for the open, so that I do not assume they are already working.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL group queued orders separately from working orders in the order book, labelled with the session they await.`
- [ ] `WHEN a queued order is released, THE SYSTEM SHALL notify the customer of the outcome without requiring them to be looking at the screen.`

### Could Have Features

#### Feature: Re-arm a Failed Protective Leg (REQ-205)

- **User Story:** As a Retail Self-Trader, I want to re-place a protective leg that failed, so that I can restore my protection without unwinding the whole position.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE a protective leg is marked not in the market, THE SYSTEM SHALL offer the customer a single action to re-place that leg against the current open quantity.`
- [ ] `WHEN a protective leg is re-placed, THE SYSTEM SHALL link it to the original order rather than creating an unrelated order.`

### Won't Have (This Phase)

Multi-leg spread and two-, three- and four-legged exchange strategy orders, and after-market orders in segments other than equity cash. See [Out of Scope](product-requirements.md#out-of-scope).

## Non-Functional Requirements

- **Reliability:** Where the routing partner reports a protective leg is not working while a position is open, the platform surfaces that within 5 seconds of receiving the report. Basis: the platform no longer arms the leg and therefore has no arming latency to target — what it owns is the speed of reporting the partner's state honestly. Replaces the 2-second arming target stated before iteration 17, which measured an action the platform does not perform.
- **Performance:** Every queued after-market order for a session is released within 60 seconds of that session opening. Basis: derived from the peak assumption in the index of 3,000–5,000 orders per second at open, against a queued volume expected to be a small fraction of a day's orders; `[PROPOSED: pending eng confirmation]`.
- **Reliability:** No linked order is ever left with a filled entry and no protective leg, unreported. Every such case is surfaced to both the customer and risk operations within 30 seconds. Basis: `[PROPOSED: pending eng confirmation]`.
- **Reliability:** A queued after-market order survives platform restarts between its acceptance and its release. Basis: the order is held across a period of hours during which routine maintenance is expected to occur.
- **Usability:** A customer can determine whether their protection is in the market without opening the order's detail view. Basis: the persona's core reason for using these order types is protection, so its status must not be a secondary detail.
- **Compliance:** Every leg of a linked order is retained as an individual order record with its own full history, in addition to the link between them. See [Compliance NFRs](product-requirements.md#non-functional-requirements).

## Detailed Feature Specification

### Feature: Cover Orders (REQ-201) and Bracket Orders (REQ-202)

**Description:** A cover or bracket order is a promise the platform makes on the customer's behalf: that an exit will be working in the market from the moment the entry executes. The value of the feature is entirely in that promise being kept, so the rules below are written around the failure cases rather than the happy path.

**Business Rules:**

- **BR-AO-01 — One linked order, many legs.** A cover or bracket order is a single customer-facing order containing an entry leg and one or two protective legs. Each leg is an order record in its own right with its own history; the link between them is recorded and never inferred.
- **BR-AO-02 — Protective prices are supplied at placement, not after.** The stop-loss price, and the target price for a bracket order, are submitted on the entry order. The platform never creates, amends or withdraws a protective leg; the routing partner does, and the platform reports what it is told.
- **BR-AO-03 — Exactly one protective leg may execute, and the partner enforces it.** The one-cancels-the-other is performed by the routing partner. The platform never issues the cancellation and never races it; a report showing both legs executed is an incident to be raised, not a condition to be resolved by the platform.
- **BR-AO-04 — Unprotected is a reported state, never a silent one.** Where the routing partner reports that a protective leg is not working, the condition is announced to the customer and raised to risk operations. It is never left to be discovered from the order book.
- **BR-AO-05 — Stops move one way only.** A trailing stop moves only in the customer's favour. No automatic mechanism ever widens a customer's loss.
- **BR-AO-06 — Intraday only.** Cover and bracket orders exist only within the trading day and are subject to the intraday square-off obligation; they are never carried to the next session.
- **BR-AO-07 — Assess the covered exposure, not the gross value.** The affordability check for a cover or bracket order is calculated on the exposure the stop-loss defines, not on the gross order value, because the stop bounds the loss the account can incur. The authority applies its own margin on the same basis; where it does not, its figure governs and the divergence is recorded per `BR-PT-03`.
- **BR-AO-08 — Queue-time and release-time checks are different sets.** An after-market order is validated at commit against everything knowable while the market is closed, and again at release against everything that depends on the live market. Passing the first set is never treated as having passed the second.

**Feature-Specific Edge Cases:**

- Scenario: The entry leg fills in several parts across several seconds → Expected: The protective leg tracks the executed quantity throughout, and at no point covers more than has actually executed. Because the protective price is supplied at placement rather than applied by the platform on each fill, there is no interval in which a partially-filled entry is unprotected — the failure this scenario was originally written to guard against cannot occur.
- Scenario: Both protective legs report fills for the same position → Expected: The condition is raised to risk operations immediately as a reversed position, the customer is warned, and the resulting net position is shown accurately rather than being hidden by the linked-order view.
- Scenario: An after-market order is queued for an instrument that is suspended before the next open → Expected: The order is rejected at release with the suspension as its reason; it is never released to the exchange.
- Scenario: A corporate action changes the instrument's price basis between queueing and release → Expected: The release-time price band check fails the order rather than releasing it at a price that no longer means what the customer intended.
- Scenario: The customer exits a cover order at the same moment the stop triggers → Expected: One of the two closing actions takes effect and the other is withdrawn; the customer's position is closed exactly once and never reversed.

## Edge Cases

- [ ] The after-market acceptance window and the live session overlap for different exchanges → Expected behavior: Each order is queued or released according to its own instrument's exchange session, and the order book states which applies.
- [ ] A customer withdraws funds overnight, leaving a queued after-market order unaffordable at the open → Expected behavior: The affordability check runs at release and rejects the order with the shortfall stated. Where the shortfall is detectable before the open, it is surfaced to the customer then rather than waiting for the release to fail.
- [ ] A cover order's stop-loss leg is filled by the exchange but the fill report is delayed past the session close → Expected behavior: The square-off process finds no open position to close, and the delayed fill is applied to the same order rather than creating a duplicate closing trade.
- [ ] A customer places a bracket order and then places a separate opposite order in the same instrument → Expected behavior: The two are treated as independent orders; the bracket's protective legs continue to cover only the bracket's own executed quantity.
- [ ] The platform restarts between a queued order's acceptance and its release → Expected behavior: The queued order is released as scheduled with no duplicate and no loss.

## Scope

scope: fullstack

**This feature area:** Future Scope — Phase 3 in full. REQ-200 through REQ-203 are Must Have within that phase; REQ-204 is Should Have and REQ-205 is Could Have.

Platform-wide phasing is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap).
