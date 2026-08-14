---
title: "Order, Position and Holding Platform for Retail Equity Broking"
status: draft
version: "1.0"
scope: fullstack
parts:
  - product-requirements-order-lifecycle.md
  - product-requirements-pre-trade-risk.md
  - product-requirements-advanced-orders.md
  - product-requirements-positions.md
  - product-requirements-holdings.md
  - product-requirements-realtime-updates.md
  - product-requirements-risk-operations.md
---

# Product Requirements Document: Order, Position and Holding Platform for Retail Equity Broking

> **Tech-Agnostic Rule:** applies to every file in this PRD, not just this one. This document describes what customers and operators need and why, never how it is built. Architecture, vendors and technology decisions belong in the High-Level and Low-Level Design documents.

## Contents

This PRD is split across multiple files. Read them in this order:

1. **This file** — Engineering Digest, Executive Summary, Problem Statement, Goals, Stakeholders, User Personas, cross-cutting requirements, scope, metrics, timeline, risks and open questions.
2. [Order Lifecycle](product-requirements-order-lifecycle.md) — placing, amending, withdrawing and following a regular equity order (`REQ-001`–`REQ-099`)
3. [Pre-Trade Risk & Authorisation](product-requirements-pre-trade-risk.md) — validation, affordability checking, depository authorisation, limits (`REQ-100`–`REQ-199`)
4. [Advanced Order Types](product-requirements-advanced-orders.md) — after-market, cover and bracket orders (`REQ-200`–`REQ-299`)
5. [Positions & Intraday P&L](product-requirements-positions.md) — live exposure, profit and loss, exit and conversion (`REQ-300`–`REQ-399`)
6. [Holdings & Settlement](product-requirements-holdings.md) — settled stock, sellable quantity, reconciliation (`REQ-400`–`REQ-499`)
7. [Realtime Updates & Degradation](product-requirements-realtime-updates.md) — live delivery, staleness, fallback (`REQ-500`–`REQ-599`)
8. [Risk Operations](product-requirements-risk-operations.md) — monitoring, blocks, square-off, limit administration (`REQ-600`–`REQ-699`)

## Validation Checklist

### CRITICAL GATES (Must Pass)

