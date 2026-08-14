[← Back to PRD index](product-requirements.md)

---

# Realtime Updates & Degradation

How the customer's screen stays current without them asking, and — more importantly — how the platform behaves when it cannot. Covers live delivery of order status changes, fills, position and holding changes and price movement; resuming after an interruption without losing an update; and the honest degradation path when live delivery is unavailable. Requirement IDs in this file are numbered `REQ-500`–`REQ-599`.

The states being delivered are owned by [Order Lifecycle](product-requirements-order-lifecycle.md), [Positions & Intraday P&L](product-requirements-positions.md) and [Holdings & Settlement](product-requirements-holdings.md). This file owns only the delivery of those states and the customer's experience when delivery is impaired.

## User Personas

Served by both the **Retail Self-Trader** and the **Risk & Compliance Operator**, whose console is subject to the same delivery guarantees across many accounts rather than one. Both are defined once in the index — see [User Personas](product-requirements.md#user-personas).

**Persona tie-in:**

| Persona | Relationship to this feature | What they need from it |
|---|---|---|
| Retail Self-Trader | Watches a screen during volatile periods and makes decisions from what it shows. | To never act on a number they believe is live when it is not, and to be told immediately when an order fills. |
| Risk & Compliance Operator | Monitors flow across all accounts, where a delivery gap hides exactly the events they exist to catch. | An explicit statement of any period during which the live view was incomplete, and the ability to recover what was missed. |

## User Flows

### Flow 1: Receive live updates during a session

- **Persona:** Retail Self-Trader
- **Trigger:** The customer opens the application during a trading session.
- **Preconditions:** Authenticated session with a working network connection.

**Main Flow (Happy Path)**

1. Customer opens the application → System establishes a live connection and confirms on screen that updates are live.
2. System delivers the customer's current order, position and holding state as the starting point, so the screen begins from a known-complete picture rather than from whatever happens to arrive next.
3. An order changes state or fills → System delivers the change and the affected views update, without the customer refreshing.
4. Prices move for instruments the customer is watching or holds → System delivers the price changes and the derived values update.

**Alternate Flows / Branches**

- **Branch A — customer opens a second device:** Both devices receive the same updates independently, and neither displaces the other.
- **Branch B — customer's screen is in the background:** Delivery continues, and on return the screen is current rather than showing a snapshot from when it was backgrounded.
- **Branch C — outside market hours:** The connection is established, the state is delivered once, and the customer is told prices are not moving because the market is closed, rather than being left to infer it from a static screen.

**Error / Exception Flows**

- **If the live connection cannot be established** → System falls back to periodically re-reading stored state, states on screen that updates are not live and how often it is refreshing, and keeps retrying the live connection → Customer continues with a correctly-labelled view.
- **If updates stop arriving without the connection closing** → System detects the silence within the delivery silence limit, marks the view as not live, and re-establishes.
- **If the customer's session expires** → System stops delivering, states that the session has ended, and does not leave a stale screen looking live.

**Postconditions / Success State**

At every moment the screen either is current, or says it is not. There is no third state in which a stale screen appears live.

**Related Edge Cases**

"Connection survives but the update source has stopped", "Session expiry mid-fill".

### Flow 2: Resume after an interruption

- **Persona:** Retail Self-Trader
- **Trigger:** The connection drops — a network change, a tunnel, a device sleep — and then returns.
- **Preconditions:** The customer had a live connection.

**Main Flow (Happy Path)**

1. Connection drops → System marks the view as not live within the delivery silence limit and begins reconnecting, showing that it is doing so.
2. Connection returns → System re-establishes and re-delivers the customer's current order, position and holding state.
3. System reconciles the re-delivered state against what the screen was showing and applies any difference.
4. System confirms the view is live again and states the period during which it was not.

**Alternate Flows / Branches**

- **Branch A — orders changed state during the gap:** The customer sees the current state after resume and can see from the order's history what happened while they were disconnected.
- **Branch B — the gap was very short:** The System still re-delivers current state rather than assuming nothing was missed, because a short gap and a long gap are indistinguishable from the client's side.
- **Branch C — reconnection repeatedly fails:** The System backs off its retry interval, continues the periodic re-read fallback, and keeps the customer informed rather than retrying silently.

**Error / Exception Flows**

- **If state cannot be re-delivered on resume** → System keeps the view marked as not live and does not resume live labelling on an unverified screen.
- **If the re-delivered state contradicts what the screen showed** → System applies the re-delivered state, since it is authoritative, and does not attempt to merge the two.

**Postconditions / Success State**

After any interruption the screen is either current and labelled live, or labelled not live. The customer never has to guess whether they missed something.

**Related Edge Cases**

"Fill occurs entirely within the gap", "Device sleeps across the market close".

### Flow 3: Be notified of an order outcome while away from the screen

- **Persona:** Retail Self-Trader
- **Trigger:** An order reaches a terminal state while the customer is not looking at the application.
- **Preconditions:** The customer has an order working and has not disabled notifications.

**Main Flow (Happy Path)**

1. Order fills, is rejected, is cancelled or expires → System sends the customer a notification stating the instrument, the side, the quantity and the outcome.
2. Customer opens the notification → System opens the relevant order, showing its current state and history.

**Alternate Flows / Branches**

- **Branch A — several outcomes in quick succession:** The System groups them rather than sending one notification per fill of the same order.
- **Branch B — customer is already looking at the screen:** The System updates the screen and does not also send a redundant notification.
- **Branch C — notifications disabled:** No notification is sent, and the outcome is still visible in the order book on return.

**Error / Exception Flows**

- **If a notification cannot be delivered** → System records the failure and does not treat the notification as the customer having been informed; the order book remains the authoritative record → Customer sees the outcome on return.
- **If a notification would be sent for an event already superseded** → System sends the current outcome rather than a stale intermediate one.

**Postconditions / Success State**

A notification is a convenience layered over an authoritative record, never a substitute for it. No outcome is knowable only through a notification.

**Related Edge Cases**

"Notification arrives after the customer has already seen the outcome".

## Functional Requirements

### Must Have Features

#### Feature: Live State Delivery (REQ-500)

- **User Story:** As a Retail Self-Trader, I want my screen to update itself as things happen, so that I can act on what is true now rather than what was true when I last refreshed.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a customer establishes a live connection, THE SYSTEM SHALL deliver their current order, position and holding state before delivering any subsequent change.`
- [ ] `WHEN an order changes state or a trade executes, THE SYSTEM SHALL deliver the change to every live connection for that account.`
- [ ] `THE SYSTEM SHALL deliver price movement for the instruments a customer holds or is viewing.`
- [ ] `THE SYSTEM SHALL deliver each change to a customer's own account only, and SHALL NOT deliver any other account's data on that connection.`
- [ ] `WHEN the same change is delivered more than once, THE SYSTEM SHALL ensure applying it twice produces the same result as applying it once.`

#### Feature: Honest Staleness Labelling (REQ-501)

- **User Story:** As a Retail Self-Trader, I want to be told the moment my screen stops being live, so that I never trade on a number I wrongly believe is current.

##### Acceptance Criteria (EARS Format)

- [ ] `WHILE a live connection is established and delivering, THE SYSTEM SHALL indicate on screen that the view is live.`
- [ ] `IF no update has been received within the delivery silence limit, THEN THE SYSTEM SHALL mark the view as not live and state the time it was last current.`
- [ ] `IF the live connection cannot be established or is lost, THEN THE SYSTEM SHALL mark the view as not live within the delivery silence limit.`
- [ ] `THE SYSTEM SHALL NOT display a view as live at any time when it is not receiving updates.`

#### Feature: Fallback to Periodic Refresh (REQ-502)

- **User Story:** As a Retail Self-Trader, I want the application to keep working when live updates fail, so that I can still see and manage my orders.

##### Acceptance Criteria (EARS Format)

- [ ] `IF live delivery is unavailable, THEN THE SYSTEM SHALL periodically re-read stored state so that orders, positions and holdings remain viewable and actionable.`
- [ ] `WHILE operating on periodic refresh, THE SYSTEM SHALL state that updates are not live and how frequently it is refreshing.`
- [ ] `WHILE operating on periodic refresh, THE SYSTEM SHALL continue to permit order placement, amendment and withdrawal.`
- [ ] `THE SYSTEM SHALL continue attempting to restore live delivery, with a retry interval that lengthens on repeated failure.`

#### Feature: Gapless Resume (REQ-503)

- **User Story:** As a Retail Self-Trader, I want a reconnection to give me the truth rather than a partial picture, so that a dropped connection cannot hide a fill from me.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN a live connection is re-established, THE SYSTEM SHALL re-deliver the customer's current order, position and holding state before resuming incremental delivery.`
- [ ] `THE SYSTEM SHALL re-deliver current state on every resume, regardless of how briefly the connection was lost.`
- [ ] `IF current state cannot be re-delivered, THEN THE SYSTEM SHALL keep the view marked as not live.`
- [ ] `WHEN a resume completes, THE SYSTEM SHALL state the period during which the view was not live.`

### Should Have Features

#### Feature: Order Outcome Notifications (REQ-504)

- **User Story:** As a Retail Self-Trader, I want to be told when my order fills or is rejected even when I am not watching, so that I can respond promptly.

##### Acceptance Criteria (EARS Format)

- [ ] `WHEN an order reaches a terminal state, THE SYSTEM SHALL notify the customer with the instrument, side, quantity and outcome, unless the customer has disabled notifications or is actively viewing that order.`
- [ ] `WHEN several outcomes occur for the same order in quick succession, THE SYSTEM SHALL group them into one notification.`
- [ ] `IF a notification cannot be delivered, THEN THE SYSTEM SHALL NOT treat the customer as having been informed, and the order record SHALL remain the authoritative source.`

### Could Have Features

#### Feature: Customer-Visible Connection Diagnostics (REQ-505)

- **User Story:** As a Retail Self-Trader, I want to see why my updates are not live, so that I can tell whether the problem is mine or the platform's.

##### Acceptance Criteria (EARS Format)

- [ ] `WHERE live delivery is unavailable, THE SYSTEM SHALL indicate whether the cause is the customer's connection or a platform condition, to the extent it can distinguish them.`
- [ ] `THE SYSTEM SHALL state when it will next attempt to restore live delivery.`

### Won't Have (This Phase)

Live market depth and full order-book feeds, streaming charts, and delivery of another account's flow to a customer connection. See [Out of Scope](product-requirements.md#out-of-scope).

## Non-Functional Requirements

- **Performance:** An order state change is visible on a live-connected screen within 1 second at the 99th percentile from the platform recording it. Basis: matches the order-status target stated in [Order Lifecycle](product-requirements-order-lifecycle.md#non-functional-requirements) and is the figure the persona judges the product by.
- **Performance:** A lost connection, or a connection that has gone silent, is reflected as not live within the **delivery silence limit** defined in [the index's cross-cutting requirements](product-requirements.md#non-functional-requirements). The value is stated there and not repeated here.
- **Performance:** A resume completes and the view is labelled live again within 3 seconds of the connection returning. Basis: `[PROPOSED: pending eng confirmation]`.
- **Scalability (outcomes only):** Live delivery is sustained for 500,000 concurrently connected customers at the peak stated in the index, without degrading the delivery target above. Basis: derived from the scale assumption of roughly 200,000 daily active traders with allowance for multiple devices and peak concurrency; `[PROPOSED: pending eng confirmation]`.
- **Reliability:** Failure of live delivery never prevents order placement, amendment or withdrawal. Basis: the reference architecture explicitly retains a read and write path independent of the streaming path for exactly this reason.
- **Usability/Accessibility:** The live-or-not-live indication is conveyed by more than colour alone, so that it is perceivable without colour vision. Basis: the platform-wide accessibility bar stated in the index.
- **Security & Privacy (outcomes only):** A connection delivers data for exactly one authenticated account, and an operator connection delivers only what that operator is authorised to see.

## Detailed Feature Specification

### Feature: Honest Staleness Labelling (REQ-501) and Gapless Resume (REQ-503)

**Description:** This feature area's entire value is that a customer can trust the screen. That trust is not created by delivering updates quickly; it is created by the platform being reliably honest about the moments when it is not delivering them. The rules below therefore constrain what the platform is allowed to claim, more than what it is required to deliver.

**Business Rules:**

- **BR-RT-01 — Live is a claim, and it must be earned continuously.** The view may be labelled live only while updates are actually being received. Absence of an error is not evidence of liveness.
- **BR-RT-02 — Silence is a failure.** A connection that stays open but delivers nothing for longer than the delivery silence limit is treated exactly as a dropped connection.
- **BR-RT-03 — Resume always re-delivers state.** Every resume re-delivers full current state. The platform never attempts to replay only the changes it believes were missed, because it cannot know what the client actually received.
- **BR-RT-04 — Authoritative state wins.** Where re-delivered state differs from what the screen showed, the re-delivered state is applied. The client never merges or reconciles the two.
- **BR-RT-05 — Repeated delivery is harmless.** Applying the same change twice produces the same result as applying it once, so the platform may safely re-deliver rather than risk omitting.
- **BR-RT-06 — Degradation never removes capability.** Loss of live delivery downgrades the freshness of the view and nothing else. Placement, amendment and withdrawal remain available.
- **BR-RT-07 — One account per connection.** A connection carries data for exactly one account. Operator connections are separately authorised and separately recorded.
- **BR-RT-08 — Notifications are never authoritative.** A notification is a convenience. Every outcome it reports is independently visible in the order record, and an undelivered notification is never treated as the customer having been told.

**Feature-Specific Edge Cases:**

- Scenario: The connection remains open but the update source has stopped → Expected: The staleness threshold elapses, the view is marked not live, and re-establishment begins; the customer is not left watching a frozen screen labelled live.
- Scenario: A fill occurs entirely within a connection gap → Expected: The resume's state re-delivery shows the filled order, and the order's history shows when the fill occurred, so nothing is knowable only from the missed live message.
- Scenario: The customer has two devices and one is disconnected → Expected: The connected device continues receiving normally; the disconnected one labels itself not live independently.
- Scenario: A device sleeps across the market close and wakes the next morning → Expected: The resume delivers current state for the new day and states the period of staleness; yesterday's state is never presented as today's.
- Scenario: Live delivery fails platform-wide during a volatile session → Expected: Every affected screen falls back to periodic refresh with the not-live label, order placement continues to work, and the condition is raised to risk operations as a platform incident.

## Edge Cases

- [ ] The customer's device clock is wrong → Expected behavior: All times shown are platform times rather than device times, so a wrong device clock cannot make a current view appear stale or a stale view appear current.
- [ ] A customer opens many devices simultaneously → Expected behavior: Each is served independently up to a stated per-account connection limit, beyond which the oldest is closed with an explanation rather than silently.
- [ ] Live delivery resumes at the exact moment the periodic refresh is reading → Expected behavior: Both produce the same state and neither overwrites the other with older data.
- [ ] The staleness threshold elapses during a legitimately quiet period with no market activity → Expected behavior: The platform distinguishes "no changes to send" from "not connected" and does not label a healthy quiet connection as stale.
- [ ] An operator console loses live delivery while a square-off is in progress → Expected behavior: The console is marked not live, the square-off continues unaffected, and its outcome is recoverable from the stored record.

## Scope

scope: fullstack

**This feature area:** MVP Scope — Phase 1 for REQ-500 through REQ-503, because a trading screen that cannot say whether it is current is unsafe to release. REQ-504 is Should Have (Phase 2) and REQ-505 is Could Have (unscheduled).

Platform-wide phasing is defined once in the index — see [Timeline & Roadmap](product-requirements.md#timeline--roadmap).
