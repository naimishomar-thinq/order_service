# Questions for Kambala Solutions — Noren CAPI Integration

**From:** Order platform engineering
**Re:** Orders, Positions and Holdings API v2.20.2; Noren CAPI Deployment v2.21.0; Payin and Payout API v2.18.0
**Date:** 2026-08-14

We are building a retail equity order platform on the Noren CAPI and have completed system and detailed design. We have worked through the documentation and resolved most of our questions from it — including the disconnection-recovery procedure in §5.16, the licence models in Deployment §1.4, the keep-alive settings, and the UAT endpoints.

Four questions remain that the documentation does not cover. Each states what we are asking, why it matters, and what we will do with each answer, so you can see the consequence and correct us if we have misread anything.

---

## 1. Structures that are referenced but not defined

**Question.** Could you supply the field definitions for **`tsRmsLimits`** and **`tsFundsUpdatesParams`**?

**Why we are asking.** Both are referenced but never defined in the documents we hold:

- `GetRmsLimits` and `GetAllRmsLimits` appear in the §7.30 API-request table (rows 14 and 15), but nowhere in the document body — no signature, no parameters, no response structure. `tsRmsLimits` is mentioned only in the v2.20.0 changelog entry, *"Addition of new fields in tsRmsLimits Structure."*
- `tsFundsUpdatesParams` is the payload of the `FundsUpdate` callback in the Payin/Payout API §1.5, and its fields are not listed.

**What we need from them.** Our platform performs a pre-trade affordability check and shows the customer their available margin with an explicit age. We need to know which field carries available margin or buying power, and whether that figure is per account, per segment, per exchange segment or per product.

---

## 2. How should we keep available margin current?

**Question.** For roughly one million accounts, what is the intended mechanism for keeping each account's available margin current — and what request rate does `GetRmsLimits` sustain?

**Why we are asking.** We have designed to keep the figure **no more than 30 seconds stale**, and we cannot tell from the documentation whether that is achievable or even the right approach.

We note that:

- RMS Limits sit in the **Service Lane** (§10.1.3), which you describe as the lane that may lag — *"the user might see a slight delay on receiving their Limits setting"* — which we read as guidance against high-frequency polling.
- There is **no RMS-limits subscription**. The subscription callbacks we can find are `FundsUpdate`, `HoldingsUpdate`, `OrderAdmin`, `PayInUpdate`, `PayOutUpdate`, `PosConv`, `PositionAdmin` and `TradeEnhancement`.
- `FundsUpdateSubscribe` **does** push on funds changes, which may be the intended mechanism — hence question 1.

**Specifically:**

- Is `FundsUpdateSubscribe` the intended way to track available margin, rather than polling limits?
- If polling is required: what rate is sustainable, and is the limit per connection, per account or per broker?
- Does `GetAllRmsLimits` return all accounts in one call, and is there a practical ceiling on account count?

**What each answer means for us.** If a push mechanism covers it, our design improves — we drop polling entirely. If polling at 30 seconds across our account base is not sustainable, we widen our staleness bound and show customers an older figure with its true age. That is acceptable, but we would rather decide it than discover it.

---

## 3. Instances, `Client_Name` and sessions

**Question.** How many concurrent sessions can one CAPI instance hold, and is there a limit on the number of instances we may run?

**Why we are asking.** We noted the configuration instruction — *"Unique `Client_Name` to be for every instance"* — and have designed accordingly: each adapter instance carries its own identity rather than being an interchangeable replica. Following your multi-tier guidance (§10) we run three separate adapter deployments, one per lane.

What we cannot determine is how to size each tier.

**Specifically:**

- Recommended maximum concurrent sessions per CAPI instance
- Whether `Client_Name` must also be unique across our three lanes, or only across instances within a lane
- Whether there is a limit on total instances per broker or per licence
- Whether exceeding any of these degrades gracefully or fails

**What each answer means for us.** It sets the adapter tier's scaling model. Without it we can only size by trial, which for the tier carrying all order flow is not where we would like to discover limits.

---

## 4. CAPI Key entitlement and renewal

**Question.** Is our engagement entitled to the **CAPI Key** licence model (`CAPI.key`, located via `COZY_LICENSE_FILE_PATH`), and what is the renewal process ahead of its half-yearly expiry?

**Why we are asking.** Deployment §1.4 states that a machine-based code is invalidated by *"any changes to the hostname, IP address, or MAC address of a server."* We run the adapters as containers, where a reschedule changes all three — so a machine-based licence would be invalidated on the first restart, not merely limit our scale.

The same section describes the CAPI Key model as applying to *"KBR/Brokers"*, valid until a half-yearly expiry and not host-bound. We have designed against that model and would like it confirmed.

**What each answer means for us.**

| Answer | Consequence |
|---|---|
| CAPI Key available | Our design stands |
| Machine-based only | Adapters must run on nodes with stable hostname, IP and MAC, and capacity becomes a fixed commercial input. A material design change we would rather make now than after writing code |

We would also like the renewal or reissue process, so we can automate it rather than discover it at expiry.

---

## What we have taken from the documentation, in case any of it is wrong

Stating our reading explicitly, since a misreading is cheaper to correct now:

| Our understanding | Source |
|---|---|
| Order updates are sequenced on `lNorenUpdateTimeEpoch` / `lNorenUpdateTimeNanoSec`, the only fields documented as updating on **every** order update — `Kid ID` increments only on modify and cancel | §4.1.1.14, §7.22 |
| After a disconnection we recover with `GetAllOrders` from the last committed timestamp; with `(0,0)` it returns the full trading day | §5.16 |
| An order's outcome, including an RMS rejection with its `Rejection By` code, arrives on `OrderUpdate` — `PutOrderResponse` confirms only that the request was received | §5.4, §4.2.9 |
| Cover and bracket orders are created by supplying `iBookLossPrice` and `iBookProfitPrice` on the entry order; the legs are managed by the OMS and exited via `ExitCoverOrder` / `ExitBracketOrder` on the parent order number | §7.19, §5.11, §5.12 |
| `acGuiOrdId` is our idempotency key across place, modify and cancel, and `GetOrderNumberByGui` resolves it when an outcome is uncertain | §7.19, §5.25 |
| Dead connections surface via the configured keep-alive — 5 s idle, 2 probes at 5 s, 14,990 ms user timeout — so roughly 15 seconds | Config file, §12 |

If any of these is not the intended usage, we would welcome the correction before we build on it.
