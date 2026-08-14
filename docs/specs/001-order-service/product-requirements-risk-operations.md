[← Back to PRD index](product-requirements.md)

---

# Risk Operations

The internal surface through which the firm watches its own order flow and intervenes in it: live monitoring across accounts, rejection and break queues, per-account limit administration, blocking an account from trading, and forced square-off of intraday exposure. Requirement IDs in this file are numbered `REQ-600`–`REQ-699`.

The limits this area configures are enforced by [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md). The breaks it works are raised by [Holdings & Settlement](product-requirements-holdings.md) and [Order Lifecycle](product-requirements-order-lifecycle.md). Delivery guarantees for the console's live view are owned by [Realtime Updates & Degradation](product-requirements-realtime-updates.md).

## User Personas

Served exclusively by the **Risk & Compliance Operator**. The **Retail Self-Trader** is affected by everything this area does, and has a stake in being told when it happens to them. Both are defined once in the index — see [User Personas](product-requirements.md#user-personas).

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Risk & Compliance Operator | Sole user. Watches flow across all accounts and acts on it. | To see a developing problem before it becomes a loss, to act on it in one step, and to have every action they take be defensible afterwards. |
| Retail Self-Trader | Subject of every action taken here. | To be told what was done to their account and why, at the time it happens, rather than discovering it from a failed order. |

## User Flows

### Flow 1: Monitor live order flow across accounts

- **Persona:** Risk & Compliance Operator
- **Trigger:** The trading session opens, or an alert draws the operator's attention.
- **Preconditions:** The operator is authenticated with an operator role.

**Main Flow (Happy Path)**

1. Operator opens the console → System shows live aggregate flow for the session: orders submitted, orders rejected, trades executed, and the rejection count broken down by reason.
2. Operator filters to a reason, an instrument or an account → System narrows the view and shows the matching orders with their accounts, statuses and reasons.
3. Operator opens an account → System shows that account's working orders, positions, limit usage and block status.
4. Operator opens a specific order → System shows its full history, including every check that ran and its outcome.

**Alternate Flows / Branches**

- **Branch A — rejection rate crosses a configured threshold:** The System raises this to the operator prominently rather than leaving it to be noticed in a count.
- **Branch B — an account approaches a limit:** The System lists accounts nearing their limits before they breach, so the operator can act rather than react.
- **Branch C — a linked order is unprotected:** The System lists cover and bracket orders with a filled entry and no working protective leg as a standing queue, since these are the highest-consequence conditions on the platform. See [Advanced Order Types](product-requirements-advanced-orders.md).

**Error / Exception Flows**

- **If live delivery to the console fails** → System marks the console as not live, falls back to periodic refresh, and states the period during which it was not live, because an operator who does not know they are blind is worse off than one who does.
- **If a filter returns more results than can be presented** → System states the total and presents the most recent, rather than silently truncating.

**Postconditions / Success State**

The operator has an accurate picture of the session, or knows precisely that they do not.

**Related Edge Cases**

"Console blind spot during a delivery failure", "Alert threshold crossed outside staffed hours".

### Flow 2: Block an account from trading

- **Persona:** Risk & Compliance Operator
- **Trigger:** An account's behaviour, funding or compliance status requires that it stop placing orders.
- **Preconditions:** The operator holds the authority to block, and the account is not already blocked.

**Main Flow (Happy Path)**

1. Operator selects an account and chooses to block trading → System shows the account's working orders and open positions, and asks the operator to state a reason.
2. Operator states the reason and confirms → System records the block with the operator, the reason and the time, and the block takes effect for every subsequent order on that account.
3. System notifies the customer that trading has been blocked, with the reason where the reason is disclosable.
4. Operator sees the account marked blocked, with the block visible to every other operator.

**Alternate Flows / Branches**

- **Branch A — operator also withdraws working orders:** The System offers this as an explicit second action, and does not withdraw orders as an implicit side effect of a block.
- **Branch B — operator blocks only new positions:** Where the block is configured to permit reduction only, the System continues to accept orders that reduce an existing position and rejects those that increase it.
- **Branch C — operator unblocks:** The System records the unblock with the operator, the reason and the time, retains the original block, and notifies the customer.

**Error / Exception Flows**

- **If the operator lacks the authority to block** → System declines the action, states the required authority, and records the attempt.
- **If the block cannot be applied** → System states that trading is not blocked and does not show the account as blocked, since a block believed to be in force but absent is the most dangerous possible outcome here.

**Postconditions / Success State**

Either the block is in force, recorded and visible to every operator and the customer, or it is not in force and no one believes it is.

**Related Edge Cases**

"Block applied while an order is mid-flight", "Two operators act on the same account simultaneously".

### Flow 3: Force square-off of intraday exposure

- **Persona:** Risk & Compliance Operator
- **Trigger:** The scheduled intraday square-off time is reached, or an account's losses require immediate closure.
- **Preconditions:** The account holds open intraday positions and the market session accepts orders.

**Main Flow (Happy Path)**

1. Square-off is triggered, by schedule or by the operator → System lists the positions to be closed with their quantities and current values, and asks the operator to confirm where the trigger was manual.
2. Confirmation given, or the schedule fires → System places closing orders for each position through the ordinary order path, marking each as a square-off.
3. Closing orders fill → System closes the positions, records the square-off against each, and notifies the customer of what was closed and why.
4. Operator sees the outcome per position, including any that did not close.

**Alternate Flows / Branches**

- **Branch A — a closing order does not fill:** The System retries within the session and keeps the position listed as not squared off, rather than reporting the square-off as complete.
- **Branch B — a position has already been closed by the customer:** The System skips it and records that no action was needed.
- **Branch C — the customer converts a position to delivery before square-off:** The converted quantity is excluded from square-off. See [Positions & Intraday P&L](product-requirements-positions.md).

**Error / Exception Flows**

- **If the market closes before a square-off completes** → System reports the positions that remain open, raises them as an exposure carried past the session, and does not record the square-off as successful.
- **If a closing order is rejected** → System records the rejection with its reason against the square-off, retries where retry is meaningful, and escalates where it is not.

**Postconditions / Success State**

Every position in a square-off run is recorded as either closed by it, closed already, or not closed with a reason. No position is unaccounted for.

**Related Edge Cases**

"Square-off during a market halt", "Customer places a new order mid-square-off".

### Flow 4: Administer per-account limits

- **Persona:** Risk & Compliance Operator
- **Trigger:** An account needs its order value or rate limits changed.
- **Preconditions:** The operator holds the authority to change limits.

**Main Flow (Happy Path)**

1. Operator opens an account's limits → System shows the current limits, whether each is the platform default or an override, and the account's recent usage against them.
2. Operator changes a limit and states a reason → System records the change with the operator, the previous value, the new value, the reason and the time.
3. Change takes effect for orders submitted after it → System confirms the effective time.

**Alternate Flows / Branches**

- **Branch A — operator restores a limit to the platform default:** The override is removed and recorded as removed, rather than being set to a value that happens to equal the default.
- **Branch B — operator changes the platform default:** The change applies to every account without an override, and is recorded as a platform-level change requiring the higher authority level.

**Error / Exception Flows**

- **If the new value falls outside the permitted range for an operator's authority** → System declines the change, states the permitted range, and records the attempt.
- **If the change cannot be applied** → System states that the previous limit remains in force.

**Postconditions / Success State**

Every limit in force is attributable to a recorded decision, and every attempt to change one is recorded whether or not it succeeded.

**Related Edge Cases**

"Limit lowered below an account's working order value".

## Functional Requirements

### Must Have Features

#### Feature: Cross-Account Flow Monitoring (REQ-600)

- **User Story:** As a Risk & Compliance Operator, I want to watch order flow across all accounts as it happens, so that I can see a developing problem before it becomes a loss.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present live session totals for orders submitted, orders rejected and trades executed across all accounts, with rejections broken down by reason.`
- [ ] `THE SYSTEM SHALL permit an operator to filter the view by rejection reason, instrument or account, and to open any individual order's full history.`
- [ ] `WHEN the rejection rate crosses a configured threshold, THE SYSTEM SHALL raise an alert that persists until an operator acknowledges it, records the acknowledging operator and time, and remains visible on the console regardless of which view the operator has open.`
- [ ] `THE SYSTEM SHALL list accounts approaching their configured limits before those limits are breached.`
- [ ] `IF live delivery to the console fails, THEN THE SYSTEM SHALL mark the console as not live and state the period during which it was not.`
- [ ] `THE SYSTEM SHALL record every operator's access to an account's data with the operator, the account and the time.`

#### Feature: Account Trading Block (REQ-601)

- **User Story:** As a Risk & Compliance Operator, I want to stop an account trading immediately, so that a problem account cannot continue to create exposure while it is investigated.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN an authorised operator blocks an account, THE SYSTEM SHALL reject every subsequent new order and amendment on that account, and SHALL record the block with the operator, the reason and the time.`
- [ ] `WHILE an account is blocked, THE SYSTEM SHALL continue to permit withdrawal of that account's working orders.`
- [ ] `WHERE a block is configured to permit reduction only, THE SYSTEM SHALL accept orders that reduce an existing position and reject those that increase it.`
- [ ] `WHEN an account is blocked or unblocked, THE SYSTEM SHALL notify the customer, including the reason where the reason is disclosable.`
- [ ] `IF a block cannot be applied, THEN THE SYSTEM SHALL NOT show the account as blocked.`
- [ ] `THE SYSTEM SHALL NOT withdraw an account's working orders as an implicit consequence of a block.`

#### Feature: Forced Square-Off (REQ-602)

- **User Story:** As a Risk & Compliance Operator, I want intraday exposure closed on schedule and on demand, so that the firm does not carry a customer's intraday risk past the session.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN the scheduled intraday square-off time is reached, THE SYSTEM SHALL place closing orders for every open intraday position through the ordinary order path.`
- [ ] `WHERE an operator triggers a square-off manually, THE SYSTEM SHALL present the positions to be closed and require explicit confirmation before placing any order.`
- [ ] `THE SYSTEM SHALL mark every order placed by a square-off as such, and SHALL record the square-off against each position it closes.`
- [ ] `IF a closing order is rejected or does not fill, THEN THE SYSTEM SHALL keep the position listed as not squared off and SHALL NOT report the run as complete.`
- [ ] `WHEN a square-off closes a customer's position, THE SYSTEM SHALL notify that customer of what was closed and why.`
- [ ] `THE SYSTEM SHALL record, for every square-off run, each position as closed by it, already closed, or not closed with a reason.`

#### Feature: Limit Administration (REQ-603)

- **User Story:** As a Risk & Compliance Operator, I want to set per-account order limits with a recorded reason, so that every limit in force is attributable to a decision.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present each account's current order value and order rate limits, whether each is a platform default or an override, and the account's recent usage.`
- [ ] `WHEN an authorised operator changes a limit, THE SYSTEM SHALL record the operator, the previous value, the new value, the reason and the effective time.`
- [ ] `IF a requested value falls outside the operator's authority, THEN THE SYSTEM SHALL decline the change, state the permitted range, and record the attempt.`
- [ ] `WHEN an override is removed, THE SYSTEM SHALL record its removal rather than recording a value equal to the default.`

#### Feature: Operator Action Audit (REQ-604)

- **User Story:** As a Risk & Compliance Operator, I want every action I and my colleagues take recorded, so that an intervention can be justified after the fact.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL record every operator action with the operator, the action, its target, the stated reason, the outcome and the time, in a record that cannot be altered or deleted.`
- [ ] `THE SYSTEM SHALL record attempted actions that were declined for insufficient authority, with the same detail.`
- [ ] `THE SYSTEM SHALL make the operator action record searchable by operator, account and time range.`
- [ ] `THE SYSTEM SHALL require a stated reason for every action that affects a customer's ability to trade.`

### Should Have Features

#### Feature: Break & Exception Queue (REQ-605)

- **User Story:** As a Risk & Compliance Operator, I want every unresolved exception in one worklist, so that nothing is left to be noticed by chance.

##### Acceptance Criteria (EARS Format)

- [ ] `THE SYSTEM SHALL present a single queue containing unprotected linked orders, unmatched status updates, limit refresh failures and reconciliation breaks.`
- [ ] `THE SYSTEM SHALL show each item's age, and SHALL order the queue by this precedence: unprotected linked orders first, then limit refresh failures, then unmatched status updates, then reconciliation breaks; and within each band, oldest first.`
- [ ] `WHEN an item is resolved, THE SYSTEM SHALL retain the item, the resolution, the operator and the time.`

### Could Have Features

#### Feature: Configurable Alert Rules (REQ-606)

- **User Story:** As a Risk & Compliance Operator, I want to define my own alert conditions, so that the console warns me about what matters to this firm.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE an operator defines an alert condition over the monitored figures, THE SYSTEM SHALL raise an alert when that condition is met.`
- [ ] `THE SYSTEM SHALL record every alert raised and whether it was acknowledged.`

### Won't Have (This Phase)

Placing, amending or withdrawing orders on a customer's behalf; automated risk actions taken without an operator decision beyond the scheduled square-off; and surveillance for market abuse patterns. See [Out of Scope](product-requirements.md#out-of-scope).

## Non-Functional Requirements

- **Performance:** A block takes effect for every subsequent order within 1 second of being confirmed. Basis: the interval between confirming a block and its taking effect is exposure the firm has explicitly decided to stop carrying; `[PROPOSED: pending eng confirmation]`.
- **Performance:** The console reflects an order or rejection within 2 seconds of the platform recording it, at the 99th percentile. Basis: `[PROPOSED: pending eng confirmation]`.
- **Reliability:** A scheduled square-off runs every trading day and produces a recorded outcome for every open intraday position. A day with no recorded outcome is itself reported as a failure. Basis: an unnoticed missing square-off leaves the firm carrying overnight risk it never agreed to.
- **Security & Privacy (outcomes only):** Console access requires an operator role and a second authentication factor. Authority to block, to square off and to change limits are separately granted, so that viewing does not confer acting. Every access to customer data is recorded.
- **Usability:** An operator can go from noticing a condition to acting on it without leaving the console or copying an identifier between screens. Basis: the persona's value is entirely in speed of intervention.
- **Compliance:** Operator actions, their reasons and their outcomes are retained for the regulatory record-keeping period. See [Compliance NFRs](product-requirements.md#non-functional-requirements).

## Detailed Feature Specification

### Feature: Account Trading Block (REQ-601) and Forced Square-Off (REQ-602)

**Description:** These are the two actions on the platform that take control away from a customer. They exist because the firm sometimes must act faster than a customer will. That makes them the two features where an unclear outcome is least acceptable: an operator must never be left unsure whether a block is in force, and a customer must never discover a square-off from a balance rather than from a message.

**Business Rules:**

- **BR-RO-01 — A block is in force or it is not.** There is no partially-applied block. If the block cannot be applied, the account is shown as not blocked and the operator is told.
- **BR-RO-02 — Blocks never trap a customer.** A blocked account may always withdraw its working orders, because a block is intended to stop new exposure, not to prevent a customer from reducing existing exposure.
- **BR-RO-03 — Reasons are mandatory.** Every action affecting a customer's ability to trade requires a stated reason, recorded with the action. A reason is not optional metadata; it is what makes the action defensible.
- **BR-RO-04 — Authority is granular.** Viewing, blocking, squaring off and changing limits are separately granted. An operator who can see an account cannot necessarily act on it.
- **BR-RO-05 — Square-off uses the ordinary order path.** Closing orders placed by a square-off pass through the same validation, affordability check and audit as a customer's own orders, and are marked as square-off orders. There is no privileged path that bypasses checks.
- **BR-RO-06 — A square-off run accounts for every position.** Each position in scope is recorded as closed by the run, already closed, or not closed with a reason. A run never reports success while a position remains unaccounted for.
- **BR-RO-07 — The customer is told.** A block, an unblock and a square-off each notify the affected customer at the time it happens.
- **BR-RO-08 — Declined actions are recorded too.** An attempt that fails for insufficient authority is recorded with the same detail as one that succeeds, because the pattern of attempts is itself information.

**Feature-Specific Edge Cases:**

- Scenario: A block is confirmed while an order from that account is already past its checks → Expected: The in-flight order may complete; the block applies to everything submitted after its effective time, and the effective time is recorded so the sequence is auditable.
- Scenario: Two operators block and unblock the same account within seconds → Expected: Both actions are recorded in order with their operators, and the final state is the later action; neither action is lost.
- Scenario: A square-off closing order is rejected because the instrument is suspended → Expected: The position is recorded as not squared off with that reason, raised as carried exposure, and not reported as closed.
- Scenario: A customer places a new order during a square-off run on their account → Expected: The new order is subject to whatever block is in force; if no block is in force it is accepted, and the square-off run's record reflects the position as it stood when the run evaluated it.
- Scenario: An operator's authority is revoked between opening the confirmation and confirming → Expected: The action is declined at confirmation, the attempt is recorded, and no partial effect is applied.

## Edge Cases

- [ ] The console is opened outside market hours → Expected behavior: The view shows the last session's totals labelled as the last session, and does not present them as live.
- [ ] An operator acts on an account that another operator is simultaneously acting on → Expected behavior: Both actions are recorded in order; the console shows the other operator's action as it lands rather than presenting a stale account state.
- [ ] A scheduled square-off falls on a day the exchange closes early → Expected behavior: The square-off runs against the actual session close for that day, not the nominal one.
- [ ] The break queue grows beyond what an operator can work in a session → Expected behavior: The queue orders by consequence, states the total, and does not hide the excess behind a truncated list.
- [ ] An alert fires when no operator is logged in → Expected behavior: The alert is recorded and remains unacknowledged and visible on the next login, rather than being lost.

## Scope

scope: fullstack

**This feature area:** Future Scope — Phase 3. REQ-600 through REQ-604 are Must Have within that phase; REQ-605 is Should Have; REQ-606 is Could Have and unscheduled.

Platform-wide phasing is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap).
