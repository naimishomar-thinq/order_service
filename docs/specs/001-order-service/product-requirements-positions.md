[← Back to PRD index](product-requirements.md)

---

# Positions & Intraday P&L

The customer's live exposure for the current trading day: net quantity per instrument and product, average entry price, realised and unrealised profit and loss, and the actions a customer can take against a position — exiting it and converting it between product types. Requirement IDs in this file are numbered `REQ-300`–`REQ-399`.

A position is derived entirely from executed trades emitted by [Order Lifecycle](product-requirements-order-lifecycle.md). Settled stock held beyond the trading day is a different concept and is owned by [Holdings & Settlement](product-requirements-holdings.md). Forced square-off initiated by the platform rather than the customer is owned by [Risk Operations](product-requirements-risk-operations.md).

## User Personas

Served by the **Retail Self-Trader** as the owner of the position, and the **Risk & Compliance Operator** who monitors exposure across accounts. Both are defined once in the index — see [User Personas](product-requirements.md#user-personas).

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Retail Self-Trader | Owns the position. Reads it constantly during the trading day and acts on it. | A number they can trust well enough to make a decision on within seconds, and an unambiguous statement when that number is not current. |
| Risk & Compliance Operator | Monitors aggregate and per-account exposure, and is accountable for intraday square-off. | Positions that reconcile exactly to the trades that produced them, and early sight of accounts whose losses are approaching their cover. |

## User Flows

### Flow 1: View live positions during the trading day

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to know their current exposure and how it is performing.
- **Preconditions:** Authenticated session; the customer has executed at least one trade today or carries an open intraday position.

**Main Flow (Happy Path)**

1. Customer opens the positions view → System lists each open position with its instrument, product type, net quantity, side, average entry price, last traded price, unrealised profit or loss, and realised profit or loss for the day.
2. System keeps the last traded price and the unrealised figures updating as the market moves, without the customer refreshing.
3. Customer sees a day total combining realised and unrealised profit and loss across all positions.
4. Customer opens a position → System shows the trades that produced it, in order, with quantity and price.

**Alternate Flows / Branches**

- **Branch A — position fully closed during the day:** The position remains visible with a net quantity of zero and its realised profit or loss for the day, so the customer can see what they did rather than having it disappear.
- **Branch B — same instrument held under two product types:** Each product is shown as its own position and never merged, because their treatment at end of day differs.
- **Branch C — no positions:** System shows an explicit empty state distinguishing "you have no open positions" from "we could not load your positions".

**Error / Exception Flows**

- **If live prices are unavailable** → System shows quantities and average prices, marks the unrealised figures as unavailable rather than showing a stale number as current, and states when prices were last received → Customer waits or acts on quantity alone.
- **If the position records cannot be read** → System states the view is unavailable and does not present a partial list as complete.
- **If the position view is behind the trade book** → System states the time the view is current as of, so the customer can see the lag rather than infer it.

**Postconditions / Success State**

The customer has a correctly-labelled view of their exposure, in which every displayed number is either current or explicitly marked as not current.

**Related Edge Cases**

"Fill applied while the customer is reading the view", "Price feed gap mid-session".

### Flow 2: Exit a position

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to close an open position.
- **Preconditions:** The position has non-zero net quantity and the market session accepts orders for the instrument.

**Main Flow (Happy Path)**

1. Customer chooses to exit a position → System composes a closing order for the full net quantity on the opposite side, with the same product type, and presents it for confirmation.
2. Customer confirms → System submits the closing order through the ordinary order path, including every pre-trade check.
3. Closing order fills → System reduces the net quantity to zero and moves the whole result into realised profit or loss. The account's available limit is restored by the authority and reflected per `REQ-102`.

**Alternate Flows / Branches**

- **Branch A — partial exit:** The customer reduces the quantity before confirming; the position is reduced rather than closed, and the realised profit or loss reflects only the exited quantity.
- **Branch B — closing order reduces the requirement:** The netting rule in [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md) applies, so a closing order is not blocked by the funds needed to open a new position.
- **Branch C — position already closed by a working order:** The System detects the net quantity is zero at confirmation and declines to place a closing order that would open a new opposite position.

**Error / Exception Flows**

- **If the closing order is rejected** → System leaves the position open, shows the rejection reason, and states plainly that the position is still open → Customer retries or exits differently.
- **If the closing order only partially fills** → System reduces the position by the filled quantity and leaves the remainder both open and visible, with the working order linked to it.
- **If the market session has closed** → System declines to compose a closing order and states when the position will be squared off if it is an intraday position.

**Postconditions / Success State**

The position reflects exactly the trades that have executed. A customer is never shown a position as closed on the strength of an order that has not filled.

**Related Edge Cases**

"Exit order fills against the customer's own opposite order", "Exit requested during a square-off".

### Flow 3: Convert a position between product types

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants an intraday position to become a delivery position, or the reverse.
- **Preconditions:** The position is open, the conversion is permitted for the instrument, and the conversion window for the session is open.

**Main Flow (Happy Path)**

1. Customer chooses to convert a position and enters the quantity to convert → System shows the funds or margin consequence of the conversion, in both directions, before the customer commits.
2. Customer confirms → System evaluates the resulting requirement and checks any increase for affordability.
3. Conversion succeeds → System shows the converted quantity under the new product type and the remainder, if any, under the original, and records the conversion with its time and quantity.

**Alternate Flows / Branches**

- **Branch A — partial conversion:** Only the stated quantity converts; the position splits into two positions under two product types, both visible.
- **Branch B — conversion to delivery:** The increase in requirement is checked for affordability before the conversion is applied, and the conversion is abandoned if that check fails.
- **Branch C — conversion to intraday:** The freed requirement is released only once the conversion is confirmed, never in anticipation.

**Error / Exception Flows**

- **If the funds required for the conversion are not available** → System declines the conversion, states the shortfall, and leaves the position under its original product type unchanged.
- **If the conversion window has closed** → System declines the conversion and states the window, rather than accepting a request it cannot honour.
- **If the conversion fails after the requirement was adjusted** → System restores the original requirement and states that the position is unchanged.

**Postconditions / Success State**

The position's product type, quantity and margin requirement are mutually consistent, and any failure leaves the position exactly as it was.

**Related Edge Cases**

"Conversion requested while a closing order is working", "Conversion of a quantity larger than the position".

## Functional Requirements

### Must Have Features

#### Feature: Live Position Calculation (REQ-300)

- **User Story:** As a Retail Self-Trader, I want my open exposure calculated from my executed trades, so that what I see matches what I actually did.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a trade is executed, THE SYSTEM SHALL update the net quantity and average entry price of the corresponding position for that instrument and product type.`
- [ ] `THE SYSTEM SHALL derive every position solely from executed trades, and SHALL NOT derive any position from orders that have not filled.`
- [ ] `THE SYSTEM SHALL maintain positions separately per product type for the same instrument, and SHALL NOT merge them.`
- [ ] `WHEN a trade reduces or reverses a position, THE SYSTEM SHALL move the closed quantity's result into realised profit or loss for the day.`
- [ ] `THE SYSTEM SHALL apply each executed trade to a position exactly once, however many times that trade is reported.`

#### Feature: Unrealised & Realised P&L (REQ-301)

- **User Story:** As a Retail Self-Trader, I want to see what my open positions are worth right now and what I have already made or lost today, so that I can decide whether to act.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL show, for each open position, its unrealised profit or loss against the instrument's latest traded price.`
- [ ] `THE SYSTEM SHALL show, for each position, the realised profit or loss arising from quantity closed during the current trading day.`
- [ ] `THE SYSTEM SHALL show a combined realised and unrealised total across all of the customer's positions.`
- [ ] `IF the latest traded price is unavailable or stale beyond the price staleness limit, THEN THE SYSTEM SHALL mark the unrealised figure as unavailable and SHALL NOT present the last known figure as current.`
- [ ] `THE SYSTEM SHALL state the time as of which the displayed figures are current.`

#### Feature: Position Exit (REQ-302)

- **User Story:** As a Retail Self-Trader, I want to close a position in one action, so that I can exit quickly when the market moves against me.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a customer chooses to exit a position, THE SYSTEM SHALL compose a closing order for the net quantity on the opposite side with the same product type, and SHALL present it for confirmation before submitting.`
- [ ] `THE SYSTEM SHALL submit a closing order through the same order path and the same pre-trade checks as any other order.`
- [ ] `IF the position's net quantity is zero at the moment of confirmation, THEN THE SYSTEM SHALL decline to place a closing order.`
- [ ] `IF a closing order is rejected or only partially fills, THEN THE SYSTEM SHALL show the position as still open for the remaining quantity.`

#### Feature: Position Traceability to Trades (REQ-303)

- **User Story:** As a Retail Self-Trader, I want to see the trades behind a position, so that I can check the average price myself rather than take it on trust.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present, for any position, every executed trade that contributed to it with its quantity, price and time.`
- [ ] `THE SYSTEM SHALL ensure the displayed net quantity and average entry price are exactly reproducible from the trades it lists.`

### Should Have Features

#### Feature: Position Product Conversion (REQ-304)

- **User Story:** As a Retail Self-Trader, I want to convert an intraday position to delivery, so that I can hold a trade that has not worked out today instead of being squared off.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE the conversion window for the session is open, THE SYSTEM SHALL permit conversion of all or part of an open position between delivery and intraday product types.`
- [ ] `WHEN a conversion increases the requirement, THE SYSTEM SHALL check the difference for affordability before applying the conversion and SHALL abandon the conversion if that check fails.`
- [ ] `IF a conversion fails at any point, THEN THE SYSTEM SHALL leave the position and its product type exactly as they were before the request.`
- [ ] `WHEN a conversion succeeds, THE SYSTEM SHALL record it with its time, quantity and both product types.`

#### Feature: Approaching-Square-Off Warning (REQ-305)

- **User Story:** As a Retail Self-Trader, I want to be told before my intraday positions are squared off, so that I can act rather than be acted upon.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN the intraday square-off time approaches, THE SYSTEM SHALL notify any customer holding an open intraday position, stating the time at which square-off begins.`
- [ ] `THE SYSTEM SHALL show the square-off time against every open intraday position throughout the day.`

### Could Have Features

#### Feature: Position-Level Charges Estimate (REQ-306)

- **User Story:** As a Retail Self-Trader, I want an estimate of the charges on a position, so that my profit figure is closer to what I will actually keep.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE a charges estimate is available, THE SYSTEM SHALL show it alongside the position's profit or loss, labelled as an estimate.`
- [ ] `THE SYSTEM SHALL NOT present an estimated net figure as a settled amount.`

### Won't Have (This Phase)

Derivatives positions, cross-instrument and cross-segment netting, and carry-forward margin on overnight derivative positions. See [Out of Scope](product-requirements.md#out-of-scope).

## Non-Functional Requirements

- **Performance:** A position reflects an executed trade within 2 seconds of that trade being reported, at the 99th percentile. Basis: the persona reads positions to make an exit decision within seconds, so a slower figure is actively misleading rather than merely late; `[PROPOSED: pending eng confirmation]`.
- **Performance:** The positions view loads within 1 second at the 95th percentile for an account holding up to 50 open positions. Basis: `[PROPOSED: pending eng confirmation]`.
- **Reliability:** Positions reconcile exactly to the trades that produced them. Any divergence detected at end of session is reported as a break rather than corrected silently. Basis: a position corrected without a recorded reason destroys the customer's ability to check their own numbers.
- **Accuracy:** A displayed unrealised figure is marked unavailable rather than shown once its underlying price is older than the **price staleness limit** defined in [the index's cross-cutting requirements](product-requirements.md#non-functional-requirements). The value is stated there and not repeated here.
- **Scalability (outcomes only):** Positions remain within their freshness target while the platform is applying trades at the peak rate stated in the index. See [Non-Functional Requirements](product-requirements.md#non-functional-requirements).
- **Security & Privacy (outcomes only):** A customer sees only their own positions. An operator sees positions across accounts and every such access is recorded.

## Detailed Feature Specification

### Feature: Live Position Calculation (REQ-300) and P&L (REQ-301)

**Description:** A position is a derived figure, and the platform's obligation is that the derivation is exact, repeatable and reproducible by the customer from the trades shown. Every rule below exists to protect that property, because a position number that cannot be reconciled is worse than no position number at all.

**Business Rules:**

- **BR-PS-01 — Trades only.** A position changes only when a trade executes. Order placement, amendment, withdrawal and rejection never change a position.
- **BR-PS-02 — Apply once.** Each executed trade is identified by its exchange trade reference and applied to a position exactly once. A repeated report of the same trade has no effect.
- **BR-PS-03 — Product types stay separate.** The same instrument held under delivery and under intraday forms two positions. They are never combined into a single net figure, because their end-of-day treatment differs.
- **BR-PS-04 — Average price on the open side only.** The average entry price is the quantity-weighted average of the trades that opened or increased the position. Closing trades do not change it; they move value into realised profit or loss.
- **BR-PS-05 — Reversal splits.** A trade that takes a position through zero is treated as two parts: the part that closes the existing quantity, realised at the existing average price, and the part that opens the new opposite quantity, which begins a fresh average price.
- **BR-PS-06 — Staleness is visible.** An unrealised figure is shown only when its underlying price is within the price staleness limit. Beyond it the figure is marked unavailable; a stale figure is never presented as current.
- **BR-PS-07 — Zero positions persist for the day.** A position closed during the day remains visible with zero quantity and its realised result until the trading day ends.
- **BR-PS-08 — Conversion preserves cost.** Converting a position between product types changes the product type and the margin the authority applies. It never changes the average entry price, the quantity, or the realised profit or loss.

**Feature-Specific Edge Cases:**

- Scenario: A trade is reported twice with the same exchange trade reference → Expected: The position is unchanged by the repeat, and the trade appears once in the contributing trades list.
- Scenario: A trade arrives for an instrument with no existing position → Expected: A new position is created for that instrument and product type; the trade is never discarded for lack of a prior position.
- Scenario: A buy and a sell for the same instrument and product execute in the same instant → Expected: Both are applied, in the order reported; the resulting net quantity and realised result are identical regardless of processing order.
- Scenario: A trade arrives after the trading day has been closed off → Expected: The trade is applied to the day it belongs to and raised as a break to risk operations; it is never applied to the wrong day silently.
- Scenario: A price feed resumes after a gap with a price far from the last known → Expected: The unrealised figures update to the new price and the period of unavailability is visible in the view's "current as of" statement.

## Edge Cases

- [ ] The customer's own buy and sell orders match against each other → Expected behavior: Both trades are applied normally; the position nets to zero and both trades remain individually visible.
- [ ] A position exists for an instrument that is suspended intraday → Expected behavior: The position is shown with its unrealised figure marked unavailable and the suspension stated, and exit is declined with the suspension as the reason.
- [ ] An intraday position is converted to delivery moments before square-off begins → Expected behavior: The conversion, if confirmed before the window closes, exempts the converted quantity from square-off; any unconverted remainder is squared off.
- [ ] Positions are read during the end-of-day close-off → Expected behavior: The view states that the day is being closed off and that figures are provisional until it completes.
- [ ] A trade's price falls outside the instrument's price band for the day → Expected behavior: The trade is still applied, since the exchange executed it, and the anomaly is raised to risk operations for investigation.

## Scope

scope: fullstack

**This feature area:** Future Scope — Phase 2. REQ-300 through REQ-303 are Must Have within that phase; REQ-304 and REQ-305 are Should Have; REQ-306 is Could Have and unscheduled.

Platform-wide phasing is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap).