- [x] All required sections are complete across every file in the set
- [x] No clarification markers remain in any file
- [x] Domain Invariants Gate has been run and every item resolved as a feature, a non-functional requirement, or an explicit Out-of-Scope entry with a reason — see [Domain Invariants Gate](#domain-invariants-gate-outcome)
- [x] No Must-Have feature's acceptance criteria depend on an unresolved Open Question — see [Engineering Digest](#engineering-digest)
- [x] Problem statement is specific and measurable
- [x] Every feature has testable acceptance criteria in EARS format
- [x] Every primary user flow has a happy path, at least one alternate branch, and at least one error path
- [x] No contradictions between sections, and no duplication of the same requirement across acceptance criteria, business rules and user flows
- [x] No technology, architecture, vendor or implementation detail anywhere in the document set

### QUALITY CHECKS (Should Pass)

- [x] Problem is validated by evidence where evidence exists, and by a logged assumption where it does not — see [Reality-Check Gate Outcome](#reality-check-gate-outcome)
- [x] Context, problem and solution flow makes sense
- [x] Every persona has at least one user flow
- [x] MVP Scope, Future Scope and Out of Scope are mutually exclusive
- [x] Every non-functional requirement number carries a stated basis or a `[PROPOSED: pending eng confirmation]` marker
- [x] Every metric has corresponding tracking events, evidenced by the mapping table in [Tracking Requirements](#tracking-requirements)
- [x] No feature redundancy
- [x] Engineering Digest is populated and matches the detailed sections it summarises
- [x] Every part file links back to this index and this index links every part file
- [x] A new team member could understand this PRD without asking what a term means

---

## Engineering Digest

**Features at a glance:**

| ID | Feature | Priority | Phase | Owning file |
|---|---|---|---|---|
| REQ-001 | Order placement — buy and sell, four order types, two products, two validities | Must | 1 | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-002 | Order amendment | Must | 1 | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-003 | Order withdrawal | Must | 1 | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-004 | Order state machine and immutable history | Must | 1 | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-005 | Order book and trade book | Must | 1 | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-006 | Historical order and trade search | Should | 2 | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-007 | Repeat an earlier order | Could | — | [Order Lifecycle](product-requirements-order-lifecycle.md) |
| REQ-100 | Order parameter and eligibility validation | Must | 1 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-101 | Pre-trade affordability check | Must | 1 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-102 | Authoritative margin outcome and limit convergence | Must | 1 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-103 | Depository authorisation for delivery sell | Must | 1 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-104 | Per-account order rate and value limits | Must | 3 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-105 | Account trading block check | Must | 3 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-106 | Pre-commit requirement preview | Should | 2 | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-107 | Shortfall resolution prompt | Could | — | [Pre-Trade Risk](product-requirements-pre-trade-risk.md) |
| REQ-200 | After-market orders | Must | 3 | [Advanced Orders](product-requirements-advanced-orders.md) |
| REQ-201 | Cover orders | Must | 3 | [Advanced Orders](product-requirements-advanced-orders.md) |
| REQ-202 | Bracket orders | Must | 3 | [Advanced Orders](product-requirements-advanced-orders.md) |
| REQ-203 | Linked order presentation | Must | 3 | [Advanced Orders](product-requirements-advanced-orders.md) |
| REQ-204 | After-market order status visibility | Should | 3 | [Advanced Orders](product-requirements-advanced-orders.md) |
| REQ-205 | Re-arm a failed protective leg | Could | — | [Advanced Orders](product-requirements-advanced-orders.md) |
| REQ-300 | Live position calculation | Must | 2 | [Positions](product-requirements-positions.md) |
| REQ-301 | Unrealised and realised profit and loss | Must | 2 | [Positions](product-requirements-positions.md) |
| REQ-302 | Position exit | Must | 2 | [Positions](product-requirements-positions.md) |
| REQ-303 | Position traceability to trades | Must | 2 | [Positions](product-requirements-positions.md) |
| REQ-304 | Position product conversion | Should | 2 | [Positions](product-requirements-positions.md) |
| REQ-305 | Approaching-square-off warning | Should | 2 | [Positions](product-requirements-positions.md) |
| REQ-306 | Position-level charges estimate | Could | — | [Positions](product-requirements-positions.md) |
| REQ-400 | Holdings ledger | Must | 2 | [Holdings](product-requirements-holdings.md) |
| REQ-401 | Settled, unsettled and sellable quantity | Must | 2 | [Holdings](product-requirements-holdings.md) |
| REQ-402 | Holdings update from settlement | Must | 2 | [Holdings](product-requirements-holdings.md) |
| REQ-403 | End-of-day reconciliation | Must | 2 | [Holdings](product-requirements-holdings.md) |
| REQ-404 | Holdings history and cost basis detail | Should | 2 | [Holdings](product-requirements-holdings.md) |
| REQ-405 | Break resolution workflow | Should | 2 | [Holdings](product-requirements-holdings.md) |
| REQ-406 | Portfolio performance over time | Could | — | [Holdings](product-requirements-holdings.md) |
| REQ-500 | Live state delivery | Must | 1 | [Realtime Updates](product-requirements-realtime-updates.md) |
| REQ-501 | Honest staleness labelling | Must | 1 | [Realtime Updates](product-requirements-realtime-updates.md) |
| REQ-502 | Fallback to periodic refresh | Must | 1 | [Realtime Updates](product-requirements-realtime-updates.md) |
| REQ-503 | Gapless resume | Must | 1 | [Realtime Updates](product-requirements-realtime-updates.md) |
| REQ-504 | Order outcome notifications | Should | 2 | [Realtime Updates](product-requirements-realtime-updates.md) |
| REQ-505 | Customer-visible connection diagnostics | Could | — | [Realtime Updates](product-requirements-realtime-updates.md) |
| REQ-600 | Cross-account flow monitoring | Must | 3 | [Risk Operations](product-requirements-risk-operations.md) |
| REQ-601 | Account trading block | Must | 3 | [Risk Operations](product-requirements-risk-operations.md) |
| REQ-602 | Forced square-off | Must | 3 | [Risk Operations](product-requirements-risk-operations.md) |
| REQ-603 | Limit administration | Must | 3 | [Risk Operations](product-requirements-risk-operations.md) |
| REQ-604 | Operator action audit | Must | 3 | [Risk Operations](product-requirements-risk-operations.md) |
| REQ-605 | Break and exception queue | Should | 3 | [Risk Operations](product-requirements-risk-operations.md) |
| REQ-606 | Configurable alert rules | Could | — | [Risk Operations](product-requirements-risk-operations.md) |

48 requirements in total: 32 Must-Have, 10 Should-Have, 6 Could-Have. 13 Must-Haves fall in Phase 1.

**Hard numbers:**

| Figure | Target | Sourcing |
|---|---|---|
| Registered accounts | 1,000,000 | Agreed scale profile for a mid-size Indian retail broker |
| Daily active traders | 200,000 | Agreed scale profile |
| Peak order rate | 3,000–5,000 orders per second in the first minutes after open | Agreed scale profile; `[PROPOSED: pending eng confirmation]` |
| Peak concurrent live connections | 500,000 | Agreed scale profile, allowing for multiple devices per trader; `[PROPOSED: pending eng confirmation]` |
| Platform services on the order write path | 3 ms at the 99th percentile | The reference architecture's internal budget, adopted as the binding engineering target at iteration 3, replacing the previous customer-perceived figure of 500 ms |
| Order status visible on screen | 1 second at the 99th percentile | Persona expectation that confirmation feels immediate |
| Pre-trade check set | 1 ms at the 99th percentile, no synchronous external call | Must fit inside the 3 ms write-path budget; replaces the previous 150 ms figure, which assumed a reservation round trip that no longer occurs |
| Limit staleness bound | 30 seconds | Beyond it the displayed limit is marked stale and raised to operations, but trading continues; `[PROPOSED: pending eng confirmation]` |
| Affordability check divergence from the authority | Below 1% of orders passing the platform check, monthly | The check's only justification is being usually right; `[PROPOSED: pending eng confirmation]` |
| Position reflects an executed trade | 2 seconds at the 99th percentile | Persona reads positions to make an exit decision within seconds; `[PROPOSED: pending eng confirmation]` |
| Sellable quantity reflects an execution | 2 seconds | The same figure gates the next sell order, so lag permits an oversell; `[PROPOSED: pending eng confirmation]` |
| Protective leg released after entry fill | 2 seconds at the 99th percentile | The position is unprotected for this whole interval; `[PROPOSED: pending eng confirmation]` |
| Stale view detected and labelled | 5 seconds | How long a customer might reasonably act on an unchanging screen during volatility; `[PROPOSED: pending eng confirmation]` |
| Unrealised P&L price staleness limit | 5 seconds | `[PROPOSED: pending eng confirmation]` |
| Account block effective | 1 second from confirmation | The interval is exposure the firm has decided to stop carrying; `[PROPOSED: pending eng confirmation]` |
| Order write path availability | 99.95% of market hours per month | An unavailable write path during market hours prevents a customer exiting a position |
| Platform read path availability | 99.9% of market hours per month | Lower consequence than the write path; `[PROPOSED: pending eng confirmation]` |
| Order release retry window | 30 seconds | `[PROPOSED: pending eng confirmation]` |
| Queued after-market orders released | within 60 seconds of session open | `[PROPOSED: pending eng confirmation]` |

**Must-Haves with unresolved dependencies:**

None outstanding. The one entry this table previously carried — `REQ-101` and `REQ-102` depending on an unevidenced per-order reservation capability — was resolved at iteration 3 by investigation rather than by assumption, and both requirements were rewritten accordingly. See [EB-03](#estimation-blockers) and [R-10](#risks) for the resolution records.

The two blocking Open Questions (`OQ-01` sell-before-settlement, `OQ-03` square-off schedule) gate Phase 2 and Phase 3 respectively; no Phase 1 Must-Have depends on either.

**Estimation Blockers (see full section below):**

1. No target dates agreed for any phase.
2. The exact regulatory record-keeping retention period is not confirmed by compliance.
3. ~~Whether a per-order reservation capability exists.~~ **Resolved at iteration 3** — it does not; `REQ-101` and `REQ-102` were rewritten. No longer a blocker.
4. Sell-before-settlement policy is undecided and materially changes the sellable-quantity rules.
5. Intraday square-off schedule and its per-segment variation are undecided.
6. Charges and brokerage computation is owned elsewhere and its availability to this platform is unconfirmed.

---

## Executive Summary

This platform lets a retail customer buy and sell listed Indian equities and see, at any moment, exactly what they own, what they are exposed to, and what every order they placed actually did. It covers the write path from order entry through pre-trade risk checks to the exchange, the read path back to the customer's screen in real time, and the derived views of intraday positions and settled holdings — together with the internal console the firm's risk desk uses to watch that flow and intervene in it. It is being built greenfield: no order service exists today, so the first customer order cannot be placed at all until this ships. The measure of success is not feature count but trustworthiness: an order is accepted exactly once, a displayed number is either current or is labelled as not current, the buying power a customer is shown is never presented as more certain than it is, and no delivery of shares leaves a customer's account without their authorisation. The platform holds none of the customer's money at any point — affordability is decided by the order routing partner's risk system, and the platform's obligation is to predict that decision well and report it honestly.

## Problem Statement

### Context

The firm is standing up a new retail equity broking business for the Indian market. Customers will be onboarded, funded and given market data by systems that exist or are being procured separately. What does not exist is any means of turning a customer's intention to trade into an order at the exchange, or of telling that customer afterwards what happened. Every other part of the proposition — the app, the funding journey, the research content — terminates in a button that currently has nothing behind it.

### Problem

Without this platform the firm cannot transact at all: a customer cannot place an order, cannot see an order, cannot know their exposure, and cannot sell what they own. There is no partial version of this problem and no workaround available to the customer.

The consequences of building it badly are more specific than the consequences of not building it, and they are what the requirements in this document are shaped around:

- **A double-placed order** costs the customer real money and is the single most common failure customers report about broking apps during volatile sessions, when they retry a request that appeared to hang.
- **Buying power that does not match reality** — a displayed limit that is stale, or an affordability answer that the market then contradicts — generates support contacts that are expensive to diagnose, because the customer cannot see why the two figures differ.
- **A stale screen that looks live** causes a customer to act on a price or a position that has already changed. This is a trust failure rather than a display bug: it is indistinguishable from the platform lying.
- **An unprotected multi-leg position** — a cover or bracket order whose protective leg never reached the market — leaves the customer exposed in exactly the situation they explicitly paid attention to avoid.
- **An overstated sellable quantity** lets a customer sell shares they cannot deliver, which becomes a settlement failure and a cost and regulatory obligation for the firm rather than the customer.

### Why Now

The business cannot open without it. The Indian retail broking market has also moved to a shorter settlement cycle, which makes the distinction between settled and unsettled stock a live daily concern for ordinary customers rather than a back-office detail, and raises the cost of getting the sellable-quantity rules wrong.

### Reality-Check Gate Outcome

| Question | Finding |
|---|---|
| **Demand reality** | Not applicable in the usual sense: this is table stakes for a broking business rather than a discretionary product bet. The demand evidence is that no broking business operates without it. Logged as [Assumption A-01](#assumptions) rather than presented as researched demand. |
| **Status quo** | Prospective customers currently trade through an existing broker. The switching cost is low and the comparison is direct, so this platform is judged against products customers already use daily. |
| **Desperate specificity** | The customer who needs this most is the active intraday trader, for whom a second of staleness or a failed exit is an immediate loss. Requirements are calibrated to that customer; the occasional investor is served by the same platform at lower stress. |
| **Narrowest wedge** | Phase 1: one customer places, sees, amends and withdraws one regular equity order and knows its true status at all times. This exercises the whole write path, the exchange interaction and the live read path without any derived view. |
| **Direct observation** | The failure modes listed under Problem are drawn from the reference architecture's explicit design concerns and from the vendor order-status model supplied as input, not from observed customer research. No customer research has been conducted. Logged as [Assumption A-02](#assumptions) and [OQ-06](#open-questions). |
| **Future-fit** | The order, position and holding model is stable across decades of market structure change. The specific settlement cycle and authorisation mechanism are not, which is why both are expressed as behaviours rather than as fixed durations or mechanisms. |

## Goals

### Product Goals

1. A customer can place, amend, withdraw and follow an equity order with complete confidence that what the screen says is what is true.
2. A customer always knows the difference between what they own, what they can sell right now, and why those differ.
3. A customer's money is never held against an order that can no longer use it.
4. A customer who asked for downside protection has it in the market, or is told plainly that they do not.
5. The firm's risk desk can see its own order flow as it happens and stop an account within seconds.
6. Every order, every state change and every operator intervention is reconstructable afterwards from an immutable record.

### Non-Goals

- Becoming a market data or research product. Charts, watchlists and depth are explicitly not what this platform is for.
- Matching orders. The platform routes to the exchange; it never forms its own book.
- Owning the customer's cash. Balances, funding and settlement obligations belong to the firm's funds and back-office systems.
- Serving institutional, algorithmic or proprietary trading flows. The design target is a retail customer using a screen.
- Optimising for the lowest possible latency at any cost. The target is fast enough that a retail customer never perceives the platform as the reason a trade was missed.

## Stakeholders

| Stakeholder | Role | Interest / Stake | Approval Needed? |
|---|---|---|---|
| Head of Retail Broking | Product sponsor | The business cannot open without this; owns scope and phase priority | Yes |
| Head of Risk | Risk owner | Accountable for exposure the platform permits and for the intervention tools in Phase 3 | Yes |
| Head of Compliance | Regulatory owner | Accountable for record retention, depository authorisation and reconciliation obligations | Yes |
| Chief Technology Officer | Delivery owner | Owns feasibility, the scale targets and the phase sequencing | Yes |
| Operations / Back Office Lead | Downstream consumer | Owns end-of-day reconciliation and the break queue this platform feeds | Yes |
| Customer Support Lead | Downstream consumer | Every ambiguity in this document becomes a support contact | No |
| Retail customers | End users | Represented rather than consulted; no customer research has been conducted — see [OQ-06](#open-questions) | No |

## User Personas

These two personas are shared across every feature file. Each feature file states its own relationship to them rather than restating them.

### Primary Persona: Retail Self-Trader

- **Demographics:** Individual retail investor or active trader, typically 25–55, trading their own money from a phone or a laptop. Comfortable with a trading app but not with market microstructure. Ranges from someone placing a handful of delivery orders a month to an intraday trader placing dozens of orders a day.
- **Goals:** Get into and out of a position at the price they intended. Know their exposure and their profit or loss at a glance. Never be surprised by their own account.
- **Pain Points:** Screens that freeze without saying so during exactly the volatile minutes that matter. Orders that appear to fail and then turn out to have been placed twice. Buying power shown as a number that turns out not to be current. Being told an order was rejected without being told why in language they can act on. Discovering after the fact that a stop-loss was never actually working.
- **Formal User Stories:**
  - As a Retail Self-Trader, I want to place a buy or sell order and know immediately that it was accepted exactly once, so that I never place the same trade twice by retrying.
  - As a Retail Self-Trader, I want to see the true current status of every order I have placed, so that I can decide whether to wait, amend or withdraw.
  - As a Retail Self-Trader, I want to be told when my screen is no longer live, so that I never act on a number that has stopped being true.
  - As a Retail Self-Trader, I want the buying power I am shown to be current, and labelled with its age when it is not, so that I can trust the number I am deciding on.
  - As a Retail Self-Trader, I want to know exactly how many shares I can sell today and why that differs from what I own, so that I am not rejected at the point of selling.
  - As a Retail Self-Trader, I want a stop-loss attached to my entry to be genuinely working in the market, so that my downside is actually limited rather than merely intended.

### Secondary Persona: Risk & Compliance Operator

- **Demographics:** Internal staff on the firm's risk or compliance desk. Deep domain knowledge, works from a desktop console throughout the trading session, often watching several conditions at once. Accountable to the firm and to the regulator rather than to any individual customer.
- **Goals:** See a developing problem before it becomes a loss. Stop an account within seconds when it must be stopped. Be able to justify every intervention afterwards.
- **Pain Points:** Consoles that show a number without showing whether it is current. Interventions that succeed partially, leaving it unclear whether a block is actually in force. Exceptions that are discovered by chance rather than surfaced. Actions that cannot be justified afterwards because no reason was captured at the time.
- **Formal User Stories:**
  - As a Risk & Compliance Operator, I want to watch order flow across all accounts as it happens, so that I can intervene before a problem becomes a loss.
  - As a Risk & Compliance Operator, I want to block an account from trading in one action and know with certainty that the block is in force, so that I am never mistaken about whether exposure has stopped.
  - As a Risk & Compliance Operator, I want intraday exposure squared off with a recorded outcome for every position, so that nothing is left carried past the session unnoticed.
  - As a Risk & Compliance Operator, I want every exception in one worklist, so that nothing is left to be noticed by chance.
  - As a Risk & Compliance Operator, I want every action I take recorded with its reason, so that an intervention is defensible after the fact.

---

## User Flows

Every flow lives in the feature file that owns it, with its happy path, alternate branches and error paths in full. This table is an index into them, not a restatement.

| Flow | Persona | Owning file |
|---|---|---|
| Place a regular equity order | Retail Self-Trader | [Order Lifecycle](product-requirements-order-lifecycle.md#flow-1-place-a-regular-equity-order) |
| Amend a working order | Retail Self-Trader | [Order Lifecycle](product-requirements-order-lifecycle.md#flow-2-amend-a-working-order) |
| Withdraw a working order | Retail Self-Trader | [Order Lifecycle](product-requirements-order-lifecycle.md#flow-3-withdraw-a-working-order) |
| Review the order book and trade book | Retail Self-Trader, Operator | [Order Lifecycle](product-requirements-order-lifecycle.md#flow-4-review-the-order-book-and-trade-book) |
| Pre-trade check on a buy order | Retail Self-Trader | [Pre-Trade Risk](product-requirements-pre-trade-risk.md#flow-1-pre-trade-check-on-a-buy-order) |
| Delivery sell with depository authorisation | Retail Self-Trader | [Pre-Trade Risk](product-requirements-pre-trade-risk.md#flow-2-delivery-sell-with-depository-authorisation) |
| Keeping the customer's buying power honest | Retail Self-Trader | [Pre-Trade Risk](product-requirements-pre-trade-risk.md#flow-3-keeping-the-customers-buying-power-honest) |
| Place and release an after-market order | Retail Self-Trader | [Advanced Orders](product-requirements-advanced-orders.md#flow-1-place-and-release-an-after-market-order) |
| Place a cover order | Retail Self-Trader | [Advanced Orders](product-requirements-advanced-orders.md#flow-2-place-a-cover-order) |
| Place a bracket order | Retail Self-Trader | [Advanced Orders](product-requirements-advanced-orders.md#flow-3-place-a-bracket-order) |
| View live positions | Retail Self-Trader | [Positions](product-requirements-positions.md#flow-1-view-live-positions-during-the-trading-day) |
| Exit a position | Retail Self-Trader | [Positions](product-requirements-positions.md#flow-2-exit-a-position) |
| Convert a position between product types | Retail Self-Trader | [Positions](product-requirements-positions.md#flow-3-convert-a-position-between-product-types) |
| View holdings | Retail Self-Trader | [Holdings](product-requirements-holdings.md#flow-1-view-holdings) |
| Sell from holdings | Retail Self-Trader | [Holdings](product-requirements-holdings.md#flow-2-sell-from-holdings) |
| End-of-day reconciliation | Operator | [Holdings](product-requirements-holdings.md#flow-3-end-of-day-reconciliation) |
| Receive live updates during a session | Both | [Realtime Updates](product-requirements-realtime-updates.md#flow-1-receive-live-updates-during-a-session) |
| Resume after an interruption | Both | [Realtime Updates](product-requirements-realtime-updates.md#flow-2-resume-after-an-interruption) |
| Be notified of an order outcome while away | Retail Self-Trader | [Realtime Updates](product-requirements-realtime-updates.md#flow-3-be-notified-of-an-order-outcome-while-away-from-the-screen) |
| Monitor live order flow across accounts | Operator | [Risk Operations](product-requirements-risk-operations.md#flow-1-monitor-live-order-flow-across-accounts) |
| Block an account from trading | Operator | [Risk Operations](product-requirements-risk-operations.md#flow-2-block-an-account-from-trading) |
| Force square-off of intraday exposure | Operator | [Risk Operations](product-requirements-risk-operations.md#flow-3-force-square-off-of-intraday-exposure) |
| Administer per-account limits | Operator | [Risk Operations](product-requirements-risk-operations.md#flow-4-administer-per-account-limits) |

## Functional Requirements

Every feature's user story and EARS acceptance criteria live in the feature file that owns it. The [Engineering Digest](#engineering-digest) table above is the complete index of the 48 requirements with their priority, phase and owning file. Nothing is restated here.

## Non-Functional Requirements

Feature-specific targets live with their features. The requirements below are cross-cutting and apply to the whole platform.

- **Performance:** Every customer-facing read view loads within 2 seconds at the 95th percentile under the peak load stated in the [Engineering Digest](#engineering-digest). Basis: `[PROPOSED: pending eng confirmation]`.
- **Freshness — two distinct limits.** The platform has two independent staleness limits. They are defined once here and referred to by name everywhere else; they are not one limit applied twice, and they may be tuned independently.
  - **Price staleness limit — 5 seconds.** The maximum age of an instrument's latest traded price for which a derived figure (unrealised profit or loss, current value) may still be displayed as current. Beyond it the derived figure is marked unavailable rather than shown. Consumed by `REQ-301` and `REQ-400`. Basis: `[PROPOSED: pending eng confirmation]`.
  - **Delivery silence limit — 5 seconds.** The maximum interval without any delivered update before a live view must stop describing itself as live, whether or not the connection appears open. Consumed by `REQ-501` and `REQ-503`. Basis: how long a customer might reasonably act on an unchanging screen during volatility; `[PROPOSED: pending eng confirmation]`.
  - The two currently carry the same value. That is a coincidence of their independent derivations, not a shared constant, and a change to one does not imply a change to the other.
- **Reliability/Availability:** The platform read path is available 99.9% of market hours per month, and the order write path 99.95%, measured monthly. Basis: the write path carries the higher target because its unavailability prevents a customer exiting a position, which is a direct financial loss rather than an inconvenience; both figures are `[PROPOSED: pending eng confirmation]`.
- **Reliability:** Loss of any single non-essential capability — live delivery, notifications, the operator console — never prevents a customer placing, amending or withdrawing an order. Basis: the reference architecture explicitly preserves an order path independent of the streaming path for this reason.
- **Usability/Accessibility:** The customer-facing surfaces meet WCAG 2.2 Level AA, and every state that matters to a trading decision — live or not live, protected or unprotected, sellable or not sellable — is conveyed by more than colour alone. Basis: WCAG 2.2 AA is the prevailing accessibility bar for consumer financial services; the colour requirement follows from the persona's reliance on at-a-glance state.
- **Usability:** Every rejection and every block presented to a customer states a reason in language the customer can act on, without requiring knowledge of market microstructure. Basis: derived from the persona's stated pain point and from the support-contact cost noted in the Problem Statement.
- **Security & Privacy (outcomes only):** A customer can see and act on only their own orders, positions and holdings. Order placement requires a second authentication factor for the trading session. Operator access to any customer's data is recorded. Authority to view, to block, to square off and to change limits are granted separately.
- **Scalability (outcomes only):** The platform sustains 1,000,000 registered accounts, 200,000 daily active traders, a peak of 3,000–5,000 orders per second in the minutes after market open, and 500,000 concurrent live connections, without breaching the targets above. Basis: the agreed scale profile; peak figures are `[PROPOSED: pending eng confirmation]`.
- **Compliance:** The platform operates under Indian securities market regulation. Orders, trades, state changes, depository authorisations, reconciliation outcomes and operator actions are retained and remain readable for the full regulatory record-keeping period, and cannot be altered or deleted within it. The exact period is unconfirmed — see [EB-02](#estimation-blockers).
- **Compliance:** All customer, order, position and holding data is stored and processed within India, with no cross-border replication of personal or trading data. Basis: standing expectation for Indian regulated financial data.
- **Compliance:** Personal data is processed under India's Digital Personal Data Protection Act: a lawful basis for each processing purpose, purpose limitation, breach notification, and the customer's rights over their own personal data.

## Detailed Feature Specifications

Business rules and feature-specific edge cases live with their features:

| Specification | Owning file |
|---|---|
| Order state, sequencing, idempotency and rejection attribution (BR-OL-01…08) | [Order Lifecycle](product-requirements-order-lifecycle.md#detailed-feature-specification) |
| Advisory affordability, fail-closed versus fail-open checks, authorisation coverage (BR-PT-01…08) | [Pre-Trade Risk](product-requirements-pre-trade-risk.md#detailed-feature-specification) |
| Linked-order legs, protective-leg obligations, queue-time versus release-time checks (BR-AO-01…08) | [Advanced Orders](product-requirements-advanced-orders.md#detailed-feature-specification) |
| Position derivation, reversal splitting, staleness visibility (BR-PS-01…08) | [Positions](product-requirements-positions.md#detailed-feature-specification) |
| Sellable-quantity exactness, depository authority, reconciliation outcomes (BR-HD-01…08) | [Holdings](product-requirements-holdings.md#detailed-feature-specification) |
| Liveness claims, resume semantics, degradation limits (BR-RT-01…08) | [Realtime Updates](product-requirements-realtime-updates.md#detailed-feature-specification) |
| Block certainty, square-off accounting, operator authority (BR-RO-01…08) | [Risk Operations](product-requirements-risk-operations.md#detailed-feature-specification) |

## Edge Cases

Feature-specific edge cases live in their feature files. The cases below cut across features and belong to no single one.

- [ ] The exchange session ends while orders, fills and position updates are all still in flight → Expected behavior: The day is closed off only once every in-flight item has reached a recorded outcome; any item that has not is reported as an exception rather than assumed resolved.
- [ ] A customer's authenticated session expires mid-order → Expected behavior: An order already accepted proceeds on its own terms and remains visible on re-authentication; an order not yet accepted is not placed.
- [ ] The firm's funds system, the depository and the exchange are simultaneously unreachable → Expected behavior: Order placement fails closed with a stated reason, existing orders continue to be tracked from stored state, and the condition is raised as a platform incident to risk operations.
- [ ] The same customer acts from two devices at the same time on the same order → Expected behavior: Both devices converge on the same authoritative state; neither device's view silently wins over the other.
- [ ] A trading holiday, an early close or an unscheduled market halt occurs → Expected behavior: Every session-dependent behaviour — order acceptance, after-market queueing, square-off, day-order expiry, conversion windows — follows the actual session for that day rather than a nominal schedule.
- [ ] A customer's account is closed while they hold open positions and unsettled stock → Expected behavior: Existing obligations remain visible and reconcilable; closure never deletes or hides an open obligation.
- [ ] The platform is restarted during market hours → Expected behavior: No accepted order is lost, every account's limit is re-established from the authority rather than carried over from before the restart, and every screen reflects its true liveness state on reconnection.

---

## MVP Scope

**Phase 1 delivers:** a retail customer can place, amend, withdraw and follow a regular equity cash order on NSE or BSE, in delivery or intraday product, using market, limit, stop-loss limit or stop-loss market order types, with day or immediate-or-cancel validity — through a responsive web trading application whose screen is always either live or explicitly labelled as not live.

Included: `REQ-001`–`REQ-005` (order lifecycle), `REQ-100`–`REQ-103` (validation, affordability check, limit convergence, depository authorisation), `REQ-500`–`REQ-503` (live delivery, staleness labelling, fallback, gapless resume).

Minimum non-functional bar for launch: the order write path availability target, the order commit and order status latency targets, WCAG 2.2 Level AA on the customer surfaces, second-factor authentication for the trading session, Indian data residency, and the full immutable audit record for orders and state changes.

## Future Scope

**Phase 2 — portfolio views:** `REQ-300`–`REQ-305` (positions, profit and loss, exit, conversion, square-off warning), `REQ-400`–`REQ-405` (holdings, sellable quantity, settlement, reconciliation, break resolution), `REQ-006` (historical search), `REQ-106` (requirement preview), `REQ-504` (outcome notifications).

**Phase 3 — advanced orders and risk operations:** `REQ-200`–`REQ-204` (after-market, cover and bracket orders, linked presentation, queued visibility), `REQ-600`–`REQ-605` (monitoring, block, square-off, limits, operator audit, break queue), `REQ-104` and `REQ-105` (rate and value limits, block enforcement).

**Unscheduled Could-Haves:** `REQ-007`, `REQ-107`, `REQ-205`, `REQ-306`, `REQ-406`, `REQ-505`, `REQ-606`.

## Out of Scope

Deliberate exclusions with no current plan to build them in this programme:

| Excluded | Reason |
|---|---|
| Derivatives (equity futures and options) and their margin model | A distinct risk domain — span and exposure margin, lot and expiry handling, physical settlement — that would roughly double the pre-trade and position complexity before the equity path is proven. |
| Currency, commodity, securities lending and borrowing, mutual fund and public issue order types | Each carries its own order model, session structure and settlement mechanics; none is required for the retail equity proposition. |
| Multi-leg exchange strategy orders, spread orders and auction orders | Institutional and strategy-trading constructs outside the retail persona this platform serves. |
| Corporate action processing on holdings (bonus, split, merger, dividend) | Real and unavoidable eventually, but a batch-processing domain distinct from order placement; explicitly deferred to its own workstream and named here so it is not assumed included. |
| Pledging and unpledging of holdings for margin | Depends on collateral valuation and haircut rules that this platform does not own. |
| Charges, brokerage, tax and levy computation | Owned by the firm's back-office and billing systems; this platform shows an estimate at most (`REQ-306`) and never computes a settled amount. |
| Funding journeys — adding money to a trading account, and withdrawing it | A separate customer journey with its own payment-provider, bank-mandate and settlement-timing concerns. This platform reads a customer's available limit and checks orders against it; it never moves money in or out, and never holds any. `REQ-107` links out to this journey rather than implementing it. Named explicitly because a funding capability exists adjacent to this platform and would otherwise be assumed included. |
| Order placement by a dealer or relationship manager on a customer's behalf | The on-behalf-of authorisation model was explicitly excluded from the persona set for this delivery. |
| Proprietary and firm-account trading flows | Different risk limits and reporting obligations from customer orders; not part of the retail proposition. |
| Live market depth, streaming charts, indicators and watchlists | A market-data product rather than an order product, depending on a feed this platform does not own. |
| Native mobile applications | The responsive web application serves mobile browsers; a native build adds a second platform's release and review cycle without changing what the platform does. |
| Market abuse surveillance | A compliance-analytics domain distinct from operational risk intervention. |
| Order matching | The platform routes to the exchange and never forms its own book. |
| Basket orders — submitting several orders as one instruction | A convenience layer over placement whose value depends on a breadth of instruments and strategies this delivery does not cover, and whose partial-failure semantics (some legs accepted, some rejected) are a distinct problem from single-order placement. |
| Cross-segment and cross-instrument margin netting | Depends on a unified margin model spanning segments this delivery excludes. Netting within a single instrument and product is in scope and specified in `REQ-101`. |
| Automated risk action taken without an operator decision, beyond the scheduled intraday square-off | Automated intervention on a customer's account without a human decision requires a risk-policy mandate the firm has not established. Every other intervention in `REQ-601` and `REQ-602` is operator-initiated and operator-attributed by design. |

## Estimation Blockers

| # | What can't be sized yet | Why | Owner | Needed by |
|---|---|---|---|---|
| EB-01 | Every phase's duration and target date | No dates have been agreed; the roadmap below is sequenced but not scheduled | Head of Retail Broking with Chief Technology Officer | Before Phase 1 planning begins |
| EB-02 | Retention period and immutability standard for order, trade and operator records | Compliance has not confirmed the applicable period, and it determines the storage and archival obligation across every feature area | Head of Compliance | Before Phase 1 design |
| EB-03 | **RESOLVED at iteration 3.** Whether a per-order reserve and release capability exists | It does not. Investigation established that the order routing partner computes margin and blocks it within its own risk system at submission, exposing margin computation and a limits read but no reservation primitive. `REQ-101` and `REQ-102` were rewritten to an advisory-check model with the routing partner as the authority, and `BR-PT-01` was replaced. The change was authorised explicitly rather than accommodated. No longer blocking | Resolved — Chief Technology Officer | Closed |
| EB-04 | Sell-before-settlement policy | Materially changes the sellable-quantity rules in `REQ-401` and the risk the firm carries; see [OQ-01](#open-questions) | Head of Risk | Before Phase 2 design |
| EB-05 | Intraday square-off schedule, including per-exchange and early-close variation | Determines `REQ-602` and `REQ-305`; a schedule that varies by segment is a materially larger build than a single daily time | Head of Risk | Before Phase 3 design |
| EB-06 | Availability and shape of charges and brokerage data | Determines whether `REQ-306` is buildable at all | Operations Lead | Before Phase 2 planning |
| EB-07 | Depository authorisation model in force: standing mandate as default, or per-transaction authorisation as default | Changes the shape of the delivery-sell journey in `REQ-103` and how often a customer is interrupted | Head of Compliance | Before Phase 1 design |
| EB-08 | Alert thresholds and operator authority levels for `REQ-600`, `REQ-601` and `REQ-603` | The features are specified but their configured values are a risk-policy decision, not an engineering one | Head of Risk | Before Phase 3 design |

---

## Success Metrics / Business Metrics

### Key Performance Indicators

- **Adoption:** 60% of funded accounts place at least one order within 30 days of funding. Basis: `[PROPOSED: pending eng confirmation]` — no comparable internal baseline exists for a greenfield platform.
- **Engagement:** Median of 4 orders per active trader per week by the end of Phase 2. Basis: `[PROPOSED: pending eng confirmation]`.
- **Quality — placement integrity:** Zero duplicate orders attributable to customer retry, measured as duplicates per million orders. Basis: this is the failure the idempotency requirement exists to prevent, so the target is absolute rather than proportional.
- **Quality — buying power honesty:** Zero occurrences of an available limit displayed as current while older than the limit staleness bound, measured daily. Basis: absolute, for the same reason as placement integrity — it is a correctness property, not a performance expectation.
- **Quality — affordability accuracy:** Below 1% of orders that pass the platform's affordability check are subsequently rejected for margin by the authority, measured monthly. Basis: the check's only justification is being usually right; see `REQ-102`.
- **Quality — protective leg integrity:** 99.9% of cover and bracket orders have a working protective leg within the stated interval of their entry fill; every exception is individually reported. Basis: `[PROPOSED: pending eng confirmation]`.
- **Quality — honest staleness:** Zero occurrences of a view labelled live while not receiving updates, measured by client-reported liveness against server-side delivery records. Basis: absolute, for the same reason as placement integrity.
- **Quality — rejection comprehensibility:** Support contacts about "why was my order rejected" below 0.5% of rejections by the end of Phase 2. Basis: `[PROPOSED: pending eng confirmation]`.
- **Quality — reconciliation:** 100% of trading days have exactly one recorded reconciliation outcome; unresolved breaks older than 2 trading days trend to zero. Basis: the daily-outcome figure is absolute; the ageing target is `[PROPOSED: pending eng confirmation]`.
- **Business impact:** Order placement success rate — orders accepted and released as a proportion of commits that passed validation — above 99.5%. Basis: `[PROPOSED: pending eng confirmation]`.

**Baselines.** This platform is greenfield, so no baseline exists for any adoption, engagement or quality figure above. Phase 1 production data establishes the baseline. Every adoption and engagement target stated here is therefore provisional until that data exists, and the Phase 2 targets must be re-set against the observed Phase 1 baseline rather than treated as agreed. The absolute quality targets — zero duplicate orders, zero stale limits shown as current, zero views falsely labelled live — are exempt from this, because they are correctness properties rather than performance expectations and their target is zero regardless of what is observed.

### Guardrail Metrics

The KPIs above measure whether the platform is succeeding. The guardrails below protect what must not degrade while pursuing them. A release that improves any KPI while breaching any guardrail has not succeeded.

| Guardrail | Bound | Why it is a guardrail |
|---|---|---|
| Order commit latency | Must not exceed the stated 99th-percentile target, and must not regress release over release | Adoption can be pursued by adding steps and checks to the order path; this stops that being invisible |
| Order status latency | Must not exceed the stated 99th-percentile target | The whole trustworthiness proposition degrades quietly if status delivery slows |
| Order rejection rate | Must not rise release over release, excluding rises attributable to a stated limit or policy change | Tightening validation to reduce downstream errors can silently make the product unusable |
| Affordability check divergence | Must not exceed 1% of orders passing the check | A drifting local margin calculation degrades silently; only a measured divergence rate catches it |
| Limit refresh failures | Zero sustained periods beyond the staleness bound across many accounts | A platform-wide refresh stall is invisible to any single customer and can only be caught in aggregate |
| Views falsely labelled live | Zero, sustained | Optimising delivery throughput must never be achieved by relaxing the liveness claim |
| Unprotected linked orders | Must not rise as advanced-order volume grows | Protective-leg arming must scale with adoption rather than degrade under it |
| Support contact rate per thousand orders | Must not rise release over release | A composite catch for degradations no single metric above expresses |

### Tracking Requirements

Every KPI above maps to at least one event below.

| Event | Properties | Purpose |
|---|---|---|
| `order_commit_attempted` | account, order reference, instrument, side, product, order type, validity, quantity, price, timestamp | Denominator for placement integrity and order placement success rate; input to engagement |
| `order_commit_deduplicated` | account, order reference, original order identifier, timestamp | Numerator for placement integrity — proves retries were absorbed rather than duplicated |
| `order_accepted` | account, order identifier, exchange order number, latency from commit, timestamp | Order placement success rate; order commit latency target |
| `order_rejected` | account, order identifier, rejecting party, reason code, reason text, stage of rejection, timestamp | Rejection comprehensibility; operator rejection-reason breakdown |
| `order_state_changed` | order identifier, previous state, new state, sequence, source, timestamp | Order status latency target; audit reconstruction |
| `trade_executed` | account, order identifier, exchange trade reference, quantity, price, timestamp | Engagement; position and holding derivation; order-to-trade ratio |
| `affordability_check_evaluated` | account, order identifier, calculated requirement, limit compared against, age of that limit, outcome, timestamp | Denominator for affordability accuracy; evidences that the check ran against a limit of known age |
| `affordability_check_diverged` | account, order identifier, platform outcome, authority outcome, authority reason, timestamp | Numerator for affordability accuracy and its guardrail — every case where the platform said yes and the authority said no |
| `account_limit_refreshed` | account, available limit, time obtained, age of previous value, timestamp | Buying power honesty; limit refresh failure guardrail |
| `account_limit_stale` | account, age at detection, timestamp | Any occurrence beyond the staleness bound is a defect signal |
| `protective_leg_reported_working` | account, linked order identifier, leg type, partner report time, timestamp | Protective leg integrity — the partner arms the leg, so this records its report rather than our action |
| `protective_leg_unprotected` | account, linked order identifier, leg type, reason, timestamp | Protective leg integrity — exception count |
| `view_liveness_changed` | account, surface, live or not live, cause, duration of prior state, timestamp | Honest staleness — reconciled against server-side delivery records |
| `delivery_gap_detected` | account, connection reference, gap duration, timestamp | Honest staleness; live delivery reliability |
| `account_funded_first_order` | account, days from funding to first order, timestamp | Adoption |
| `reconciliation_completed` | trading date, outcome, records compared, break count, timestamp | Reconciliation KPI |
| `reconciliation_break_opened` / `_resolved` | trading date, account, instrument, own figure, counterparty figure, difference, operator, resolution reason, timestamp | Reconciliation break ageing |
| `operator_action_performed` | operator, action, target account, stated reason, outcome, timestamp | Operator audit; block and square-off effectiveness |
| `square_off_position_outcome` | account, instrument, outcome, reason where not closed, timestamp | Square-off completeness |
| `support_contact_tagged` | contact reference, category, related order identifier, timestamp | Rejection comprehensibility; support contact rate guardrail |

**Guardrail coverage.** Every guardrail in [Guardrail Metrics](#guardrail-metrics) is measurable from events already listed above; no additional instrumentation is required. The mapping is stated here rather than left to be inferred:

| Guardrail | Measured from |
|---|---|
| Order commit latency | `order_accepted` — latency from commit |
| Order status latency | `order_state_changed` — timestamp against the preceding state's timestamp |
| Order rejection rate | `order_rejected` against `order_commit_attempted` |
| Affordability check divergence | `affordability_check_diverged` against `affordability_check_evaluated` |
| Limit refresh failures | `account_limit_stale`, and gaps in `account_limit_refreshed` |
| Views falsely labelled live | `view_liveness_changed` reconciled against `delivery_gap_detected` |
| Unprotected linked orders | `protective_leg_unprotected` against `protective_leg_reported_working` |
| Support contact rate per thousand orders | `support_contact_tagged` against `order_commit_attempted` |

## Timeline & Roadmap

No target dates have been agreed — see [EB-01](#estimation-blockers). The sequence below is committed; the schedule is not.

| Phase | Milestone | Target Timing | Scope |
|---|---|---|---|
| Phase 1 | A customer can place, amend, withdraw and follow a regular equity order, on a screen that is always honestly labelled | Not yet scheduled | `REQ-001`–`REQ-005`, `REQ-100`–`REQ-103`, `REQ-500`–`REQ-503` |
| Phase 2 | A customer can see their intraday exposure and their holdings, know exactly what they can sell, and the firm reconciles daily | Sequenced after Phase 1 | `REQ-006`, `REQ-106`, `REQ-300`–`REQ-305`, `REQ-400`–`REQ-405`, `REQ-504` |
| Phase 3 | A customer can use after-market, cover and bracket orders, and the risk desk can monitor and intervene | Sequenced after Phase 2 | `REQ-104`, `REQ-105`, `REQ-200`–`REQ-204`, `REQ-600`–`REQ-605` |
| Unscheduled | Could-Have refinements | No commitment | `REQ-007`, `REQ-107`, `REQ-205`, `REQ-306`, `REQ-406`, `REQ-505`, `REQ-606` |

Phase 3 places the risk desk's intervention tools after the customer-facing order types they are most needed for. This ordering was chosen deliberately and it carries the risk recorded as [R-04](#risks) below.

---

## Risks & Constraints

### Constraints

- The platform operates under Indian securities market regulation and within the Indian settlement cycle; both are external and not negotiable by this programme.
- The platform does not own the customer's cash, the depository relationship, market data, or the route to the exchange. Each is an external dependency whose behaviour constrains what this platform can promise.
- All data must remain within India.
- The firm has no existing order platform to fall back on, so there is no dual-run or gradual-cutover option available during Phase 1.

### Assumptions

- **A-01:** Demand for the platform is treated as given because a broking business cannot operate without it. No demand validation has been or will be performed.
- **A-02:** The customer failure modes named in the Problem Statement are drawn from the supplied architecture and vendor order-status model rather than from customer research with this firm's own customers. See [OQ-06](#open-questions).
- **A-03:** Customer identity, authentication, funding and instrument reference data are provided by systems outside this programme and are available at the quality and latency this platform's targets assume.
- **A-04:** The agreed scale profile of 1,000,000 accounts and 200,000 daily active traders reflects the business plan; every peak figure derived from it is unconfirmed.
- **A-05:** A single route to the exchange is available and sufficient for the peak order rate. No requirement in this document assumes a second, independent route.

### Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| **R-01** — The order write path cannot meet its 3 ms budget once every local check is included | High | Medium | The budget was made binding at iteration 3 and every synchronous external call removed from the path to protect it. If it still cannot be met, the target is renegotiated explicitly rather than a check being dropped |
| **R-02** — Peak load at market open exceeds the assumed 3,000–5,000 orders per second | High | Medium | Confirm the figure against the business plan; the per-account rate limits in `REQ-104` exist partly as a protection here, but they land only in Phase 3 |
| **R-03** — Loss of the route to the exchange during market hours | High | Low | No requirement assumes a second route; `REQ-001`'s bounded release retry and explicit rejection make the failure visible to the customer rather than silent, but the exposure itself is accepted |
| **R-04** — Phase 1 and Phase 2 run in production without an operator kill switch, which arrives in Phase 3 | High | High | Accepted deliberately when the phasing was chosen. Before Phase 1 goes live, an explicit manual intervention procedure must exist even if it is not yet a product feature |
| **R-05** — Sell-before-settlement policy is decided late and reverses the sellable-quantity rules | Medium | Medium | Resolve [OQ-01](#open-questions) before Phase 2 design begins |
| **R-06** — Regulatory retention period turns out to exceed what the storage design assumed | Medium | Medium | Resolve [EB-02](#estimation-blockers) before Phase 1 design; retention is an obligation on every artefact this platform writes |
| **R-07** — A cover or bracket order's protective leg systematically fails to arm under load | High | Low | `REQ-201` and `REQ-202` require the unprotected state to be reported to both customer and operator; the exception queue in `REQ-605` makes a systematic failure visible rather than per-customer |
| **R-08** — No customer research means the rejection language and the liveness indication may not actually be comprehensible to real customers | Medium | Medium | Resolve [OQ-06](#open-questions); usability testing of the rejection and liveness surfaces before Phase 1 launch |
| **R-09** — Corporate actions occur on customers' holdings while corporate-action processing is out of scope | Medium | High | Explicitly Out of Scope with a named workstream owner required before Phase 2 goes live, since holdings become customer-visible in that phase |
| **R-10** — ~~No funds system exposes a per-order reserve and release capability~~ **MATERIALISED and resolved at iteration 3** | High | Occurred | The risk was real. No reservation primitive exists; margin is blocked by the routing partner's risk system at submission. `REQ-101` and `REQ-102` were rewritten to an advisory-check model, `BR-PT-01` was replaced, and `BR-PT-04` now distinguishes fail-closed eligibility checks from fail-open affordability. The residual exposures this creates are tracked as [R-11](#risks) and [R-12](#risks) rather than being treated as closed |
| **R-11** — Two concurrent orders that are jointly unaffordable both pass the platform check | Medium | High | Inherent to the advisory model: the platform holds nothing and cannot serialise against a balance it does not own. The authority rejects one. Accepted consequence of the iteration 3 decision, documented as an edge case in [Pre-Trade Risk](product-requirements-pre-trade-risk.md#edge-cases) so it is not discovered as a surprise in production |
| **R-12** — A customer is refused a trade the market would have accepted, because their limit snapshot was stale | Medium | Medium | Bounded by the 30-second limit staleness bound and measured by the divergence rate in `REQ-102`. If divergence exceeds 1% of orders the check is doing more harm than good and must be reconsidered — that threshold exists precisely so the decision is data-driven rather than defended indefinitely |

## Open Questions

- [ ] **OQ-01** — Does the platform permit a customer to sell stock bought but not yet settled? `BLOCKING: required before estimation` of Phase 2. Owner: Head of Risk. Affects `REQ-401`.
- [ ] **OQ-02** — Which instruments, if any, are excluded from intraday product at launch? Owner: Head of Risk. Affects `REQ-100`.
- [ ] **OQ-03** — What is the intraday square-off schedule, and does it vary by exchange or by instrument category? `BLOCKING: required before estimation` of Phase 3. Owner: Head of Risk. Affects `REQ-602` and `REQ-305`.
- [ ] **OQ-04** — Is a standing depository mandate the default customer experience, with per-transaction authorisation as the exception, or the reverse? Owner: Head of Compliance. Affects `REQ-103`.
- [ ] **OQ-05** — What second authentication factor is acceptable for a trading session, and how long may a session remain authorised? Owner: Head of Compliance. Affects the platform-wide security requirement.
- [ ] **OQ-06** — Will customer research be conducted on the rejection language and the liveness indication before Phase 1 launch? Owner: Head of Retail Broking. Affects [A-02](#assumptions) and [R-08](#risks).
- [ ] **OQ-07** — What notification channels are available to reach a customer who is not in the application? Owner: Head of Retail Broking. Affects `REQ-504`, `REQ-601` and `REQ-602`.
- [ ] **OQ-08** — Is there a per-account limit on concurrent live connections, and what happens beyond it? Owner: Chief Technology Officer. Affects `REQ-500`.

---

## Domain Invariants Gate Outcome

Run before Functional Requirements were drafted. Every item is resolved as a feature, a non-functional requirement, or an explicit exclusion.

| # | Invariant | Resolution |
|---|---|---|
| 1 | Idempotent order placement — a retry must never double-place | `REQ-001`, BR-OL-01 |
| 2 | Order state machine tolerant of out-of-order and repeated updates | `REQ-004`, BR-OL-03 |
| 3 | Depository authorisation before any delivery sell | `REQ-103`, BR-PT-08 |
| 4 | Market session awareness, including the after-market window | `REQ-100`, `REQ-200` |
| 5 | Tick size, lot size, freeze quantity and price band validated locally | `REQ-100` |
| 6 | Exact price handling with no rounding introduced anywhere | BR-OL-06 |
| 7 | Funds or margin released on every terminal state | `REQ-102`, BR-PT-03 |
| 8 | Immutable order audit trail | `REQ-004`, `REQ-604`, platform-wide compliance requirement |
| 9 | Settled quantity distinct from unsettled, with a derived sellable quantity | `REQ-401`, BR-HD-01 |
| 10 | Operator kill switch and forced square-off | `REQ-601`, `REQ-602` |
| 11 | Per-account order rate and value limits, and order-to-trade discipline | `REQ-104` |
| 12 | End-of-day reconciliation against back office and depository | `REQ-403` |
| 13 | Corporate actions on holdings | **Out of Scope**, with reason — see [Out of Scope](#out-of-scope) and risk [R-09](#risks) |

## Supporting Research

### Competitive Analysis

No formal competitive analysis has been conducted for this programme. The functional expectations encoded here — an order book showing true status, a positions view with live profit and loss, a holdings view distinguishing sellable from held, cover and bracket order families, and after-market ordering — reflect the established feature baseline of the Indian retail broking market, which is the standard prospective customers will judge this platform against given their low switching cost. Recorded as [A-02](#assumptions); a formal analysis is not planned.

### User Research

None conducted. This is the most significant evidentiary gap in this document: the persona pain points and the failure modes in the Problem Statement are derived from the supplied architecture and vendor order-status model rather than from this firm's own customers. Recorded as [A-02](#assumptions), [OQ-06](#open-questions) and risk [R-08](#risks).

### Reference Material Supplied

Five documents were supplied as input to this PRD. None is quoted in the requirements, because all five are technical and this document set is tech-agnostic; they are recorded here so the design stages know they exist and where each one bears.

| Document | What it covers | Where it bears |
|---|---|---|
| Orders, Positions and Holdings interface specification | Order placement, amendment, cancellation, after-market and multi-leg order families, position and holding retrieval, and the full order-status and report-type vocabulary | Shaped the order state set in `REQ-004`, the order-type and product coverage in `REQ-001`, and the advanced order families in `REQ-200`–`REQ-202`. Primary input to Stages 3 and 5a |
| Reference architecture diagram for order, position and holding | Client and edge layer, the services in scope, external vendor boundaries, event flow, read and realtime serving paths, and a stated internal latency budget | Confirmed the service boundary and the vendor-owned dependencies. Source of the internal service budget cited in the [Engineering Digest](#engineering-digest). Primary input to Stage 3 |
| Funding and withdrawal interface specification | Adding funds, withdrawing funds, eligible withdrawal amount, cancellation of a withdrawal, transaction status, and a balance-change subscription | Establishes that funding and withdrawal exist as capabilities and are [Out of Scope](#out-of-scope) here. Its **absence** of any per-order reserve or release primitive was the first evidence behind [EB-03](#estimation-blockers), later confirmed at iteration 3 |
| Deployment and configuration guide | Operating system and toolchain requirements, package layout, licensing, container setup, configuration file contents, and a multi-tier instance segmentation approach for throughput | No bearing on this PRD; it is entirely implementation and operations. Retained as input to Stage 3's technology stack and to Stage 8 |
| Hand-drawn minimal architecture sketch | The author's original minimal design: edge validation, the order service's buy and sell split, the sell-side authorisation path, the buffered stream to the routing partner, the queued event path, and the read fallback when the stream fails | Consistent with the reference architecture diagram, which is its corrected and extended form. Confirms the read-path fallback obligation behind `REQ-502`. Retained as input to Stage 3 |

Neither architecture input contains a funds, ledger or margin component of any kind, and the funding specification exposes no per-order reservation primitive. At iteration 3 the order interface specification settled the question: it exposes margin computation and a limits read, and its rejection sources include the routing partner's own risk system — confirming that margin is blocked there, at submission, and not by anything this platform could call first. `REQ-101` and `REQ-102` were rewritten accordingly; [R-10](#risks) records the resolution.

### Market Data

The scale profile — 1,000,000 registered accounts, 200,000 daily active traders, 3,000–5,000 orders per second at peak, 500,000 concurrent live connections — was supplied as the agreed target for a mid-size Indian retail broker. It has not been independently validated against market data and is recorded as [A-04](#assumptions). The shortened settlement cycle in the Indian equity market is the market change that makes the settled-versus-unsettled distinction a daily customer-facing concern rather than a back-office one, and is the basis for the emphasis on sellable quantity in [Holdings & Settlement](product-requirements-holdings.md).
