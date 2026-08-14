# Traceability Matrix — Order, Position and Holding Platform for Retail Equity Broking

> **Rules:** Stage 1 populates REQ ID + Summary only. Each subsequent stage fills
> in its own column using its own artifact as the source. No column is re-derived
> from scratch; the table is only appended to. Empty cells in later columns mean
> coverage has not yet been established by that stage.
>
> **This is a gate, not paperwork.** `hooks/stop.js` blocks the Stage 9 → Stage 10
> handoff while any in-scope requirement has an empty HLD, LLD or Code cell. Fill
> cells honestly — a fabricated coverage link defeats the gate rather than
> satisfying it.

---

## Scope: `fullstack`

| REQ ID | Requirement Summary | HLD Coverage | LLD Coverage | Code Coverage | Test Coverage |
|--------|---------------------|--------------|--------------|---------------|---------------|
| REQ-001 | Order placement — buy/sell equity cash, four order types, delivery and intraday products, day and immediate-or-cancel validity, exactly-once acceptance | hld.md#72-order-service--the-write-path | lld-backend.md#61-order-placement--the-orchestration-in-full | | |
| REQ-002 | Order amendment of exchange-permitted attributes, with affordability checked on any increase and the original order left intact on rejection | hld.md#72-order-service--the-write-path | lld-backend.md#62-amendment-and-withdrawal | | |
| REQ-003 | Order withdrawal cancelling only the unfilled quantity, never presenting an unconfirmed withdrawal as done | hld.md#72-order-service--the-write-path | lld-backend.md#62-amendment-and-withdrawal | | |
| REQ-004 | Order state machine with monotonic sequencing, terminal states and an immutable state-change history | hld.md#9-data-model-privacy-account-isolation--lifecycle | lld-backend.md#63-state-machine | | |
| REQ-005 | Order book and trade book for the trading day, with honest unavailable and not-live states | hld.md#710-order-read-projection | lld-backend.md#2-core-entities--data-modeling | | |
| REQ-006 | Historical order and trade search within the retention window | hld.md#10-data-storage--partitioning | lld-backend.md#2-core-entities--data-modeling | | |
| REQ-007 | Repeat an earlier order, re-running every validation and pre-trade check | hld.md#8-api-design--network-perimeter | lld-frontend.md#25-implementation-checklist | | |
| REQ-100 | Order parameter and eligibility validation — instrument tradeability, session, tick size, lot size, freeze quantity, price band | hld.md#73-pre-trade-checks--in-process-not-a-service | lld-backend.md#64-pre-trade-checks | | |
| REQ-101 | Pre-trade affordability check computed locally with no synchronous external call, netted against confirmed exposure, presented as a check and not a guarantee | hld.md#11-caching-strategy | lld-backend.md#64-pre-trade-checks | | |
| REQ-102 | Routing partner authoritative on margin; continuous limit refresh with known age, stale limits marked but non-blocking, divergence recorded | hld.md#17-observability | lld-backend.md#65-applying-a-vendor-update--where-91-lives | | |
| REQ-103 | Depository authorisation for every delivery sell, covering account, instrument and quantity | hld.md#8-api-design--network-perimeter | lld-backend.md#64-pre-trade-checks | | |
| REQ-104 | Per-account order rate and single-order value limits, and order-to-trade ratio recording | hld.md#72-order-service--the-write-path | lld-backend.md#64-pre-trade-checks | | |
| REQ-105 | Account trading block evaluated before every other pre-trade check | hld.md#79-risk-operations-service | lld-backend.md#131-block-propagation | | |
| REQ-106 | Pre-commit requirement preview showing estimated funds or margin against available amount | hld.md#73-pre-trade-checks--in-process-not-a-service | lld-backend.md#64-pre-trade-checks | | |
| REQ-107 | Shortfall resolution prompt offering a direct route to add funds | hld.md#8-api-design--network-perimeter | lld-frontend.md#15-error-handling | | |
| REQ-200 | After-market orders — queued outside session, re-checked and released at open, amendable and withdrawable while queued | hld.md#75-advanced-order-coordinator | lld-backend.md#123-after-market-queue | | |
| REQ-201 | Cover orders — entry with a compulsory stop-loss leg armed on fill and tracking executed quantity | hld.md#75-advanced-order-coordinator | lld-backend.md#121-what-placement-actually-sends | | |
| REQ-202 | Bracket orders — entry with target and stop-loss legs, one-cancels-the-other, optional trailing stop | hld.md#75-advanced-order-coordinator | lld-backend.md#121-what-placement-actually-sends | | |
| REQ-203 | Linked order presentation as one order with per-leg status and prominent unprotected state | hld.md#13-client-rendering-offline-synchronisation-accessibility--i18n | lld-frontend.md#7-component-specifications | | |
| REQ-204 | After-market order status visibility, grouped separately with release outcome notification | hld.md#75-advanced-order-coordinator | lld-frontend.md#5-component-hierarchy | | |
| REQ-205 | Re-arm a failed protective leg against the current open quantity, linked to the original order | hld.md#75-advanced-order-coordinator | lld-backend.md#122-lifecycle | | |
| REQ-300 | Live position calculation from executed trades only, per instrument and product, applied exactly once | hld.md#76-position-engine | lld-backend.md#92-trade-application | | |
| REQ-301 | Unrealised and realised profit and loss with staleness-aware price handling and a portfolio total | hld.md#76-position-engine | lld-backend.md#93-unrealised-pl-and-staleness | | |
| REQ-302 | Position exit composing a closing order through the ordinary order path | hld.md#8-api-design--network-perimeter | lld-backend.md#13b-api-contract--phase-2-and-phase-3 | | |
| REQ-303 | Position traceability — the contributing trades reproduce the displayed quantity and average price | hld.md#10-data-storage--partitioning | lld-backend.md#94-daily-rebuild | | |
| REQ-304 | Position product conversion between delivery and intraday with affordability checked on any increase and atomic rollback | hld.md#8-api-design--network-perimeter | lld-backend.md#13b-api-contract--phase-2-and-phase-3 | | |
| REQ-305 | Approaching-square-off warning with the square-off time shown against every intraday position | hld.md#184-end-of-day-operations | lld-backend.md#11-end-of-day-chain-phase-2 | | |
| REQ-306 | Position-level charges estimate, labelled as an estimate and never as a settled amount | hld.md#76-position-engine (explicitly out of design scope, no architectural change required) | OUT OF DESIGN SCOPE — hld.md#76-position-engine; depends on brokerage data the platform does not own (EB-06) | | |
| REQ-400 | Holdings ledger — quantity, average cost, current value and profit or loss, with staleness-aware valuation | hld.md#77-holdings-service-and-the-sellable-quantity-invariant | lld-backend.md#10-holdings-service-phase-2--req-400req-403 | | |
| REQ-401 | Settled, unsettled and sellable quantity, committed on order release and restored on failure | hld.md#77-holdings-service-and-the-sellable-quantity-invariant | lld-backend.md#101-sellable-quantity--the-durable-side | | |
| REQ-402 | Holdings update from settlement, with depository difference treated as a break | hld.md#184-end-of-day-operations | lld-backend.md#102-depository-as-authority | | |
| REQ-403 | End-of-day reconciliation against back office and depository with attributed, retained breaks | hld.md#184-end-of-day-operations | lld-backend.md#103-reconciliation | | |
| REQ-404 | Holdings history and cost basis detail reproducible from listed purchases | hld.md#10-data-storage--partitioning | lld-backend.md#13b-api-contract--phase-2-and-phase-3 | | |
| REQ-405 | Break resolution workflow retaining the original break, resolution, operator and time | hld.md#79-risk-operations-service | lld-backend.md#103-reconciliation | | |
| REQ-406 | Portfolio performance over a customer-selected period | hld.md#10-data-storage--partitioning | lld-frontend.md#6-folder-structure | | |
| REQ-500 | Live state delivery — full state on connect, then incremental changes, single-account and idempotent | hld.md#78-stream-gateway | lld-backend.md#4-api-contract--edge-layer-design | | |
| REQ-501 | Honest staleness labelling — live is claimed only while updates are actually being received | hld.md#13-client-rendering-offline-synchronisation-accessibility--i18n | lld-backend.md#4-api-contract--edge-layer-design | | |
| REQ-502 | Fallback to periodic refresh preserving placement, amendment and withdrawal capability | hld.md#15-reliability--failure-handling | lld-backend.md#4-api-contract--edge-layer-design | | |
| REQ-503 | Gapless resume re-delivering full current state on every reconnection | hld.md#78-stream-gateway | lld-backend.md#4-api-contract--edge-layer-design | | |
| REQ-504 | Order outcome notifications, grouped, never authoritative over the order record | hld.md#12-async-messaging--event-pipelines | lld-frontend.md#10-custom-hooks | | |
| REQ-505 | Customer-visible connection diagnostics and next retry time | hld.md#13-client-rendering-offline-synchronisation-accessibility--i18n | lld-frontend.md#7-component-specifications | | |
| REQ-600 | Cross-account flow monitoring with rejection breakdown, threshold alerts and recorded operator access | hld.md#79-risk-operations-service | lld-backend.md#13b-api-contract--phase-2-and-phase-3 | | |
| REQ-601 | Account trading block — all-or-nothing, withdrawal still permitted, customer notified | hld.md#79-risk-operations-service | lld-backend.md#131-block-propagation | | |
| REQ-602 | Forced square-off, scheduled and manual, through the ordinary order path with a per-position outcome | hld.md#79-risk-operations-service | lld-backend.md#132-square-off--and-a-rejected-vendor-alternative | | |
| REQ-603 | Limit administration with recorded operator, previous and new value, reason and effective time | hld.md#79-risk-operations-service | lld-backend.md#13b-api-contract--phase-2-and-phase-3 | | |
| REQ-604 | Operator action audit covering successful and declined actions, immutable and searchable | hld.md#16-security--compliance | lld-backend.md#13c-repository-contracts--phase-2-and-phase-3 | | |
| REQ-605 | Break and exception queue ordered by consequence, retaining items and resolutions | hld.md#17-observability | lld-backend.md#103-reconciliation | | |
| REQ-606 | Configurable alert rules with every raised alert and its acknowledgement recorded | hld.md#17-observability | lld-frontend.md#24-risks | | |

### Column ownership

| Column | Filled by | Source artifact |
|---|---|---|
| REQ ID / Summary | Stage 1 | `product-requirements.md` (+ all `parts:` files) |
| HLD Coverage | Stage 3 | `hld.md` |
| LLD Coverage | Stage 5a / 5b | `lld-backend.md` / `lld-frontend.md` |
| Code Coverage | Stage 8 | source files |
| Test Coverage | Stage 10 | `test-report.md` |

Cell format: a link to the specific section or file that covers the requirement,
e.g. `hld.md#7-component-breakdown` or `src/order/OrderService.java`.

---

## Metadata

- **Created:** 2026-08-13 (Stage 1)
- **Last updated:** 2026-08-13 (Stage 3 — HLD column filled)
- **PRD parts:** `product-requirements-order-lifecycle.md`, `product-requirements-pre-trade-risk.md`, `product-requirements-advanced-orders.md`, `product-requirements-positions.md`, `product-requirements-holdings.md`, `product-requirements-realtime-updates.md`, `product-requirements-risk-operations.md`
