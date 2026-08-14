[← Back to PRD index](product-requirements.md)

---

# Holdings & Settlement

Stock the customer owns beyond the trading day: settled quantity confirmed with the depository, quantity bought but not yet settled, the sellable quantity derived from both, cost basis and current value, and the end-of-day reconciliation that proves these figures against the broker's back office and the depository. Requirement IDs in this file are numbered `REQ-400`–`REQ-499`.

Intraday exposure is a different concept and is owned by [Positions & Intraday P&L](product-requirements-positions.md). The depository authorisation required before a delivery sell is owned by [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md), which consumes the sellable quantity this file defines.

## User Personas

Served by the **Retail Self-Trader** as the owner of the stock, and the **Risk & Compliance Operator** who owns reconciliation and its breaks. Both are defined once in the index — see [User Personas](product-requirements.md#user-personas).

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Retail Self-Trader | Owns the stock and decides what to sell. | An unambiguous statement of how much they can sell right now, distinct from how much they own, with the reason for any difference. |
| Risk & Compliance Operator | Accountable for the platform's holdings agreeing with the depository and the back office. | A daily reconciliation whose breaks are individually visible, attributable and resolvable, rather than a single pass or fail. |

## User Flows

### Flow 1: View holdings

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to see what they own and what it is worth.
- **Preconditions:** Authenticated session.

**Main Flow (Happy Path)**

1. Customer opens their holdings → System lists each instrument held with total quantity, sellable quantity, average cost, latest traded price, current value, and profit or loss against cost.
2. System shows a portfolio total for current value, invested value, and overall profit or loss.
3. System updates the latest traded price and the derived values as the market moves.
4. Customer opens an instrument → System shows the breakdown of the total quantity into settled quantity and quantity awaiting settlement, with the settlement date for the latter.

**Alternate Flows / Branches**

- **Branch A — instrument bought today:** The quantity appears in the holding as awaiting settlement, is excluded from the sellable quantity for a delivery sell unless the platform permits selling before settlement, and states its settlement date.
- **Branch B — instrument sold today but not yet settled:** The pending outward delivery is shown and deducted from the sellable quantity, so the customer cannot sell the same shares twice.
- **Branch C — quantity pledged or otherwise encumbered:** The encumbered quantity is shown separately and excluded from the sellable quantity with the reason stated.
- **Branch D — no holdings:** System shows an explicit empty state distinguishing "you hold nothing" from "we could not load your holdings".

**Error / Exception Flows**

- **If live prices are unavailable** → System shows quantities and cost, marks current value and profit or loss as unavailable, and states when prices were last received.
- **If holdings cannot be read** → System states the view is unavailable and does not present a partial list as complete.
- **If the holding is subject to an unresolved reconciliation break** → System shows the holding with an explicit indication that the figure is being verified, rather than presenting a disputed quantity as settled fact.

**Postconditions / Success State**

The customer sees what they own, what they can sell, and why those two numbers differ where they do.

**Related Edge Cases**

"Holding read mid-reconciliation", "Instrument with a pending corporate action".

### Flow 2: Sell from holdings

- **Persona:** Retail Self-Trader
- **Trigger:** The customer wants to sell stock they own.
- **Preconditions:** The customer has a non-zero sellable quantity in the instrument.

**Main Flow (Happy Path)**

1. Customer chooses to sell from a holding → System pre-fills a delivery sell order with the instrument and offers the sellable quantity as the maximum.
2. Customer sets quantity, order type and price → System validates the quantity against the sellable quantity, not the total quantity.
3. Customer commits → System runs the depository authorisation check defined in [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md), then the ordinary order path.
4. Order fills → System deducts the sold quantity from the sellable quantity immediately, records the outward delivery obligation against the holding, and reflects the reduction on the settlement date.

**Alternate Flows / Branches**

- **Branch A — customer sells the whole sellable quantity while holding more:** The System explains why part of the holding cannot be sold today, naming the settlement date or the encumbrance.
- **Branch B — order fills partially:** Only the filled quantity is deducted from the sellable quantity; the rest remains sellable while the order works.
- **Branch C — customer sells intraday rather than delivery:** No holding is affected and no authorisation is required; the sale creates an intraday position instead. See [Positions & Intraday P&L](product-requirements-positions.md).

**Error / Exception Flows**

- **If the requested quantity exceeds the sellable quantity** → System blocks the commit, states the sellable quantity, and explains the difference from the total quantity → Customer reduces the quantity.
- **If the sellable quantity falls between composition and commit** → System rejects the order with the current sellable quantity stated, rather than releasing an order the holding cannot support.
- **If the sale is rejected after authorisation was obtained** → System restores the sellable quantity in full and records the authorisation as unused.

**Postconditions / Success State**

The sellable quantity is never overstated at any moment, and no customer can sell the same shares twice.

**Related Edge Cases**

"Two sell orders against the same sellable quantity", "Sale rejected after depository authorisation".

### Flow 3: End-of-day reconciliation

- **Persona:** Risk & Compliance Operator
- **Trigger:** The trading day's close-off begins, and the back office and depository records for the day become available.
- **Preconditions:** The day's trades are complete.

**Main Flow (Happy Path)**

1. Day's records become available → System compares its own orders, trades, positions and holdings against the back-office and depository records for the same day.
2. Every record agrees → System records the reconciliation as clean, with the counts compared and the time it completed.
3. Operator opens the reconciliation summary → System shows what was compared, the result, and the time.

**Alternate Flows / Branches**

- **Branch A — quantity break on an instrument:** The System records a break naming the account, the instrument, its own figure, the counterparty figure and the difference, and keeps the affected holding marked as being verified until resolved.
- **Branch B — a trade present in one record set and absent in the other:** The System records the trade-level break with both sides' references, and does not adjust its own record to match.
- **Branch C — operator resolves a break:** The operator records the resolution and its reason; the System retains both the original break and its resolution.

**Error / Exception Flows**

- **If the back-office or depository records do not arrive** → System records the reconciliation as not run, states why, and does not report a clean result in the absence of data → Operator escalates.
- **If the records arrive incomplete** → System reconciles what is present, states explicitly what was not covered, and does not present partial coverage as complete.
- **If breaks exceed the threshold at which the day's figures cannot be trusted** → System raises this as a single prominent condition rather than as many individual breaks, so it is not lost in a long list.

**Postconditions / Success State**

Every trading day has exactly one reconciliation outcome: clean, clean with listed and attributed breaks, or not run with a stated reason. There is no fourth, silent outcome.

**Related Edge Cases**

"Break resolved after the next day has opened", "Depository file restated".

## Functional Requirements

### Must Have Features

#### Feature: Holdings Ledger (REQ-400)

- **User Story:** As a Retail Self-Trader, I want to see everything I own with what it cost me and what it is worth, so that I know where my money is.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present each instrument held with total quantity, average cost, latest traded price, current value and profit or loss against cost.`
- [ ] `THE SYSTEM SHALL present a portfolio total for invested value, current value and overall profit or loss.`
- [ ] `IF the latest traded price is unavailable or stale beyond the price staleness limit, THEN THE SYSTEM SHALL mark current value and profit or loss as unavailable rather than presenting the last known figure as current.`
- [ ] `THE SYSTEM SHALL state the time as of which the displayed figures are current.`

#### Feature: Settled, Unsettled & Sellable Quantity (REQ-401)

- **User Story:** As a Retail Self-Trader, I want to know exactly how much I can sell today, so that I am not rejected at the point of selling.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL maintain, for each instrument held, the quantity settled with the depository and the quantity bought but not yet settled, separately.`
- [ ] `THE SYSTEM SHALL derive a sellable quantity that excludes any quantity already committed to a working or executed sell order, and any encumbered quantity.`
- [ ] `WHEN the sellable quantity is less than the total quantity, THE SYSTEM SHALL state the reason and, where the reason is pending settlement, the settlement date.`
- [ ] `THE SYSTEM SHALL prevent the same quantity from being committed to two sell orders at the same time.`
- [ ] `WHEN a sell order is rejected or cancelled, THE SYSTEM SHALL restore the affected quantity to the sellable quantity.`

#### Feature: Holdings Update from Settlement (REQ-402)

- **User Story:** As a Retail Self-Trader, I want my holdings to become settled automatically on the settlement date, so that I do not have to ask why my shares are still marked pending.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a purchase reaches its settlement date, THE SYSTEM SHALL move that quantity from unsettled to settled, and SHALL reflect the change in the sellable quantity.`
- [ ] `WHEN a sale reaches its settlement date, THE SYSTEM SHALL remove the delivered quantity from the holding.`
- [ ] `THE SYSTEM SHALL reconcile settled quantity against the depository record and SHALL treat any difference as a break rather than adjusting its own figure to match.`

#### Feature: End-of-Day Reconciliation (REQ-403)

- **User Story:** As a Risk & Compliance Operator, I want the day's records proved against the back office and the depository, so that a customer is never shown a figure the firm cannot stand behind.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN the day's back-office and depository records become available, THE SYSTEM SHALL compare its own orders, trades, positions and holdings against them.`
- [ ] `WHEN any figure differs, THE SYSTEM SHALL record a break naming the account, the instrument, both figures and the difference.`
- [ ] `THE SYSTEM SHALL NOT alter its own records to match a counterparty record without a recorded operator resolution.`
- [ ] `IF the counterparty records do not arrive or arrive incomplete, THEN THE SYSTEM SHALL record the reconciliation as not run or partially run with the reason, and SHALL NOT report a clean result.`
- [ ] `THE SYSTEM SHALL retain every break and every resolution for the regulatory record-keeping period.`
- [ ] `WHILE a holding is subject to an unresolved break, THE SYSTEM SHALL indicate to the customer that the figure is being verified.`

### Should Have Features

#### Feature: Holdings History & Cost Basis Detail (REQ-404)

- **User Story:** As a Retail Self-Trader, I want to see the purchases that make up a holding, so that I can check my average cost.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present, for any holding, the purchases that contributed to it with quantity, price and date.`
- [ ] `THE SYSTEM SHALL ensure the displayed average cost is exactly reproducible from the purchases it lists.`

#### Feature: Break Resolution Workflow (REQ-405)

- **User Story:** As a Risk & Compliance Operator, I want to resolve a reconciliation break with a recorded reason, so that the resolution is auditable rather than a silent edit.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE a break is open, THE SYSTEM SHALL permit an authorised operator to record a resolution with a reason and an adjustment where one is required.`
- [ ] `WHEN a break is resolved, THE SYSTEM SHALL retain the original break, the resolution, the operator and the time.`

### Could Have Features

#### Feature: Portfolio Performance Over Time (REQ-406)

- **User Story:** As a Retail Self-Trader, I want to see how my portfolio value has changed over time, so that I can judge my own results.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE historical portfolio values are available, THE SYSTEM SHALL present the portfolio's value over a customer-selected period.`
- [ ] `THE SYSTEM SHALL state that the series excludes any effect not derived from holdings and trades.`

### Won't Have (This Phase)

Corporate action processing (bonus, split, merger, dividend adjustment), pledging and unpledging of holdings for margin, and mutual fund holdings. See [Out of Scope](product-requirements.md#out-of-scope).

## Non-Functional Requirements

- **Performance:** The holdings view loads within 1.5 seconds at the 95th percentile for an account holding up to 200 instruments. Basis: `[PROPOSED: pending eng confirmation]`.
- **Performance:** The sellable quantity reflects a sell order's execution within 2 seconds of that trade being reported. Basis: the same figure gates the next sell order, so a lag here permits an oversell; `[PROPOSED: pending eng confirmation]`.
- **Reliability:** Reconciliation runs every trading day and produces exactly one recorded outcome. A day with no recorded outcome is itself reported as a failure. Basis: an unnoticed missing reconciliation is the failure mode that lets a break age silently.
- **Accuracy:** The sellable quantity is never overstated at any moment, including while a sell order is in flight. Basis: an overstated sellable quantity permits an oversell, which creates a settlement failure and a regulatory obligation on the firm.
- **Security & Privacy (outcomes only):** A customer sees only their own holdings. An operator sees holdings across accounts and every such access is recorded. Reconciliation breaks are visible to operators only.
- **Compliance:** Holdings, settlement records, reconciliation outcomes and break resolutions are retained for the regulatory record-keeping period. See [Compliance NFRs](product-requirements.md#non-functional-requirements).

## Detailed Feature Specification

### Feature: Settled, Unsettled & Sellable Quantity (REQ-401)

**Description:** The sellable quantity is the single most operationally consequential number in this feature area. Overstate it and the customer sells stock they cannot deliver, which becomes a settlement failure and a cost to the firm. Understate it and the customer is blocked from selling stock they own. Every rule below exists to keep it exact under concurrency and under partial information.

**Business Rules:**

- **BR-HD-01 — Three quantities, always distinguished.** Total quantity, settled quantity and sellable quantity are separate figures. The customer is shown all three where they differ, never a single blended number.
- **BR-HD-02 — Commit on order, not on settlement.** A quantity is deducted from the sellable quantity when a delivery sell order is released, not when it fills and not when it settles. This is what prevents two concurrent sell orders from consuming the same shares.
- **BR-HD-03 — Restore on failure.** A rejected, cancelled or expired sell order restores its uncommitted quantity to the sellable quantity in full, exactly once.
- **BR-HD-04 — Depository is the authority on settled quantity.** Where the platform's settled quantity and the depository's differ, the depository figure is the record and the difference is a break. The platform never silently adopts the depository figure without a recorded resolution.
- **BR-HD-05 — Encumbered quantity is never sellable.** Any quantity pledged, frozen or otherwise encumbered is excluded from the sellable quantity with its reason stated.
- **BR-HD-06 — Average cost is derived from purchases only.** Sales reduce quantity and realise profit or loss; they never change the average cost of the remaining quantity.
- **BR-HD-07 — One reconciliation outcome per day.** Every trading day has exactly one recorded outcome: clean, clean with breaks, or not run with a reason. A day with no outcome is a reportable failure in its own right.
- **BR-HD-08 — Breaks are never overwritten.** A break and its resolution are both retained. A subsequent day's reconciliation never erases a prior day's break.

**Feature-Specific Edge Cases:**

- Scenario: Two delivery sell orders are committed concurrently for the same holding → Expected: The sellable quantity is decremented in sequence, so the total committed never exceeds it and the second order is rejected if it would.
- Scenario: A sell order is released, then rejected by the exchange → Expected: The committed quantity is restored exactly once; a repeated rejection report does not restore it twice.
- Scenario: The depository reports a settled quantity lower than the platform's for an account → Expected: A break is recorded, the holding is marked as being verified to the customer, and no automatic adjustment is made.
- Scenario: A purchase settles on a day the platform did not run reconciliation → Expected: The settlement is applied, and the missing reconciliation is itself reported so the gap is visible rather than assumed clean.
- Scenario: A customer sells the entire sellable quantity and the order is only partially filled by the close → Expected: The unfilled quantity is restored to sellable at expiry, and the filled quantity remains committed to its settlement obligation.

## Edge Cases

- [ ] A purchase and a sale of the same instrument settle on the same date → Expected behavior: Both are applied and the resulting quantity is correct regardless of the order in which they are processed.
- [ ] The depository record arrives twice for the same day → Expected behavior: The reconciliation is performed once; a repeat of the same record does not create duplicate breaks.
- [ ] A settlement date falls on a day the exchange is closed → Expected behavior: Settlement is applied on the applicable working day and the customer is shown that date, not the nominal one.
- [ ] Holdings are read while the day's settlement is being applied → Expected behavior: The view states that settlement is in progress and that figures are provisional until it completes.
- [ ] An instrument is delisted while held → Expected behavior: The holding remains visible with its quantity and cost, its current value is marked unavailable with the reason, and it is excluded from sellable quantity.

## Scope

scope: fullstack

**This feature area:** Future Scope — Phase 2. REQ-400 through REQ-403 are Must Have within that phase; REQ-404 and REQ-405 are Should Have; REQ-406 is Could Have and unscheduled.

Platform-wide phasing is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap).
