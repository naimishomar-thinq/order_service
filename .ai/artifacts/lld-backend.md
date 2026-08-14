# Backend Low-Level Design — Order, Position and Holding Platform

**Stage:** 5a — Low-Level Design (Backend)
**Sources:** `.ai/artifacts/hld.md` (1,162 lines, APPROVED), `.ai/artifacts/tech-stack.md`, `docs/specs/001-order-service/` (48 requirements)
**Language:** **Rust** — a stated engineering mandate, deviating from this skill's Java default. Traits replace interfaces throughout; ownership and `Send`/`Sync` bounds replace much of what would otherwise be lock discipline.
**Date:** 2026-08-14

---

## 1. Requirements & Scope

### Functional scope of this LLD

**Part I designs Phase 1 to full depth; Part II (§9–§15) extends across Phase 2 and Phase 3.** Phase 1 is designed first and deepest because it is the complete write path and a deployable subset per `hld.md` §7.0 — and because the mechanisms it establishes (shard affinity, the WAL, sequence handling, the error taxonomy) are reused rather than reinvented by everything after it.

| Requirement | Covered here |
|---|---|
| `REQ-001` Order placement, exactly-once | §2, §6.1, §7.1 |
| `REQ-002` Amendment | §4, §6.2 |
| `REQ-003` Withdrawal | §4, §6.2 |
| `REQ-004` State machine, monotonic sequencing, immutable history | §3, §6.3, §7.4 |
| `REQ-005` Order book and trade book | §2, §4 |
| `REQ-100` Parameter and eligibility validation | §6.4, §7.2 |
| `REQ-101` Pre-trade affordability check | §6.4 |
| `REQ-102` Authoritative margin outcome, limit convergence | §6.5 |
| `REQ-103` Depository authorisation | §6.4 |
| `REQ-500`–`REQ-503` Live delivery, staleness, fallback, resume | §4 (contract only — gateway internals are Stage 5b's boundary) |

### Non-functional targets, taken from the HLD as normative

| Target | Value | Design consequence in this document |
|---|---|---|
| Order write path | 3 ms p99, **no synchronous external call** | §6.1's orchestration makes exactly two I/O calls: a local WAL append and the vendor submit |
| Pre-trade check set | 1 ms p99 | §6.4 reads only process-local state |
| Peak write rate | 5,000 orders/sec, 143× peak-to-mean | §7.1 shard-affine design; no global locks anywhere |
| Peak inbound events | 20,000/sec | §6.6 ingest, memory ring sized at 1 s of peak |
| Limit staleness bound | 30 s | §6.5 |
| Warm-up | under 15 s per shard | §7.3 |

### Manifest — every HLD component, Included or Excluded

**Added at Stage 6.** The absence of this table was a P0 and, more to the point, was *why* three components went undesigned across three prior probes: with nothing enumerating what the HLD assigns to this LLD, completeness could not be checked and the omissions were invisible.

Every component `hld.md` §7 defines appears here. An exclusion carries a reason, not "N/A".

| HLD | Component | Status | Section / reason |
|---|---|---|---|
| §7.0 | Phase-to-component matrix | **Excluded** | Not a component. It is the HLD's phasing table, consumed by this LLD's scope decisions and by Stage 7's sequencing, but there is nothing to implement. Listed rather than omitted so a completeness check against `hld.md` §7 returns clean rather than flagging a silent gap |
| §7.1 | Edge / BFF | **Included** | §5a |
| §7.2 | Order service — write path | **Included** | §6.1, §7.1–§7.3 |
| §7.2.1 | Warm-up and ownership | **Included** | §7.3 |
| §7.3 | Pre-trade checks | **Included** | §6.4 |
| §7.4 | Vendor adapters — three lanes | **Included** | §5c |
| §7.4a | Inbound ingest path | **Included** | §6.6, §5c |
| §7.5 | Advanced order coordinator | **Included** | §12 |
| §7.6 | Position engine | **Included** | §9 |
| §7.7 | Holdings service | **Included** | §10 |
| §7.8 | Stream gateway | **Excluded** | Its wire contract is defined here in §4.1 and is binding on both sides. Its connection handling, subscription registry and fanout internals are client-facing and belong to Stage 5b, which designs the consumer. Splitting a contract from its consumer would put the two halves in different documents; splitting a contract from its *producer* keeps the contract with the side that generates it |
| §7.9 | Risk operations service | **Included** | §13 |
| §7.9a | Module ownership | **Excluded** | An organisational boundary, not a runtime module. It constrains who changes what, which is an engineering-management concern rather than an implementable design |
| §7.10 | Order read projection | **Included** | §5b |

### Out of scope for this LLD

- **Stream gateway internals** — the contract it consumes is defined in §4; its connection handling is a client-facing design and belongs with Stage 5b.
- **Frontend** — Stage 5b.
- Charges, corporate actions, funding journeys — Out of Scope platform-wide per the PRD.

### Open Assumptions

- **OA-1 — `acGuiOrdId` is optional to the vendor and mandatory to us.** The vendor marks it `Mandatory: N` while its own description states *"Unique characters must be assigned while placing, modifying and canceling the Order to ensure precise mapping."* Our exactly-once model (`BR-OL-01`) depends on it entirely. This design **always** populates it and treats an order without one as a defect. Recorded because a reader consulting the vendor spec alone would conclude it is optional.
- **OA-2 — `GetOrderNumberByGui` is the uncertainty-recovery path.** Where the platform has submitted an order but does not know its outcome — a crash between WAL append and response, or a lost `PutOrderResponse` — this call resolves our GUI id to the vendor's order number and report type. The HLD did not name a mechanism for this; this LLD proposes one from the vendor surface rather than inventing a reconciliation of its own.
- **OA-3 — RESOLVED.** Cover and bracket orders are vendor-managed: `tsOrderParams` takes `iBookLossPrice` (mandatory when `acProduct = H` or `B`) and `iBookProfitPrice` (mandatory when `acProduct = B`) **on the entry order**, and `ExitCoverOrder` / `RegenerateCoverOrder` take only the parent order number. The OMS creates and manages the legs and performs the one-cancels-the-other itself. This contradicted `hld.md` §7.5.2 and five acceptance criteria in `REQ-201`/`REQ-202`. Raised as a halt rather than absorbed; the PRD was amended at iteration 17 and the HLD corrected, both with explicit authorisation. §12 designs against the corrected model.
- **OA-4 — Amendment and withdrawal require the vendor order number.** `ModifyOrder` and `CancelOrder` both mandate `acNorenOrdNum`, which exists only after `PutOrderResponse` or an `OrderUpdate`. An order in `Submitted` or `PendingAck` therefore **cannot** be amended or withdrawn. This is consistent with the PRD, which permits both only in `Open` or `TriggerPending`, but the constraint is a vendor fact rather than a product choice and is encoded in the state machine as such.
- **OA-5 — Price and quantity units.** The vendor carries prices in paisa with a multiplier and precision. This design holds `Price` as `i64` paisa end to end and converts only at the FFI boundary, per `BR-OL-06`.

---

## 2. Core Entities & Data Modeling

### Domain entities

| Entity | Single responsibility |
|---|---|
| `Order` | The customer's instruction and its current state — one row, mutated by applying events |
| `OrderEvent` | One immutable observation of an order changing. Append-only; the source of truth |
| `Trade` | One execution reported by the exchange, identified by its exchange reference |
| `Account` | Trading identity and its shard assignment |
| `LimitSnapshot` | The authority's view of an account's available margin, with the time it was obtained |
| `SellableBalance` | Per account and instrument: settled, unsettled, committed — the admission-control figure |
| `InstrumentRef` | Tick, lot, freeze, band, session — shard-wide, versioned |
| `DepositoryMandate` | Standing DDPI authorisation per account |
| `IntentRecord` | WAL entry proving a client reference was accepted before submission |

### Database schema

`sqlx` with compile-time checked queries; no ORM. All money in `BIGINT` paisa, never floating point.

```sql
-- ─── orders ────────────────────────────────────────────────────────────────
CREATE TABLE orders (
    order_id            UUID        NOT NULL,
    account_id          BIGINT      NOT NULL,
    client_ref          TEXT        NOT NULL,          -- our acGuiOrdId (OA-1)
    vendor_order_no     TEXT,                          -- acNorenOrdNum, null until acked (OA-4)
    trade_date          DATE        NOT NULL,
    instrument_id       BIGINT      NOT NULL,
    exchange            TEXT        NOT NULL,          -- NSE | BSE
    side                SMALLINT    NOT NULL,          -- 1 buy, -1 sell
    product             CHAR(1)     NOT NULL,          -- C delivery, I intraday
    order_type          TEXT        NOT NULL,          -- LMT | MKT | SL-LMT | SL-MKT
    validity            TEXT        NOT NULL,          -- DAY | IOC
    quantity            BIGINT      NOT NULL,
    disclosed_quantity  BIGINT      NOT NULL,
    limit_price         BIGINT,                        -- paisa; null for MKT
    trigger_price       BIGINT,                        -- paisa; required for SL* (vendor rule)
    filled_quantity     BIGINT      NOT NULL DEFAULT 0,
    avg_traded_price    BIGINT,                        -- paisa, quantity-weighted
    state               SMALLINT    NOT NULL,
    last_seq_epoch      BIGINT      NOT NULL DEFAULT 0,   -- lNorenUpdateTimeEpoch
    last_seq_nanos      BIGINT      NOT NULL DEFAULT 0,   -- lNorenUpdateTimeNanoSec
    reject_reason_raw   TEXT,                          -- byte-exact, BR-OL-08
    reject_source       TEXT,                          -- ORA | SAF | YEL | RED | PRE-RED | EXCH
    instrument_ref_ver  BIGINT      NOT NULL,          -- dataset version client validated against
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (account_id, order_id)
) PARTITION BY HASH (account_id);

-- Exactly-once (BR-OL-01): one client_ref per account per trading day.
CREATE UNIQUE INDEX orders_client_ref_uq
    ON orders (account_id, trade_date, client_ref);

-- Order book read (REQ-005): an account's orders for a day, most recent first.
CREATE INDEX orders_book_idx
    ON orders (account_id, trade_date, updated_at DESC);

-- Vendor update arrives keyed by vendor_order_no, not by our id.
CREATE UNIQUE INDEX orders_vendor_no_uq
    ON orders (vendor_order_no) WHERE vendor_order_no IS NOT NULL;

-- Recovery sweep: orders submitted but never acknowledged (§7.5).
CREATE INDEX orders_unacked_idx
    ON orders (trade_date, state) WHERE state IN (0, 1);

-- ─── order_event: append-only, the source of truth ─────────────────────────
CREATE TABLE order_event (
    order_id        UUID        NOT NULL,
    seq_epoch       BIGINT      NOT NULL,
    seq_nanos       BIGINT      NOT NULL,
    account_id      BIGINT      NOT NULL,
    trade_date      DATE        NOT NULL,
    event_kind      SMALLINT    NOT NULL,
    prev_state      SMALLINT,
    new_state       SMALLINT    NOT NULL,
    filled_delta    BIGINT      NOT NULL DEFAULT 0,
    payload         JSONB       NOT NULL,   -- vendor update, byte-exact
    actor           TEXT        NOT NULL,   -- customer | vendor | operator | system
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (order_id, seq_epoch, seq_nanos)
) PARTITION BY RANGE (trade_date);

REVOKE UPDATE, DELETE ON order_event FROM ALL;   -- append-only at the grant level

CREATE INDEX order_event_replay_idx ON order_event (account_id, trade_date, recorded_at);

-- ─── trades ────────────────────────────────────────────────────────────────
CREATE TABLE trade (
    exchange_trade_ref  TEXT        NOT NULL PRIMARY KEY,  -- vendor Fill ID; natural idempotency
    order_id            UUID        NOT NULL,
    account_id          BIGINT      NOT NULL,
    trade_date          DATE        NOT NULL,
    instrument_id       BIGINT      NOT NULL,
    side                SMALLINT    NOT NULL,
    quantity            BIGINT      NOT NULL,
    price               BIGINT      NOT NULL,   -- paisa
    executed_at         TIMESTAMPTZ NOT NULL,   -- lExchTimeEpoch, exchange clock
    recorded_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX trade_account_idx ON trade (account_id, trade_date);
CREATE INDEX trade_order_idx   ON trade (order_id);

-- ─── sellable balance: durable record; shard holds the working copy ────────
CREATE TABLE sellable_balance (
    account_id      BIGINT   NOT NULL,
    instrument_id   BIGINT   NOT NULL,
    settled_qty     BIGINT   NOT NULL DEFAULT 0,
    unsettled_qty   BIGINT   NOT NULL DEFAULT 0,
    committed_qty   BIGINT   NOT NULL DEFAULT 0,   -- released sells not yet settled
    encumbered_qty  BIGINT   NOT NULL DEFAULT 0,
    version         BIGINT   NOT NULL DEFAULT 0,   -- optimistic lock, §7.2
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (account_id, instrument_id),
    CONSTRAINT committed_within_holding
        CHECK (committed_qty <= settled_qty + unsettled_qty),
    CONSTRAINT no_negative CHECK (
        settled_qty >= 0 AND unsettled_qty >= 0 AND
        committed_qty >= 0 AND encumbered_qty >= 0)
) PARTITION BY HASH (account_id);
```

**Two schema decisions worth stating.** `orders` is partitioned by `account_id` to match the shard model, so a shard's working set is one partition rather than scattered rows. `order_event` is partitioned by `trade_date` instead, because its access pattern is append-now, read-rarely, drop-wholesale at retention — a date partition makes retention a `DROP PARTITION` rather than a mass delete against a 3.5 TB table.

The `committed_within_holding` check constraint is the last line of defence on the oversell invariant. The shard prevents it in memory; this ensures no path — a repair script, a manual correction — can persist a state that violates it.

---

## 3. Class Diagram & Design Patterns

```mermaid
classDiagram
    class OrderStateMachine {
        <<enumeration>> OrderState
        +apply(current OrderState, ev EventKind) Result~OrderState, TransitionError~
        +is_terminal(s OrderState) bool
        +permits_amendment(s OrderState, has_vendor_no bool) bool
    }
    class OrderAggregate {
        -order_id Uuid
        -account_id AccountId
        -client_ref ClientRef
        -vendor_order_no Option~VendorOrderNo~
        -state OrderState
        -last_seq UpdateSeq
        -filled Quantity
        -avg_price Option~Price~
        +apply_vendor_update(u VendorUpdate) Result~Applied, ApplyError~
        +apply_fill(t Trade) Result~Applied, ApplyError~
        +weighted_avg(prev Price, prev_qty Quantity, t Trade) Price
    }
    class UpdateSeq {
        -epoch i64
        -nanos i64
        +is_newer_than(other UpdateSeq) bool
    }
    class ShardRuntime {
        -shard_id ShardId
        -epoch OwnershipEpoch
        -dedup DedupMap
        -sellable SellableCache
        -blocks BlockSet
        -mandates MandateCache
        +submit(cmd PlaceOrder) Result~OrderAccepted, PlaceError~
        +warm_up() Result~(), WarmUpError~
    }
    class PreTradeChecker {
        +check(cmd~PlaceOrder~, ctx ShardContext) Result~CheckPassed, RejectReason~
    }
    class WalWriter {
        +append(rec IntentRecord) Result~WalOffset, WalError~
        +replay(from WalOffset) Iterator~IntentRecord~
        +truncate_to(o WalOffset) Result~(), WalError~
    }
    class VendorGateway {
        <<trait>>
        +place(p OrderParams) Result~VendorAck, VendorError~
        +modify(p ModifyParams) Result~VendorAck, VendorError~
        +cancel(p CancelParams) Result~VendorAck, VendorError~
        +resolve_by_gui(r ClientRef) Result~Option~VendorOrderNo~, VendorError~
    }
    class NorenGateway {
        -shim NorenShim
        +place(p OrderParams) Result~VendorAck, VendorError~
    }
    class OrderRepository {
        <<trait>>
        +insert_accepted(o OrderAggregate) Result~(), RepoError~
        +append_event(e OrderEvent) Result~(), RepoError~
        +load_for_shard(s ShardId) Result~Vec~OrderAggregate~, RepoError~
    }
    class SellableRepository {
        <<trait>>
        +load_for_shard(s ShardId) Result~Vec~SellableRow~, RepoError~
        +commit_delta(d SellableDelta) Result~(), RepoError~
    }
    class IngestRing {
        -memory RingBuffer~VendorUpdate~
        -writer WalWriter
        +on_callback(u VendorUpdate) Result~(), Shed~
    }
    OrderAggregate *-- UpdateSeq
    OrderAggregate ..> OrderStateMachine : delegates transitions
    ShardRuntime *-- PreTradeChecker
    ShardRuntime *-- WalWriter
    ShardRuntime o-- VendorGateway
    ShardRuntime o-- OrderRepository
    ShardRuntime o-- SellableRepository
    NorenGateway ..|> VendorGateway
    IngestRing *-- WalWriter
```

### Design patterns, each tied to a stated need

| Pattern | Where | Why this design needs it |
|---|---|---|
| **State** | `OrderStateMachine` as a total function over `(state, event)` | `BR-OL-03`/`BR-OL-04` require terminal states to be unleavable and illegal transitions to be impossible. Encoding transitions as data with an exhaustive `match` makes an illegal transition a compile error when a state is added, not a runtime surprise |
| **Repository** | `OrderRepository`, `SellableRepository` | The shard's orchestration is the part with correctness weight and must be unit-testable without a database. Trait objects let §8 test the whole submit path against in-memory fakes |
| **Adapter (anti-corruption)** | `VendorGateway` trait, `NorenGateway` impl | Confines every vendor quirk — paisa conversion, `acGuiOrdId` semantics, the `RED`/`PRE-RED` reject codes — to one implementation. `hld.md` §22 calls the adapter boundary an ACL in all but name; this is where that becomes literal |
| **Strategy** | `PreTradeChecker` composed of ordered `Check` implementations | `REQ-104`/`REQ-105` add rate limits and block checks in Phase 3 without modifying Phase 1 code — new checks are appended to the chain, and `BR-PT-06`'s ordering requirement (blocks evaluated first) becomes an explicit ordering of the chain rather than a comment |
| **Newtype** | `Price`, `Quantity`, `AccountId`, `ClientRef`, `UpdateSeq` | `BR-OL-06` forbids rounding anywhere. A bare `i64` price and a bare `i64` quantity are interchangeable to the compiler; newtypes make transposing them a type error. This is the cheapest correctness mechanism available in Rust and the money path is where it pays |

**Deliberately not used:** no Manager, Helper or Service-with-everything class. The shard runtime orchestrates; every rule lives in a named check or in the state machine.

---

## 4. API Contract & Edge Layer Design

REST over HTTP/2 per `hld.md` §8. `utoipa` generates the OpenAPI spec from these types, satisfying the Stage 8 Swagger gate.

### Endpoints

| Verb | Path | Purpose |
|---|---|---|
| POST | `/v1/orders` | Place an order. Idempotent on `client_ref` |
| PATCH | `/v1/orders/{order_id}` | Amend price, quantity, trigger or validity |
| DELETE | `/v1/orders/{order_id}` | Withdraw the unfilled quantity |
| GET | `/v1/orders` | Order book for a trading day |
| GET | `/v1/orders/{order_id}` | One order, current state |
| GET | `/v1/orders/{order_id}/history` | Immutable event history (`REQ-004`) |
| GET | `/v1/trades` | Trade book |
| GET | `/v1/limits` | Available limit **and `obtained_at`** (`REQ-102`) |
| GET | `/v1/instruments` | Reference data **and `dataset_version`** (§13 seam) |
| WS | `/v1/stream` | Snapshot then deltas, heartbeat, close reasons — full contract in §4.1 |

### Request and response DTOs

```rust
#[derive(Deserialize, ToSchema)]
pub struct PlaceOrderRequest {
    pub client_ref: ClientRef,             // required; OA-1
    pub instrument_id: InstrumentId,
    pub side: Side,                        // Buy | Sell
    pub product: Product,                  // Delivery | Intraday
    pub order_type: OrderType,             // Limit | Market | StopLossLimit | StopLossMarket
    pub validity: Validity,                // Day | ImmediateOrCancel
    pub quantity: Quantity,
    pub disclosed_quantity: Option<Quantity>,
    pub limit_price: Option<Price>,        // required unless Market
    pub trigger_price: Option<Price>,      // required for StopLoss*; vendor rule
    pub instrument_ref_version: u64,       // echoed from GET /instruments
}

#[derive(Serialize, ToSchema)]
pub struct OrderAcceptedResponse {
    pub order_id: Uuid,
    pub client_ref: ClientRef,
    pub state: OrderState,                 // always Submitted on the happy path
    pub accepted_at: DateTime<Utc>,
    pub deduplicated: bool,                // true when this was a retry (BR-OL-01)
}

#[derive(Serialize, ToSchema)]
pub struct OrderView {
    pub order_id: Uuid,
    pub client_ref: ClientRef,
    pub vendor_order_no: Option<String>,
    pub state: OrderState,
    pub quantity: Quantity,
    pub filled_quantity: Quantity,
    pub avg_traded_price: Option<Price>,
    pub reject_reason: Option<String>,     // sanitised for display; §16
    pub reject_source: Option<RejectSource>,
    pub current_as_of: DateTime<Utc>,      // contract obligation, hld §8
}

#[derive(Serialize, ToSchema)]
pub struct LimitsResponse {
    pub available: Price,
    pub obtained_at: DateTime<Utc>,        // REQ-102: age is part of the contract
    pub stale: bool,                       // beyond the 30 s bound
}

#[derive(Serialize, ToSchema)]
pub struct ApiError {
    pub code: ErrorCode,                   // stable machine-readable
    pub message: String,                   // customer-facing, plain language
    pub field: Option<String>,             // which input failed
    pub detail: Option<ErrorDetail>,       // e.g. shortfall, permitted range
}
```

### 4.1 Stream contract — `WS /v1/stream`

**Added at Stage 5c.** The consistency pass found this contract specified by neither low-level design: this document scoped stream *internals* to Stage 5b, and Stage 5b assumed the contract was defined here. It belongs here, because the message envelope and its sequence are server-side facts — in particular the sequence, which must be the same `lNorenUpdateTime` pair established in §9.1 rather than a second ordering scheme invented for the wire.

#### Connection lifecycle

| Step | Behaviour |
|---|---|
| 1. Connect | Session cookie carries identity. **The server derives the account; the client never names one.** A connection serves exactly one account (`hld.md` §7.8) |
| 2. Snapshot | The server sends **exactly one `snapshot` frame before any `delta`** (`REQ-500`). This ordering is a server guarantee, not a client assumption |
| 3. Deltas | Incremental frames, each carrying the same sequence pair the order event carries |
| 4. Heartbeat | Every 2 s regardless of activity (`hld.md` §13) |
| 5. Resume | Every reconnection repeats from step 2 — a full snapshot, never a replay of missed deltas (`REQ-503`, `BR-RT-03`) |

#### Frame envelope

```rust
#[derive(Serialize, ToSchema)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum StreamFrame {
    /// Exactly one, first, before any delta.
    Snapshot {
        orders: Vec<OrderView>,
        positions: Vec<PositionView>,     // empty until Phase 2
        holdings: Vec<HoldingView>,       // empty until Phase 2
        server_time: DateTime<Utc>,
        snapshot_id: Uuid,                // deltas reference the snapshot they follow
    },
    Delta {
        entity: EntityKind,               // Order | Position | Holding | Trade
        stream_seq: u64,                  // per-connection, gapless — TRANSPORT ordering
        snapshot_id: Uuid,                // a delta for a superseded snapshot is discarded
        payload: serde_json::Value,       // carries the ENTITY's own version, see below
    },
    /// Every 2 s regardless of activity — this is what lets the client distinguish
    /// "no changes to send" from "not connected".
    Heartbeat { server_time: DateTime<Utc> },
    /// Sent before an intentional close so the client can classify the cause
    /// rather than inferring it from a socket error.
    Closing { reason: CloseReason },
}

#[derive(Serialize, ToSchema)]
#[serde(rename_all = "snake_case")]
pub enum CloseReason { SessionExpired, ConnectionLimitExceeded, ServerShutdown, ProtocolViolation }
```

**`server_time` on the heartbeat is load-bearing, not decorative.** The client performs all staleness arithmetic against it rather than the device clock, so a device with a wrong clock cannot make a current view appear stale or a stale view appear current (`hld.md` §13). It is on the snapshot too, so the client has it before the first heartbeat.

**`snapshot_id` closes a race the earlier design left open.** On reconnection a delta from the previous connection can still be in flight. Tagging every delta with the snapshot it follows means a stale delta is discarded rather than applied to a newer baseline — the wire-level counterpart of `BR-OL-03`'s monotonic rule.

#### Transport ordering and entity ordering are different things

An earlier draft of this envelope carried `seq: UpdateSeq` on every delta. That was wrong, and the reason is worth stating because it is easy to reintroduce: **`UpdateSeq` is the vendor's `lNorenUpdateTime` pair (§9.1), and only orders and trades have one.** A position is derived from trades by our own arithmetic; a holding is derived from settlement. Neither has a vendor update time, so the envelope demanded a field three of its four entity kinds could not populate.

The two concerns are therefore separated:

| Concern | Field | Scope | Purpose |
|---|---|---|---|
| **Transport ordering** | `stream_seq` | Per connection, assigned by the gateway, gapless from 1 | Lets the client detect a dropped frame — a gap means the connection is unreliable and must resume, regardless of which entities were involved |
| **Entity ordering** | Inside `payload` | Per entity, meaningful only to that entity | `OrderView` carries the `UpdateSeq` pair; `PositionView` and `HoldingView` carry a server-assigned monotonic `revision`; `Trade` needs neither, being immutable once reported |

A client applying deltas therefore uses `stream_seq` to detect loss and the entity's own field to detect staleness. Conflating them would mean either that a position could not be sequenced at all, or that the transport had to invent a vendor timestamp for entities the vendor never sees.

**`Trade` deltas carry no ordering field beyond `stream_seq`**, deliberately: a trade is immutable once reported and identified by its exchange reference, so there is nothing to order it against. Adding a revision to an immutable entity would invite code that checks it.

#### Close codes mapped to the client's liveness causes

The frontend's `Liveness` union names three causes (`network`, `platform`, `session`). These are what produce them:

| WebSocket close code | `CloseReason` | Client `Liveness.cause` | Client behaviour |
|---|---|---|---|
| 1000 normal, after `Closing{SessionExpired}` | `SessionExpired` | `session` | Stop retrying; prompt re-authentication |
| 1001 going away, after `Closing{ServerShutdown}` | `ServerShutdown` | `platform` | Reconnect with backoff |
| 1008 policy, after `Closing{ConnectionLimitExceeded}` | `ConnectionLimitExceeded` | `platform` | Do not retry this tab; explain the per-account limit |
| 1006 abnormal, no `Closing` frame | — | `network` | Reconnect with backoff |

A `Closing` frame is sent whenever the server closes deliberately, so `1006` unambiguously means the network dropped rather than the server deciding — which is the distinction `REQ-505` requires the client be able to explain.

#### Subscription semantics

**There is no subscribe message.** A connection receives everything for its account: orders and trades always, positions and holdings from Phase 2. Prices are the one exception and are scoped by a `watch` frame carrying instrument identifiers, because a customer holding 200 instruments does not want ticks for all of them at once.

The absence of a general subscription protocol is deliberate: an account's own order flow is small and always wanted, so a subscription mechanism would add a negotiation round trip and a class of "subscribed to the wrong thing" bugs to solve a problem that does not exist at this volume.

#### Connection limit

Per-account concurrent connections are capped. On exceeding it the server closes the **oldest** connection with `Closing{ConnectionLimitExceeded}` and code 1008 — never the newest, because the newest is the one the customer is currently looking at.

### Validation split

| Layer | Validates |
|---|---|
| **Edge (axum extractor)** | Shape and type only — required fields present, numbers parse, enums recognised. No business rules |
| **Shard, in-process (`PreTradeChecker`)** | Everything else: instrument tradeable, session accepts this order type, tick/lot/freeze/band, affordability, depository mandate, block state. All from process-local data (§6.4) |

Business rules live in exactly one place. The edge does not duplicate a tick-size check, because two implementations of one rule diverge.

### Authentication and authorisation

| Endpoint group | AuthN | AuthZ |
|---|---|---|
| All `/v1/*` | Session token from the external identity service, validated by `tower` middleware; **second factor required for the trading session** | `account_id` is taken from the **signed session context**, never from a path, query or body parameter (`hld.md` §16) |
| Mutating (`POST`, `PATCH`, `DELETE`) | As above | Ownership: the order's `account_id` must equal the session's. A mismatch is `404`, not `403` — a `403` confirms the order exists |

### Error responses

Every domain error in §7.6 has exactly one edge representation.

| Domain error | Status | `code` |
|---|---|---|
| `PlaceError::Duplicate` | **200** — returns the existing order | `—` (`deduplicated: true`) |
| `PlaceError::Validation` | 422 | `INVALID_ORDER_PARAMETER` |
| `PlaceError::InstrumentRefStale` | 409 | `REFERENCE_DATA_STALE` |
| `PlaceError::SessionClosed` | 422 | `MARKET_CLOSED` |
| `PlaceError::Unaffordable` | 422 | `INSUFFICIENT_FUNDS` (carries shortfall) |
| `PlaceError::NoMandate` | 422 | `AUTHORISATION_REQUIRED` |
| `PlaceError::InsufficientSellable` | 422 | `INSUFFICIENT_SELLABLE_QUANTITY` |
| `PlaceError::AccountBlocked` | 403 | `TRADING_BLOCKED` |
| `PlaceError::ShardWarming` | 503 + `Retry-After` | `TEMPORARILY_UNAVAILABLE` |
| `PlaceError::VendorUnreachable` | 502 | `COULD_NOT_REACH_MARKET` |
| `AmendError::NoVendorOrderNumber` | 409 | `ORDER_NOT_YET_ACKNOWLEDGED` (OA-4) |
| `AmendError::Terminal` | 409 | `ORDER_ALREADY_COMPLETE` |

**`Duplicate` returning 200 is deliberate.** `BR-OL-01` requires a retry to receive the existing order, not an error. A `409` would push clients toward treating a successful retry as a failure, which is exactly the behaviour that causes double placement.

---

## 5. SOLID Breakdown

- **SRP** — `ShardRuntime` orchestrates and owns no rules; `PreTradeChecker` holds rules and no I/O; `OrderStateMachine` decides transitions and knows nothing of persistence. Merging the checker into the runtime would put business rules behind a struct that also owns a WAL handle and a vendor connection, making the rules untestable without both.
- **OCP** — `PreTradeChecker` is an ordered `Vec<Box<dyn Check>>`. `REQ-104` rate limits and `REQ-105` block checks are added in Phase 3 by appending implementations; no Phase 1 code changes. `BR-PT-06`'s "blocks first" becomes chain position, which is enforceable.
- **LSP** — Every `VendorGateway` implementation must honour the same contract: `place` returns `VendorAck` only when the vendor has accepted the *request*, never implying an order outcome. The test double used in §8 is substitutable precisely because that contract does not mention outcomes.
- **ISP** — `OrderRepository` and `SellableRepository` are separate traits despite sharing a database. The ingest path implements neither, and the position engine (Phase 2) will need `SellableRepository` without order writes. One `Repository` trait would force every consumer to depend on methods it cannot use.
- **DIP** — `ShardRuntime` depends on the `VendorGateway`, `OrderRepository` and `SellableRepository` traits, never on `NorenGateway` or `PgOrderRepository`. Wiring is constructor injection at process start; there is no DI container, because a Rust binary with one composition root does not need one.

---

## 5a. Edge / BFF (HLD §7.1)

Stateless, horizontally scaled. Terminates the customer session, resolves identity, validates request *shape*, and routes to the account-owning shard. It holds no per-account counters — rate limiting lives in the shard (`hld.md` §7.1), precisely because this tier's replica count varies with load.

### Shard routing — the mechanism the review found undesigned

The order service is shard-affine and rejects work it does not own (`PlaceError::NotOwner`). Something must therefore know which shard owns an account, and that mapping changes during rebalance.

| Concern | Design |
|---|---|
| Mapping source | A **routing table in Redis**, written only by the shard coordinator, read by every BFF replica. Key `account_id → (shard_id, epoch)` |
| Cache | Each replica caches the table in-process with a short TTL and a pub/sub invalidation channel. A routing decision must not cost a Redis round trip on the write path |
| Rebalance | The coordinator advances the epoch, updates the table, then publishes an invalidation. Replicas refresh on the invalidation rather than on the next TTL expiry |
| Stale routing | The BFF may route to the previous owner during the invalidation window. **The shard rejects it with `NotOwner`, carrying the current epoch**, and the BFF refreshes and retries **once**. A second `NotOwner` is returned to the client as `503` with `Retry-After` |
| Why retry at the BFF | The alternative — returning the first `NotOwner` to the client — would surface a routine, sub-second rebalance as a user-visible failure. One retry absorbs the window; two would risk masking a genuine routing fault |
| Unknown account | `404`, never a guess. A missing mapping means the account is not yet assigned, which is a provisioning problem, not a routing one |

**The BFF is deliberately not authoritative about ownership.** It routes on a hint and the shard corrects it. Making the BFF authoritative would require it to participate in the epoch protocol, turning a stateless tier into a stateful one and putting the correctness of exactly-once placement into a component that autoscales.

### Responsibilities and non-responsibilities

| Does | Does not |
|---|---|
| Terminate TLS-fronted session; resolve identity via the external service | Authenticate — that is the identity service's job |
| Validate request **shape** (types, required fields, enum membership) | Validate business rules — those are in-process in the shard (§6.4) |
| Attach the signed account context | Accept an account from a path, query or body parameter, ever |
| Per-connection and per-IP limits | Per-account rate limits (`REQ-104`) — those need a counter the shard owns |
| Route, retry once on `NotOwner` | Hold order state of any kind |

## 5b. Order Read Projection (HLD §7.10)

Consumes order events and maintains the query-optimised order and trade book (`REQ-005`), and serves the read path that `REQ-502` depends on when streaming fails. Deployed in the `consumer` node pool, scaled on consumer lag.

| Concern | Design |
|---|---|
| Consumer group | Its own group, independent of the position engine and holdings, so a lagging projection cannot stall either |
| Idempotency | Upsert keyed `(order_id, seq_epoch, seq_nanos)`; a redelivered event is a no-op. Uses the §9.1 sequence, never `Kid ID` |
| Ordering | Per-account partitioning guarantees per-order ordering; the projection additionally discards any event not newer than the row's recorded sequence, so it is correct even if partitioning is later changed |
| Write target | PostgreSQL primary; reads served from the replica (`hld.md` §6.2) |
| Lag behaviour | Lag is exported per partition. Beyond the position-freshness target it alerts, and **the read API begins stamping responses with the projection's own `current_as_of`** rather than the request time — so a lagging projection produces a visibly stale answer rather than a confidently wrong one |
| Catch-up after downtime | Resumes from its committed offset. No snapshot or rebuild path is needed: the event log is the source and replay is the recovery |
| Poison message | Dead-lettered to the break queue after bounded retry (`hld.md` §12), never blocking its partition |

**Why the projection is separate from the stream gateway**, given both serve order state: `REQ-502` requires the read API to work *when live delivery has failed*. A shared component cannot satisfy a requirement that one of two things survives the other. This is stated in `hld.md` §7.8 and repeated here because the temptation to merge them is real and the requirement forbidding it is easy to miss.

## 5c. Vendor Adapters (HLD §7.4, §7.4a)

Three binaries sharing the `vendor-ffi` crate, deployed one per vendor lane on the `adapter` node pool. This is the platform's highest-risk module: it carries the licence constraint (`AR-1`), the C++ shim, and the only `unsafe` code in the system.

### Per-lane responsibilities

| Adapter | Lane | Calls | Failure posture |
|---|---|---|---|
| `adapter-fast` | Transactional | `PlaceOrder`, `ModifyOrder`, `CancelOrder`, `GetOrderMargin2`, `GetOrderNumberByGui` | Loss fails the submit; the order is recorded rejected and the customer told it never reached the market |
| `adapter-stream` | Streaming | `OrderUpdate`, `FillReport`, `ViewHoldings` callbacks; owns the ingest ring (§6.6) | Loss stops state advancing; detected within the delivery silence limit; recovery re-syncs the partner order book |
| `adapter-service` | Informational | `GetRmsLimits`, scrip master, session calendar, depository mandates | Loss degrades — limits go stale and fail open (`BR-PT-04`); reference data is already resident in the shards and fails closed only if a shard restarts without it |

### Deployment identity — adapters are not interchangeable replicas

The vendor's configuration file carries a highlighted instruction: *"Unique `Client_Name` to be for every instance."* That single line determines how these services deploy.

| Consequence | Detail |
|---|---|
| **StatefulSet, not Deployment** | Identical pods would collide on `Client_Name`. Each replica needs a stable ordinal identity and its own config |
| Config per ordinal | `Client_Name` derived from the pod ordinal, e.g. `orderplat-fast-0@KSPL`. Broker names (`ord_broker`, `req_broker`, `feed_broker`) and endpoints come from the shared config; only the identity varies |
| Scaling | Adding a named ordinal with its own session, **not** raising a replica count. A scale-up is a deliberate operation, not an autoscaler decision |
| Restart | The same ordinal reclaims the same `Client_Name`, so the vendor sees a reconnecting known client rather than a new one |

**Disconnect detection is configured, not implemented.** The same file governs it: `KeepAliveMode` on, `KeepAliveIdleTimeout` 5 s, `ProbeCount` 2, `ProbeInterval` 5 s, `UserTimeout` 14990 ms. A dead connection therefore raises the vendor's disconnect callback in roughly **15 seconds**, and the adapter reacts to that callback rather than running a timeout of its own. These values are configuration, not constants, and belong in §5d's inventory.

### Lifecycle

```
start:
    load CAPI.key from the secrets mount             # file-based, NOT host-bound (AR-1)
                                                     # COZY_LICENSE_FILE_PATH points at it
    Admin_Login(...)                                  # vendor session
    register callbacks for this lane ONLY             # a lane never registers another's
    subscribe (stream lane only)
    report ready                                      # readiness gates traffic

steady state:
    callbacks marshal to owned Rust values and return immediately
    outbound calls carry a per-request correlation id for tracing

connection loss:
    detected by the vendor library's connection-status callback, NOT by timeout —
    the vendor reports broker status per channel (order / request / feed)
    mark not-ready → k8s stops routing to this replica
    reconnect with backoff
    on reconnect, stream lane RE-SYNCS via GetAllOrders(last_seen_epoch, last_seen_nanos)
    before resuming deltas. HQ-6 resolved: the vendor DOES replay — every order
    updated since that timestamp, keyed by the same lNorenUpdateTime pair used as
    our sequence (§9.1), and with (0,0) the whole trading day. Pass the last
    sequence the ingest ring durably committed, not the last one seen in memory.

shutdown:
    stop accepting new work, drain in-flight submissions, then close the session
```

### The safe-wrapper boundary

`unsafe` exists only in `vendor-ffi` and only at the FFI boundary. The invariants the wrapper upholds, each with a safety comment in the code:

| Invariant | Why |
|---|---|
| No vendor-owned pointer outlives its callback | The vendor owns the memory and reuses it; copying immediately is the only safe option |
| No Rust panic crosses into C++ | A panic unwinding through the FFI boundary is undefined behaviour. Every callback body is wrapped in `catch_unwind` |
| No exception crosses from C++ into Rust | Symmetric to the above. The shim is `extern "C"` and exception-free |
| All conversion at the boundary | Paisa, symbol encoding and the `Rejection By` codes are translated in the wrapper, so no vendor representation reaches the domain crate (`OA-5`) |

**Licence handling — corrected at Stage 7.** The vendor offers two models and this design assumes the **CAPI Key**: a key file mounted from the secrets manager, located via `COZY_LICENSE_FILE_PATH`, valid until its half-yearly expiry and **not bound to a host**.

The alternative, a machine-based licence code, is **incompatible with this deployment**: the vendor states it is invalidated by *"any changes to the hostname, IP address, or MAC address"*, and every Kubernetes pod reschedule changes all three. An adapter on a machine-based code would fail on its first eviction, not merely fail to scale — which is why `AR-1` was reassessed as more urgent than originally rated, then resolved by choosing the other model.

Two operational consequences remain regardless of model: the adapter **fails readiness rather than starting degraded** if licence validation fails, because a silently unlicensed adapter that accepts traffic and fails on first use is worse than one that never becomes ready; and expiry is monitored, because a key valid until a half-yearly date is a key that will one day not be.

## 5d. Configuration Inventory

The review found tunables scattered inline as literals, several of which the document itself elsewhere calls correctness parameters. They are collected here with an explicit classification, because a correctness parameter that looks like a performance knob will eventually be tuned as one.

| Parameter | Default | Class | Bound |
|---|---|---|---|
| Write-path budget | 3 ms p99 | **Correctness-adjacent** | Target, alerts on breach; not enforced at runtime |
| Pre-trade check budget | 1 ms p99 | Performance | — |
| Limit staleness bound | 30 s | **Correctness** | Beyond it, limits are marked stale and fail open. Raising it widens the window in which a customer trades against a wrong figure |
| Price staleness limit | 5 s | **Correctness** | Beyond it, derived figures are withheld |
| Delivery silence limit | 5 s | **Correctness** | Beyond it, a view stops claiming to be live. Tunes independently of the price limit |
| Heartbeat interval | 2 s | Performance | Must remain strictly below the delivery silence limit — **a change to one requires a change to the other** |
| Ingest memory ring | ~10 MB, 1 s of peak | Performance | — |
| Ingest disk ring | 2 GB, ~3 min of peak | Performance | — |
| WAL `fsync` interval | Batched, stated maximum | Correctness, but **materially relaxed** — `AR-9` downgraded High → Low once `HQ-6` resolved | Sets the recovery window. The vendor's replay window is the **full trading day** (`GetAllOrders`), so the interval cannot outrun recovery; it is bounded by how much re-sync work a restart should do, not by data loss |
| Shard count | 16 | **Correctness** | Must divide the partition count exactly |
| Partition count | 64 | **Correctness** | Must be an integer multiple of shard count |
| Warm-up target | 15 s per shard | Operational | Sets how early pre-scaling must complete before the open |
| Block confirmation timeout | 1 s | **Correctness** (`BR-RO-01`) | Beyond it the console shows the block unconfirmed |
| Release retry window | 30 s | Operational | — |
| Order rate / value limits | Per account, operator-set | Policy | Owned by risk operations, not engineering |

**Every parameter marked Correctness requires a recorded decision to change**, not a configuration-management ticket. The two marked with a cross-dependency — heartbeat against delivery silence, shard against partition count — are the ones most likely to be changed in isolation and break silently.


## 6. Interface & Skeleton Code

### 6.1 Order placement — the orchestration, in full

This is the method the 3 ms budget applies to. Every line either touches process-local memory or is one of the two permitted I/O calls.

```rust
impl ShardRuntime {
    /// Places an order. Exactly-once on `client_ref` (BR-OL-01).
    ///
    /// I/O performed: exactly one local WAL append, and one vendor submit.
    /// No database call, no cache round trip, no external lookup.
    pub async fn submit(&self, cmd: PlaceOrder) -> Result<OrderAccepted, PlaceError> {
        // 1. Ownership. A request that arrived during a handoff is refused,
        //    never answered on stale state (§7.3).
        if !self.owns(cmd.account_id, cmd.routed_epoch) {
            return Err(PlaceError::NotOwner);
        }
        if self.warming.load(Ordering::Acquire) {
            return Err(PlaceError::ShardWarming);   // hold, do not answer (BR-OL-01)
        }

        // 2. Dedup, in local memory. A retry returns the original order
        //    and never reaches the vendor.
        if let Some(existing) = self.dedup.get(cmd.account_id, &cmd.client_ref) {
            return Ok(OrderAccepted::deduplicated(existing));
        }

        // 3. Pre-trade checks, all against process-local state (§6.4).
        //    A failure here consumes no client_ref: the reference is only
        //    claimed on success, so a corrected retry may reuse it.
        let checked = self.checks.run(&cmd, &self.context())?;

        // 4. Sellable commitment for a delivery sell, local and serialised
        //    by single ownership (hld §7.7). Reserved before release so two
        //    concurrent sells cannot consume the same shares.
        let commitment = if cmd.is_delivery_sell() {
            Some(self.sellable.commit(cmd.instrument_id, cmd.quantity)
                     .map_err(|_| PlaceError::InsufficientSellable)?)
        } else {
            None
        };

        // 5. Claim the reference and append the intent BEFORE submitting.
        //    Order matters: an intent on disk with no vendor call is
        //    recoverable (§7.5); a vendor call with no intent is not.
        let order = OrderAggregate::new(&cmd, self.epoch);
        let offset = match self.wal.append(IntentRecord::from(&order)) {
            Ok(o) => o,
            Err(e) => {
                if let Some(c) = commitment { self.sellable.release(c); }
                return Err(PlaceError::from(e));
            }
        };
        self.dedup.claim(cmd.account_id, cmd.client_ref.clone(), order.order_id);

        // 6. Submit. The only remote call on this path.
        match self.vendor.place(order.to_vendor_params()).await {
            Ok(ack) => {
                self.wal.record_submitted(offset, &ack);
                // Durable record and event emission are asynchronous: the
                // customer is answered before either completes.
                self.spawn_persist(order.clone(), ack);
                Ok(OrderAccepted::new(order))
            }
            Err(VendorError::Rejected { reason, source }) => {
                // Immediate rejection via PutOrderResponse — distinct from an
                // RMS rejection arriving later on the stream lane.
                if let Some(c) = commitment { self.sellable.release(c); }
                self.spawn_persist_rejected(order, reason, source);
                Err(PlaceError::VendorRejected)
            }
            Err(VendorError::Unreachable) => {
                // Outcome unknown. The reference stays claimed and the intent
                // stays on disk; the recovery sweep resolves it by GUI id (OA-2).
                self.wal.record_uncertain(offset);
                Err(PlaceError::VendorUnreachable)
            }
        }
    }
}
```

### 6.2 Amendment and withdrawal

```rust
impl ShardRuntime {
    pub async fn amend(&self, cmd: AmendOrder) -> Result<Amended, AmendError> {
        let order = self.load_local(cmd.order_id).ok_or(AmendError::NotFound)?;

        // Vendor requires acNorenOrdNum for ModifyOrder (OA-4). An order that
        // has not been acknowledged cannot be amended — a vendor constraint,
        // not a product choice.
        let vendor_no = order.vendor_order_no.ok_or(AmendError::NoVendorOrderNumber)?;

        if !OrderStateMachine::permits_amendment(order.state, true) {
            return Err(AmendError::Terminal);
        }
        if cmd.new_quantity < order.filled { return Err(AmendError::BelowFilled); }

        // Only an increase in requirement is assessed (BR-PT-02).
        if let Some(delta) = cmd.requirement_increase(&order) {
            self.checks.affordability(delta, &self.context())?;
        }

        self.wal.append(IntentRecord::amend(&cmd, self.epoch))?;
        self.vendor.modify(cmd.to_vendor_params(vendor_no)).await?;
        Ok(Amended::requested(cmd.order_id))
    }
}
```

Withdrawal follows the same shape with `CancelOrder`, and likewise requires the vendor order number. Neither method mutates the order's state on success: **the state advances only when the vendor reports it**, which is what keeps `BR-OL-03` the single path by which state changes.

### 6.3 State machine

```rust
#[derive(Copy, Clone, PartialEq, Eq, Debug)]
#[repr(i16)]
pub enum OrderState {
    Submitted = 0, PendingAck = 1, Open = 2, TriggerPending = 3,
    PartiallyFilled = 4, Filled = 5, Cancelled = 6, Rejected = 7, Expired = 8,
}

impl OrderStateMachine {
    pub fn is_terminal(s: OrderState) -> bool {
        matches!(s, OrderState::Filled | OrderState::Cancelled
                  | OrderState::Rejected | OrderState::Expired)
    }

    /// Total function. Adding a state without handling it fails to compile.
    pub fn apply(current: OrderState, ev: EventKind)
        -> Result<OrderState, TransitionError>
    {
        use {OrderState::*, EventKind::*};
        if Self::is_terminal(current) {
            return Err(TransitionError::TerminalStateIsFinal { state: current });
        }
        Ok(match (current, ev) {
            (Submitted,  Acked)          => PendingAck,
            (Submitted | PendingAck, NewOpen)      => Open,
            (Submitted | PendingAck, TriggerPend)  => TriggerPending,
            (TriggerPending, Triggered)  => Open,
            (Open | PartiallyFilled, PartialFill)  => PartiallyFilled,
            (Open | PartiallyFilled | TriggerPending, FullFill) => Filled,
            (Open | PartiallyFilled | TriggerPending | Submitted | PendingAck, Cancel) => Cancelled,
            (Open | PartiallyFilled | TriggerPending | Submitted | PendingAck, Reject) => Rejected,
            (Open | TriggerPending, Expire) => Expired,
            (s, e) => return Err(TransitionError::Illegal { from: s, event: e }),
        })
    }
}
```

### 6.4 Pre-trade checks

```rust
pub trait Check: Send + Sync {
    fn name(&self) -> &'static str;
    fn run(&self, cmd: &PlaceOrder, ctx: &ShardContext) -> Result<(), RejectReason>;
}

// Ordered. BR-PT-06 requires blocks first: a blocked account must not
// consume a rate-limit allowance or reach any later check.
pub fn phase1_chain() -> Vec<Box<dyn Check>> {
    vec![
        Box::new(AccountBlockCheck),        // REQ-105 (Phase 3 populates it)
        Box::new(ReferenceVersionCheck),    // §13 seam: client validated against current data
        Box::new(SessionCheck),             // REQ-100, fails closed
        Box::new(InstrumentCheck),          // tradeable today, fails closed
        Box::new(ParameterCheck),           // tick, lot, freeze, band
        Box::new(MandateCheck),             // REQ-103, fails closed
        Box::new(AffordabilityCheck),       // REQ-101, fails OPEN on stale limit
    ]
}

impl Check for AffordabilityCheck {
    fn run(&self, cmd: &PlaceOrder, ctx: &ShardContext) -> Result<(), RejectReason> {
        let snapshot = ctx.limits.get(cmd.account_id);
        // BR-PT-04: affordability fails OPEN. A stale limit does not block the
        // order, because the routing partner re-checks at submission and
        // refusing here would deny a trade the market would have accepted.
        if snapshot.age() > ctx.limit_staleness_bound {
            ctx.metrics.limit_stale.increment();
            return Ok(());
        }
        let required = ctx.margin_model.requirement(cmd, ctx.net_exposure(cmd));
        if required > snapshot.available {
            return Err(RejectReason::Unaffordable {
                required, available: snapshot.available,
                shortfall: required - snapshot.available,
                limit_obtained_at: snapshot.obtained_at,
            });
        }
        Ok(())
    }
}
```

`MandateCheck` is the inverse and the contrast is the point: **it fails closed**, because nothing downstream re-checks depository authorisation on our behalf (`hld.md` §7.2.2).

### 6.5 Applying a vendor update — where §9.1 lives

```rust
impl OrderAggregate {
    /// BR-OL-03. `seq` is the vendor's lNorenUpdateTime pair — the only field
    /// documented as updating on EVERY order update.
    ///
    /// Kid ID and lNorenTimeSecEpoch are NOT usable here: both increment only
    /// on modify and cancel, so three partial fills would share one value and
    /// two would be discarded as stale — silently understating filled quantity.
    pub fn apply_vendor_update(&mut self, u: VendorUpdate) -> Result<Applied, ApplyError> {
        if !u.seq.is_newer_than(self.last_seq) {
            return Ok(Applied::DiscardedStale);      // normal, not an error
        }
        let next = OrderStateMachine::apply(self.state, u.kind)?;
        self.state = next;
        self.last_seq = u.seq;
        if let Some(reason) = u.reject_reason {
            self.reject_reason_raw = Some(reason);   // byte-exact, BR-OL-08
            self.reject_source = u.reject_source;
        }
        Ok(Applied::StateChanged { to: next })
    }

    /// Fills are ORDERED by seq but IDENTIFIED by exchange trade reference:
    /// two fills can share a nanosecond timestamp.
    pub fn apply_fill(&mut self, t: Trade) -> Result<Applied, ApplyError> {
        if self.seen_trades.contains(&t.exchange_trade_ref) {
            return Ok(Applied::DiscardedDuplicate);
        }
        let new_filled = self.filled + t.quantity;
        if new_filled > self.quantity {
            return Err(ApplyError::OverFill { ordered: self.quantity, would_be: new_filled });
        }
        self.avg_price = Some(match self.avg_price {
            None => t.price,
            Some(p) => Self::weighted_avg(p, self.filled, &t),   // BR-OL-05
        });
        self.filled = new_filled;
        self.seen_trades.insert(t.exchange_trade_ref);
        Ok(Applied::Filled { total: self.filled })
    }
}
```

### 6.6 Repository contracts

| Method | Preconditions | Not-found | Errors | Transaction / consistency |
|---|---|---|---|---|
| `OrderRepository::insert_accepted` | Caller holds ownership; `client_ref` claimed in the dedup map | — | `RepoError::UniqueViolation` if `(account, date, client_ref)` exists — treated as **success**, since it proves an earlier attempt persisted | Own transaction; commits. Called asynchronously, off the write path |
| `OrderRepository::append_event` | Event's `seq` is newer than the order's recorded seq | — | `UniqueViolation` on replay is **idempotent success**, not an error | Own transaction. Read-committed sufficient — the primary key makes concurrent appends of the same event a no-op |
| `OrderRepository::load_for_shard` | Shard holds the ownership epoch | Empty vec | `RepoError::Io` | Read-only, read-committed. Bulk, once per ownership change |
| `SellableRepository::load_for_shard` | As above | Empty vec | `RepoError::Io` | Read-only. **Must complete before the shard accepts** (§7.3) |
| `SellableRepository::commit_delta` | Delta computed from the shard's working copy | `RepoError::NotFound` if the row vanished — a reconciliation break, not a retry | `RepoError::VersionConflict` on optimistic-lock mismatch → reload and re-derive, never blind retry | Own transaction. Optimistic via `version`; the DB check constraint is the final guard |
| `VendorGateway::resolve_by_gui` | Called only by the recovery sweep | `Ok(None)` — the vendor never saw it, so the order genuinely did not land | `VendorError::Unreachable` | No transaction; idempotent read |

---

## 7. Concurrency, Thread-Safety & Edge Cases

### 7.1 Why there are almost no locks

Every mutable per-account structure — dedup map, sellable balance, block set, mandate cache — is owned by **exactly one shard task**, and a shard is single-owner for its accounts. Concurrency is handled by *routing*, not by locking: requests for an account are routed to its owner and processed sequentially. `tokio` tasks are pinned per shard so an account's state never crosses a thread.

This is what makes the 3 ms budget attainable. A shared, lock-protected dedup map at 5,000 orders/sec would be a contention point on the hottest path in the system.

### 7.2 The mechanisms that are needed, and why each fits

| Concern | Mechanism | Why this one |
|---|---|---|
| Two concurrent delivery sells consuming the same shares | **Single-owner in-memory decrement**, no lock | The shard model already serialises. A distributed lock would add a network round trip to a 3 ms path to solve a problem ownership already solved |
| Shard's sellable copy versus the durable row | **Optimistic locking** (`version` column) plus a **check constraint** | Conflicts are rare — one writer per account — so pessimistic locking would pay a cost for a case that almost never occurs. The constraint catches what optimism misses |
| Ownership handoff | **Epoch-fenced lease**; every WAL write and vendor submit carries its epoch, stale epochs refused at the log | Two owners briefly accepting would double-place. Fencing makes the overlap a refusal window, not a duplication window |
| Vendor callback versus publisher | **Lock-free SPSC ring**, callback appends, writer drains | The callback must never block (`hld.md` §7.4a). A mutex would let a slow writer stall the vendor's delivery thread |
| Duplicate vendor updates | **Sequence comparison** (`UpdateSeq`) | At-least-once delivery is the only guarantee available; comparison is cheaper and more robust than deduplication state |
| Duplicate fills | **Exchange trade reference set** | Two fills can share a nanosecond, so sequence alone cannot identify them |

### 7.3 Warm-up and the refusal window

A shard assuming ownership loads four per-account structures concurrently (`hld.md` §7.2.1) and **refuses** — rather than answers — until all four complete. `PlaceError::ShardWarming` returns `503` with `Retry-After`.

Refusing is correct: answering from a partially-loaded dedup map could accept a duplicate, and answering from a partially-loaded sellable cache could permit an oversell. A customer retrying after a `503` loses a second; a customer whose order is placed twice loses money.

### 7.4 Error taxonomy

```rust
pub enum PlaceError {
    NotOwner, ShardWarming,
    Validation(RejectReason), InstrumentRefStale { current: u64 },
    SessionClosed { session: SessionState },
    Unaffordable { required: Price, available: Price, shortfall: Price },
    NoMandate, InsufficientSellable { requested: Quantity, sellable: Quantity },
    AccountBlocked { reason: Option<String> },
    VendorRejected, VendorUnreachable, Wal(WalError),
}

pub enum ApplyError {
    Transition(TransitionError),
    OverFill { ordered: Quantity, would_be: Quantity },
    UnknownOrder { vendor_order_no: String },   // → break queue, never discarded
}
```

`UnknownOrder` is deliberately not silent: the PRD requires an update for an unrecognised order to be retained and surfaced as a break, never dropped.

### 7.5 Edge cases with concrete resolutions

| Scenario | Resolution |
|---|---|
| Crash between WAL append and vendor submit | Replay finds an intent with no submission record. The sweep calls `resolve_by_gui`; `Some(no)` means it landed and the order is adopted, `None` means it did not and the order is rejected with the reference released |
| Crash between submit and response | Same path. This is why the intent is written **first** — the reverse order leaves a placed order with no local record |
| Fill arrives before the acknowledgement | Both are applied in sequence order; the state machine permits `Submitted → Filled` transitively via `Cancel`/`Reject`/`FullFill` arms. The customer never sees a fill against an order shown as unaccepted |
| Same fill reported twice | `seen_trades` makes it a no-op; filled quantity and average price unchanged |
| Update for an unknown order | `ApplyError::UnknownOrder` → break queue, retained |
| Amendment requested while a fill is being applied | Both serialise on the owning shard. The amendment's requirement is computed against post-fill quantity |
| Reference data changes mid-session | `ReferenceVersionCheck` rejects `409`; the client refreshes and resubmits with the current version |
| Vendor returns a rejection with an empty reason | Stored as empty, displayed as a generic message with the `reject_source` code. Never fabricated |

---

## 8. Test Strategy

### Unit tests — no database, no vendor

| Target | Scenarios |
|---|---|
| `OrderStateMachine::apply` | Every legal transition; every terminal state rejects every event; **property test**: no event sequence ever leaves a terminal state |
| `OrderAggregate::apply_vendor_update` | Newer seq applies; equal seq discards; older seq discards; **regression test named for the trap**: three fills sharing a Kid-ID-equivalent value all apply, because seq is the update-time pair |
| `apply_fill` | Weighted average across partial fills; duplicate trade ref is a no-op; over-fill is an error; **property test**: average price always lies between min and max traded price — the check that would have caught the ₹560 error |
| `PreTradeChecker` | Each check rejects its own case; chain order verified — a blocked account never reaches affordability; **stale limit passes** (fail-open), **stale mandate rejects** (fail-closed) |
| `SellableCache` | Commit reduces sellable; release restores exactly once; double release is a no-op; commit beyond sellable fails |

### Integration tests — real Postgres via `testcontainers`, vendor faked

| Scenario | Asserts |
|---|---|
| Place → ack → partial fill → full fill | Order, events and trades all consistent; event count matches transitions |
| **Two concurrent delivery sells for the full holding** | Exactly one succeeds; the other gets `InsufficientSellable`; the DB check constraint never fires, proving the shard caught it first |
| **Same `client_ref` submitted concurrently ten times** | One order created, ten `deduplicated: true` responses, one vendor call |
| **Ownership handoff mid-flight** | Requests during the window are refused, never double-placed; post-handoff the new owner has the dedup entry |
| Crash after WAL append, before submit | Replay plus `resolve_by_gui` resolves to exactly one outcome |
| Vendor rejects on `PutOrderResponse` | Sellable commitment released; order `Rejected`; reason stored byte-exact |
| Out-of-order and duplicated vendor updates replayed | Final state identical to in-order delivery — the property the whole ingest design rests on |

### Mocking boundaries

| Layer | Approach | Why |
|---|---|---|
| Repositories | In-memory fakes for unit tests, real Postgres for integration | Orchestration correctness is testable without a DB; schema constraints are not |
| `VendorGateway` | Scripted fake returning canned `VendorAck`/`VendorError`, plus a **replay fake** driving recorded `tsOrderUpdate` sequences | The vendor library needs RHEL, a licence and a live connection — unusable in CI. Replay is how out-of-order handling gets tested at all |
| WAL | Real, on `tmpfs` | Its crash semantics are the thing under test; a fake would test nothing |
| Redpanda | Real, via `testcontainers` | Consumer idempotency depends on actual redelivery behaviour |

**Every concurrency mechanism in §7.2 has a test above**: single-owner decrement (concurrent sells), epoch fencing (handoff), sequence comparison (out-of-order replay), trade-reference dedup (duplicate fill), optimistic locking (version conflict under concurrent commit).

---

# Part II — Phase 2 and Phase 3

Part I designed Phase 1 to full depth. This part extends the same design language to the remaining backend services. It is shorter per component not because the depth bar has dropped, but because Part I established the mechanisms — shard affinity, the WAL, sequence handling, the error taxonomy — that these components reuse rather than reinvent.

## 9. Position Engine (Phase 2 — `REQ-300`–`REQ-305`)

### 9.1 Vendor finding that shapes this design

The vendor's own documentation states: *"When any traded entry is received from the exchange, API will callback **FillReport**, **ViewHoldings**"* — and separately, *"even OrderUpdate will be called simultaneously."* Three callbacks fire per execution.

`GetPositions` and `ViewHoldings` also exist as pull calls returning the partner's own position and holding view.

**This does not change who owns the calculation.** `BR-PS-01` is unambiguous: a position changes only when a trade executes, derived from our trades. Adopting the partner's figure would make our positions unreconcilable against our own trade record, which is the property `REQ-303` exists to guarantee.

**It does add a continuous cross-check the HLD did not have.** The partner's pushed view becomes a *comparison* source, not a *source of truth*:

| Source | Role |
|---|---|
| Our trades → our arithmetic | **Authoritative.** What the customer sees, and what `REQ-303` requires be reproducible |
| Partner's pushed position/holding view | **Comparison only.** Divergence raises a break immediately rather than waiting for end-of-day reconciliation |

This closes stress-test scenario 3 from the HLD review, which noted that position-versus-trade divergence between daily reconciliations was undetectable. It is now detectable within seconds, using data the vendor sends unprompted.

### 9.2 Trade application

```rust
pub struct PositionKey { pub account_id: AccountId, pub instrument_id: InstrumentId,
                         pub product: Product, pub trade_date: NaiveDate }

pub struct Position {
    pub net_qty: Quantity,        // signed: positive long, negative short
    pub avg_price: Price,         // paisa; open side only
    pub realised: Money,          // paisa, signed
    seen_trades: HashSet<TradeRef>,
}

impl Position {
    /// Implements hld.md §7.6.1 exactly. The three cases are exhaustive and the
    /// reversal is genuinely two operations — a single weighted average would
    /// produce an average price outside the range of any price traded.
    pub fn apply(&mut self, t: &Trade) -> Result<Applied, ApplyError> {
        if !self.seen_trades.insert(t.exchange_trade_ref.clone()) {
            return Ok(Applied::DiscardedDuplicate);      // BR-PS-02
        }
        let signed = t.quantity * t.side.as_i64();
        let opening = self.net_qty == 0 || self.net_qty.signum() == signed.signum();

        if opening {
            let total = self.net_qty + signed;
            self.avg_price = Price::weighted(self.avg_price, self.net_qty, t.price, signed);
            self.net_qty = total;
        } else if signed.abs() <= self.net_qty.abs() {
            // Reduce: average price is UNCHANGED (BR-PS-04)
            self.realised += Money::realised(signed.abs(), t.price, self.avg_price, self.net_qty.signum());
            self.net_qty += signed;
        } else {
            // Reverse: close everything at the old average, then open fresh (BR-PS-05)
            self.realised += Money::realised(self.net_qty.abs(), t.price, self.avg_price, self.net_qty.signum());
            self.net_qty += signed;
            self.avg_price = t.price;          // NOT a blend
        }
        Ok(Applied::PositionChanged)
    }
}
```

**`Money::realised` carries the sign discipline.** `qty * (trade_price − avg_price) * position_sign`. Omitting the final factor is silent: it only manifests as a sign flip on short positions, which a delivery-only Phase 2 would never surface in testing.

### 9.3 Unrealised P&L and staleness

Computed at read time, never stored — a stored unrealised figure is stale the instant a tick moves. Withheld entirely when the underlying price is older than the price staleness limit (`REQ-301`, `BR-PS-06`); the API returns `unrealised: null` with `price_as_of`, never a last-known value dressed as current.

### 9.4 Daily rebuild

`REQ-303` requires the displayed position be exactly reproducible from the trades listed. The rebuild is therefore not a repair mechanism but the same function replayed:

```rust
pub fn rebuild(trades: impl Iterator<Item = Trade>) -> HashMap<PositionKey, Position> { /* fold apply() */ }
```

Run at start of day before market open (§18.4 step 4 dependency). A rebuild producing a different result from the live-maintained position is a **defect in the arithmetic, not a data problem**, and alerts as such.

## 10. Holdings Service (Phase 2 — `REQ-400`–`REQ-403`)

### 10.0 Who owns `committed_qty` — exactly one component

An earlier draft of this part gave `HoldingsService` a `commit_for_sell` method, which contradicted Part I §7.1's statement that the sellable balance is owned by **exactly one shard task**. Two components able to commit the same quantity is precisely the condition that produces an oversell, and it is the same defect the HLD carried at its first review in a different form. The ownership is therefore stated explicitly rather than left to be inferred from two sections that disagreed:

| Concern | Owner | Not the owner |
|---|---|---|
| **Admission control** — may this sell be released? | **The account's order shard**, in-memory, serialised by single ownership (Part I §7.2) | Holdings has no say and no method to express one |
| **Durable record** of settled, unsettled, committed | **Holdings**, in PostgreSQL | The shard holds a working copy, never the record |
| **Computing a commitment delta** | The shard | Holdings **never computes one** — it persists what the shard decided |
| **Settlement transitions** | Holdings, driven by the end-of-day chain | The shard is not involved; it reloads on next warm-up |

`SellableRepository::commit_delta` is therefore named for what it does: it writes a decision made elsewhere. A method named `commit` on a holdings-facing trait would invite a second caller, which is how this defect arose the first time — and how it very nearly arose a second time, when the fix for it initially gave `HoldingsRepository` a parallel writer.

**One table, two traits, with no overlapping method.** `SellableRepository` (Part I) is the **shard's only** interface to this table: `load_for_shard` for warm-up and `commit_delta` to persist a decision. `HoldingsRepository` (Part II) covers settlement, purchase history and verification flags, and deliberately has **no warm-up loader and no commitment writer** — an earlier draft gave it both, which would have recreated the two-writer condition this section exists to prevent, one layer down. If holdings needs the shard's view it reads the same table through the same narrow trait; it does not grow a parallel method.

### 10.1 Sellable quantity — the durable side

Part I §7.2 designs the shard-local working balance. This is the system of record behind it.

```
sellable = settled + unsettled − committed − encumbered
```

| Transition | Trigger | Effect |
|---|---|---|
| Commit | Delivery sell **released** (not filled) | `committed += qty` — this is what prevents two concurrent sells consuming the same shares (`BR-HD-02`) |
| Release | Sell rejected, cancelled or expired | `committed -= qty`, exactly once (`BR-HD-03`) |
| Settle in | Purchase reaches settlement date | `unsettled -= qty; settled += qty` |
| Settle out | Sale reaches settlement date | `committed -= qty; settled -= qty` |

The `committed_within_holding` check constraint in §2 is the final guard: no path, including a manual correction, can persist an oversold state.

### 10.2 Depository as authority

`BR-HD-04`: where our settled quantity and the depository's differ, **the depository is the record and the difference is a break**. The service never silently adopts the depository figure — it raises a break and marks the holding as being verified to the customer (`REQ-403`).

### 10.3 Reconciliation

```rust
pub enum ReconOutcome {
    Clean { compared: usize },
    CleanWithBreaks { compared: usize, breaks: Vec<Break> },
    NotRun { reason: NotRunReason },     // never silently absent
}
```

Exactly one outcome per trading day (`REQ-403`). A day with no recorded outcome alerts in its own right — a chain that never ran is otherwise indistinguishable from one that ran clean.

## 11. End-of-Day Chain (Phase 2)

Implements `hld.md` §18.4's six ordered steps. Each is idempotent and resumable; the chain halts rather than skipping forward.

```rust
#[async_trait]
pub trait EodStep: Send + Sync {
    fn name(&self) -> &'static str;
    fn depends_on(&self) -> &[&'static str];
    async fn run(&self, date: NaiveDate, ctx: &EodContext) -> Result<StepOutcome, EodError>;
}

pub async fn run_chain(date: NaiveDate, steps: &[Box<dyn EodStep>], ctx: &EodContext)
    -> ChainOutcome
{
    let mut done = HashSet::new();
    for step in steps {
        if !step.depends_on().iter().all(|d| done.contains(d)) {
            // Halt, do not skip. Downstream steps record NotRun with a reason —
            // an outcome materially different from clean.
            return ChainOutcome::HaltedAt { step: step.name(), reason: HaltReason::DependencyFailed };
        }
        match step.run(date, ctx).await {
            Ok(o) => { ctx.record(step.name(), date, &o).await; done.insert(step.name()); }
            Err(e) => return ChainOutcome::HaltedAt { step: step.name(), reason: HaltReason::Failed(e) },
        }
    }
    ChainOutcome::Complete
}
```

**Position close-off waits, but not forever.** Step 4 requires every order terminal, which the silent-ack scenario (§15.1) can prevent indefinitely. It waits a bounded period, then proceeds and records the unresolved orders as *exposure carried past the session*. A day that cannot be closed is worse than a day closed with a named exception.

## 12. Advanced Order Coordinator (Phase 3 — `REQ-200`–`REQ-205`)

**Designed against the corrected model** (PRD iteration 17, `hld.md` §7.5.2). The coordinator does **not** arm, amend or cancel protective legs.

### 12.1 What placement actually sends

```rust
pub fn to_vendor_params(&self) -> OrderParams {
    let mut p = OrderParams::from(&self.entry);
    match self.kind {
        Linked::Cover { stop_loss } => {
            p.product = Product::Cover;              // "H"
            p.book_loss_price = Some(stop_loss);     // MANDATORY for H
        }
        Linked::Bracket { stop_loss, target } => {
            p.product = Product::Bracket;            // "B"
            p.book_loss_price = Some(stop_loss);     // MANDATORY for B
            p.book_profit_price = Some(target);      // MANDATORY for B
        }
    }
    p   // ONE order. The partner creates and manages the legs.
}
```

### 12.2 Lifecycle

| Action | Vendor call | Note |
|---|---|---|
| Exit | `ExitCoverOrder(noren_ord_num)` / `ExitBracketOrder(...)` | Parent order number only — there is no leg to address |
| Re-place a leg | `RegenerateCoverOrder(...)` / `RegenerateBracketOrder(...)` | Implements `REQ-205` directly |
| Leg status | Derived from `OrderUpdate` | Reported, never inferred from our own actions |

**Three risks Part I's earlier model carried are simply absent**: no arm-on-fill window, no one-cancels-the-other race, and no leg-cancellation failure to retry. What remains is honest reporting of what the partner tells us.

### 12.3 After-market queue

The only genuinely stateful part of this component. Queued orders live in PostgreSQL (not the WAL — the gap is hours, not milliseconds), are released on the **market-calendar session-open event** rather than a wall clock, and re-run every live-data-dependent check including affordability at release. Release goes through the ordinary order path, so a retried release cannot double-place.

## 13. Risk Operations (Phase 3 — `REQ-600`–`REQ-605`)

### 13.1 Block propagation

Implements `hld.md` §7.9.1. The mechanism matters because a block must take effect in 1 second across 16 shards.

```rust
pub async fn block_account(&self, cmd: BlockAccount) -> Result<BlockOutcome, RiskError> {
    let record = self.repo.record_block(&cmd).await?;              // 1. durable first
    self.control.publish(ControlMsg::Block(record.clone())).await?; // 2. dedicated topic
    match timeout(Duration::from_secs(1), self.await_ack(record.id)).await {
        Ok(Ok(())) => Ok(BlockOutcome::Confirmed),                  // 4. shard acked
        _ => Ok(BlockOutcome::NotConfirmed {                        // 5. HONEST failure
            recorded: true, effective: false,
            message: "Block recorded but not confirmed by the owning shard. \
                      Trading may still be possible on this account.",
        }),
    }
}
```

**Step 5 is the requirement.** `BR-RO-01` demands all-or-nothing, and showing "blocked" on the strength of a database write would display a state the platform has not achieved. A risk desk acting on a block it wrongly believes is in force is worse off than one told the block failed.

### 13.2 Square-off — and a rejected vendor alternative

The vendor exposes `SqrOffEntity`, a partner-side bulk square-off. **Rejected**, and the reason is specific: `BR-RO-05` requires square-off orders to pass through the same validation, affordability check and audit as a customer's own, and to be attributable per position. A bulk vendor call produces neither per-position outcomes (`BR-RO-06`) nor our audit trail. The latency saving does not justify losing the accountability, on the one action the platform takes without the customer's consent.

Scope is **frozen at enumeration**: a position opened after the run starts belongs to the next run, so a run can actually complete.

## 13a. Class Diagram — Phase 2 and Phase 3 Components

```mermaid
classDiagram
    class Position {
        -net_qty Quantity
        -avg_price Price
        -realised Money
        -seen_trades HashSet~TradeRef~
        +apply(t Trade) Result~Applied, ApplyError~
        +unrealised(last Price, as_of Instant) Option~Money~
    }
    class PositionEngine {
        -positions HashMap~PositionKey, Position~
        +on_fill(t Trade) Result~(), ApplyError~
        +rebuild(trades Iterator~Trade~) Result~(), ApplyError~
        +cross_check(partner PartnerPositionView) Vec~Divergence~
    }
    class HoldingsService {
        +apply_settlement(s SettlementRecord) Result~(), HoldingsError~
        +purchases_for(a AccountId, i InstrumentId) Result~Vec~Purchase~, HoldingsError~
        +mark_under_verification(a AccountId, i InstrumentId) Result~(), HoldingsError~
    }
    class Reconciler {
        +run(date NaiveDate) Result~ReconOutcome, EodError~
        -compare(ours Snapshot, theirs Snapshot) Vec~Break~
    }
    class EodStep {
        <<trait>>
        +name() str
        +depends_on() Vec~str~
        +run(date NaiveDate, ctx EodContext) Result~StepOutcome, EodError~
    }
    class EodChain {
        -steps Vec~Box~dyn EodStep~~
        +run(date NaiveDate) ChainOutcome
    }
    class LinkedOrderCoordinator {
        +place(cmd PlaceLinked) Result~OrderAccepted, PlaceError~
        +exit(id LinkedOrderId) Result~(), VendorError~
        +regenerate(id LinkedOrderId) Result~(), VendorError~
        +on_partner_update(u VendorUpdate) LegStatus
    }
    class AmoQueue {
        +enqueue(o QueuedOrder) Result~(), RepoError~
        +release_for_session(s SessionOpen) Vec~ReleaseOutcome~
    }
    class RiskOpsService {
        +block(cmd BlockAccount) Result~BlockOutcome, RiskError~
        +square_off(run SquareOffRun) Result~RunOutcome, RiskError~
        +set_limit(cmd SetLimit) Result~(), RiskError~
    }
    class PositionRepository {
        <<trait>>
        +load_day(a AccountId, d NaiveDate) Result~Vec~Position~, RepoError~
        +persist(p Position) Result~(), RepoError~
        +trades_for(k PositionKey) Result~Vec~Trade~, RepoError~
    }
    class HoldingsRepository {
        <<trait>>
        +load_balance(a AccountId, i InstrumentId) Result~Option~SellableRow~, RepoError~
        +apply_delta(d SellableDelta) Result~(), RepoError~
        +settle(s SettlementRecord) Result~(), RepoError~
    }
    class EodRepository {
        <<trait>>
        +record_outcome(step str, d NaiveDate, o StepOutcome) Result~(), RepoError~
        +outcome_for(step str, d NaiveDate) Result~Option~StepOutcome~, RepoError~
        +open_breaks(d NaiveDate) Result~Vec~Break~, RepoError~
    }
    class RiskRepository {
        <<trait>>
        +record_block(b BlockRecord) Result~BlockId, RepoError~
        +record_action(a OperatorAction) Result~(), RepoError~
        +active_blocks_for_shard(s ShardId) Result~Vec~BlockRecord~, RepoError~
    }
    PositionEngine *-- Position
    PositionEngine o-- PositionRepository
    HoldingsService o-- HoldingsRepository
    Reconciler ..|> EodStep
    EodChain o-- EodStep
    EodChain o-- EodRepository
    LinkedOrderCoordinator *-- AmoQueue
    LinkedOrderCoordinator o-- VendorGateway
    RiskOpsService o-- RiskRepository
    RiskOpsService ..> ControlTopic : publishes blocks
```

**Patterns added beyond Part I's set:**

| Pattern | Where | Why |
|---|---|---|
| **Chain of Responsibility** | `EodChain` over `EodStep` | The six end-of-day operations have a declared dependency order (`hld.md` §18.4). Expressing it as `depends_on()` data rather than call sequence means the chain can refuse to skip forward, which is the property that stops a reconciliation running against un-finalised positions |
| **Template Method** *(rejected)* | Considered for `EodStep` | Rejected: the six steps share almost no structure beyond "record exactly one outcome". A template would force a shape onto operations whose only commonality is their contract, so the trait carries the contract and nothing else |

## 13b. API Contract — Phase 2 and Phase 3

Part I's §4 covered the Phase 1 surface only. These are the endpoints the later phases add. Same auth model throughout: `account_id` from the signed session context, never a parameter.

| Verb | Path | Requirement | AuthZ |
|---|---|---|---|
| GET | `/v1/positions` | `REQ-300`, `REQ-301` | Own account |
| GET | `/v1/positions/{position_id}/trades` | `REQ-303` | Own account |
| POST | `/v1/positions/{position_id}/exit` | `REQ-302` | Own account |
| POST | `/v1/positions/{position_id}/convert` | `REQ-304` | Own account |
| GET | `/v1/holdings` | `REQ-400`, `REQ-401` | Own account |
| GET | `/v1/holdings/{isin}/purchases` | `REQ-404` | Own account |
| GET | `/v1/ops/flow` | `REQ-600` | Operator + `view` capability |
| POST | `/v1/ops/accounts/{account_id}/block` | `REQ-601` | Operator + `block` capability, reason mandatory |
| DELETE | `/v1/ops/accounts/{account_id}/block` | `REQ-601` | Operator + `block` capability, reason mandatory |
| POST | `/v1/ops/square-off` | `REQ-602` | Operator + `square_off` capability, explicit confirmation |
| PUT | `/v1/ops/accounts/{account_id}/limits` | `REQ-603` | Operator + `limit_change` capability |
| GET | `/v1/ops/breaks` | `REQ-605` | Operator + `view` capability |
| GET | `/v1/ops/audit` | `REQ-604` | Operator + `view` capability |

```rust
#[derive(Serialize, ToSchema)]
pub struct PositionView {
    pub position_id: Uuid,
    pub instrument_id: InstrumentId,
    pub product: Product,
    pub net_quantity: Quantity,           // signed
    pub avg_entry_price: Price,
    pub realised: Money,
    pub unrealised: Option<Money>,        // null when price stale — REQ-301
    pub last_price: Option<Price>,
    pub price_as_of: Option<DateTime<Utc>>,
    pub current_as_of: DateTime<Utc>,
    pub square_off_at: Option<DateTime<Utc>>,   // REQ-305
}

#[derive(Serialize, ToSchema)]
pub struct HoldingView {
    pub isin: String,
    pub total_quantity: Quantity,
    pub settled_quantity: Quantity,
    pub unsettled_quantity: Quantity,
    pub sellable_quantity: Quantity,
    pub not_sellable_reason: Option<NotSellableReason>,   // REQ-401: why they differ
    pub settlement_date: Option<NaiveDate>,
    pub avg_cost: Price,
    pub current_value: Option<Money>,     // null when price stale
    pub under_verification: bool,          // REQ-403: unresolved break
}

#[derive(Deserialize, ToSchema)]
pub struct ConvertPositionRequest {
    pub quantity: Quantity,                // partial conversion permitted
    pub to_product: Product,
}

#[derive(Deserialize, ToSchema)]
pub struct BlockAccountRequest {
    pub reason: String,                    // mandatory — BR-RO-03
    pub reduce_only: bool,                 // BR-RO-02 variant
}

#[derive(Serialize, ToSchema)]
pub struct BlockAccountResponse {
    pub confirmed: bool,                   // false ⇒ recorded but NOT in force
    pub effective_at: Option<DateTime<Utc>>,
    pub message: String,
}
```

**Two contract decisions carry requirements directly.** `not_sellable_reason` is a field rather than prose because `REQ-401` requires the customer be told *why* sellable differs from total. `BlockAccountResponse.confirmed` is a field rather than an HTTP status because a recorded-but-unconfirmed block is neither success nor failure — it is a distinct state the operator must see (`BR-RO-01`).

### Error responses — Phase 2 and 3 additions

| Domain error | Status | `code` |
|---|---|---|
| `PositionError::NotFound` | 404 | `POSITION_NOT_FOUND` |
| `PositionError::AlreadyClosed` | 409 | `POSITION_ALREADY_FLAT` |
| `HoldingsError::InsufficientSellable` | 422 | `INSUFFICIENT_SELLABLE_QUANTITY` |
| `HoldingsError::ConversionWindowClosed` | 422 | `CONVERSION_WINDOW_CLOSED` |
| `RiskError::InsufficientAuthority` | 403 | `CAPABILITY_REQUIRED` |
| `RiskError::BlockNotConfirmed` | **200** with `confirmed: false` | — |
| `RiskError::SquareOffIncomplete` | 207 | `PARTIAL_SQUARE_OFF` |
| `EodError::DependencyFailed` | 409 | `EOD_CHAIN_HALTED` |

`BlockNotConfirmed` returns 200, not an error status, deliberately: the block *was* recorded and the audit trail exists. Returning 5xx would imply nothing happened, which is false and would push an operator to retry rather than investigate.

## 13c. Repository Contracts — Phase 2 and Phase 3

Same rigour as Part I §6.6. Every method states preconditions, not-found behaviour, errors and transactional guarantee.

| Method | Preconditions | Not-found | Errors | Transaction / consistency |
|---|---|---|---|---|
| `PositionRepository::load_day` | Trade date is the current or a closed-off day | Empty vec — an account with no trades has no positions, which is not an error | `RepoError::Io` | Read-only, read-committed. Bulk, once at start of day |
| `PositionRepository::persist` | Position derived from applied trades only | — | `RepoError::Io`. **No version conflict possible** — one consumer per partition owns the key | Own transaction, commits. Idempotent: re-persisting an unchanged position is a no-op |
| `PositionRepository::trades_for` | — | Empty vec | `RepoError::Io` | Read-only. Must return **every** contributing trade — `REQ-303` requires the displayed figures be reproducible from exactly this list |
| `HoldingsRepository::load_balance` | — | `Ok(None)` — no holding is distinct from a zero holding, and callers must not conflate them | `RepoError::Io` | Read-committed |
| `HoldingsRepository::purchases_for` | — | Empty vec | `RepoError::Io` | Read-only. Must return every contributing purchase — `REQ-404` requires the displayed average cost be reproducible from exactly this list |
| `HoldingsRepository::mark_under_verification` | An unresolved break exists for this holding | `RepoError::NotFound` ⇒ break | `RepoError::Io` | Own transaction. Sets the flag `REQ-403` requires the customer see; cleared only by a recorded resolution |
| `HoldingsRepository::settle` | Settlement date reached; called only by the EOD chain | `RepoError::NotFound` ⇒ break | `RepoError::Io` | Own transaction. **Idempotent on `(account, isin, settlement_date, direction)`** so a chain re-run does not settle twice |
| `EodRepository::record_outcome` | Step completed or failed with a stated reason | — | `RepoError::UniqueViolation` ⇒ **success**, the outcome for this step and date already exists | Own transaction. Exactly one outcome per step per day (`REQ-403`) is enforced by a unique key, not by convention |
| `EodRepository::outcome_for` | — | `Ok(None)` ⇒ **the step has not run**, which is itself a reportable condition, never "clean" | `RepoError::Io` | Read-committed |
| `EodRepository::open_breaks` | — | Empty vec | `RepoError::Io` | Read-only. Breaks are never deleted; resolution is an append |
| `RiskRepository::record_block` | Operator holds `block` capability, verified before the call | — | `RepoError::Io` | Own transaction, **commits before the control message is published** — the durable record must exist before any shard can act on it |
| `RiskRepository::record_action` | — | — | `RepoError::Io` | Own transaction. Append-only; records declined attempts too (`BR-RO-08`) |
| `RiskRepository::active_blocks_for_shard` | Shard holds the ownership epoch | Empty vec | `RepoError::Io` | Read-only. **Must complete before the shard accepts** — part of the warm-up set (`hld.md` §7.2.1) |

## 13d. Orchestration Pseudocode — Phase 2 and Phase 3

Part I gave pseudocode for order placement. These are the equivalent entry points in the later phases: the two that change money, and the one that acts without the customer.

### Trade application — the fill consumer

```
on_fill(trade):
    if trade.exchange_trade_ref already applied for this consumer group:
        return DiscardedDuplicate                      # BR-PS-02, at-least-once delivery
    key   = (account, instrument, product, trade_date)
    pos   = positions.entry(key).or_insert_default()

    applied = pos.apply(trade)                         # §9.2 — the three-case arithmetic
    if applied is Err(OverFill):
        raise break(order, "fill exceeds ordered quantity"); return   # never silently clamp

    persist(pos)                                       # idempotent, one owner per partition
    emit position_delta to stream gateway

    # Independent of the above: holdings consumes the SAME fill separately.
    # Neither calls the other; divergence surfaces at reconciliation.
    if trade is delivery buy:
        holdings.apply_unsettled_increase(...)
    if trade is delivery sell:
        # NOT a commitment: the owning order shard already committed at RELEASE.
        # Holdings records the execution against that existing commitment only.
        holdings.record_execution_against_commitment(...)

    # Vendor cross-check (§9.1): the partner pushes ViewHoldings on every fill.
    if partner_view_available and diverges(pos, partner_view) beyond tolerance:
        raise break(key, ours=pos, theirs=partner_view)   # seconds, not end-of-day
```

### End-of-day chain

```
run_chain(date):
    completed = {}
    for step in steps_in_declared_order:
        if not all(dep in completed for dep in step.depends_on()):
            # HALT, do not skip. Downstream steps record NotRun with a reason —
            # materially different from clean, and never recorded as clean.
            for remaining in steps_after(step):
                eod_repo.record_outcome(remaining, date, NotRun(DependencyFailed))
            return HaltedAt(step)

        existing = eod_repo.outcome_for(step, date)
        if existing is Some and existing.is_success():
            completed.add(step); continue              # resume, do not repeat

        if step is position_close_off:
            wait_for_terminal_orders(bounded = in_flight_timeout)
            if timed_out:
                # §15.1 silent-ack can block this forever. A day that cannot be
                # closed is worse than a day closed with a named exception.
                record carried_exposure(unresolved_orders)

        outcome = step.run(date, ctx)
        eod_repo.record_outcome(step, date, outcome)
        if outcome.failed: return HaltedAt(step)
        completed.add(step)
    return Complete
```

### Forced square-off

```
square_off(run):
    if not operator.has(square_off_capability): record_declined(); return InsufficientAuthority
    if run.manual and not run.confirmed:       return ConfirmationRequired

    # Scope FROZEN at enumeration. A position opened after this line belongs to
    # the next run — otherwise the run can never terminate.
    scope = position_engine.open_intraday_positions_at(now)
    risk_repo.record_action(SquareOffStarted { scope_size: scope.len(), operator, reason })

    outcomes = []
    for position in scope:
        if position.net_qty == 0:
            outcomes.push(AlreadyClosed(position)); continue

        # Ordinary order path: same validation, affordability and audit as a
        # customer's own order. SqrOffEntity was rejected — see §13.2.
        closing = compose_closing_order(position, marked_as = SquareOff)
        result  = order_service.submit(closing)

        match result:
            Accepted     -> outcomes.push(Submitted(position, result.order_id))
            Rejected(r)  -> outcomes.push(NotClosed(position, reason = r))

    await_terminal(outcomes, bounded = session_close)
    for still_open in outcomes.not_filled():
        raise carried_exposure(still_open)          # the firm's risk, not the customer's
        notify_customer(still_open.account, what_was_closed_and_why)

    # BR-RO-06: every position in scope accounted for as closed-by-run,
    # already-closed, or not-closed-with-a-reason. No position unaccounted.
    return RunOutcome { outcomes, complete: outcomes.all_accounted() }
```

## 13e. SOLID — Phase 2 and Phase 3

- **SRP** — `Position` holds arithmetic and no I/O; `PositionEngine` holds consumption and no arithmetic; `Reconciler` compares and never adjusts. Merging `Reconciler` into `HoldingsService` would give the component that *owns* a figure the power to silently correct it, which is exactly what `BR-HD-04` forbids.
- **OCP** — `EodStep` is a trait with declared dependencies, so a seventh end-of-day operation is a new implementation and a new dependency edge, not a modification of the chain runner.
- **LSP** — Every `EodStep` guarantees exactly one recorded outcome per day and is resumable. `Reconciler` and the settlement step are substitutable in the chain because both honour that contract; a step that recorded nothing on failure would violate it and break the chain's halt logic.
- **ISP** — Four repositories, not one. The position engine never touches holdings storage, and the risk service never touches either. A combined `PortfolioRepository` would force the EOD chain to depend on order-writing methods it must never call.
- **DIP** — `EodChain` depends on `EodStep` and `EodRepository`, never on `Reconciler` or Postgres directly, which is what lets §15's chain tests run the halt-and-resume logic against in-memory steps with no database at all.


## 14. Extended Error Taxonomy

```rust
pub enum EodError { DependencyFailed { step: &'static str }, CounterpartyFileMissing { source: String },
                    InFlightTimeout { unresolved: usize }, Io(RepoError) }
pub enum RiskError { InsufficientAuthority { required: Capability }, BlockNotConfirmed,
                     SquareOffIncomplete { not_closed: Vec<PositionKey> } }
pub enum PositionError { RebuildMismatch { key: PositionKey, live: Quantity, rebuilt: Quantity } }
```

`RebuildMismatch` is deliberately its own variant: it means the arithmetic disagrees with itself, which is a code defect rather than a data problem and must not be handled as a routine break.

## 15. Test Strategy — Phase 2 and 3 Additions

| Target | Scenarios |
|---|---|
| `Position::apply` | All three cases; **property test: average price always within [min, max] of prices traded** — the invariant that catches the reversal-blend error; reduce leaves average unchanged; **short closed below entry realises a gain** (the silent sign-discipline bug) |
| Position rebuild | Replaying a day's trades reproduces the live position exactly, for randomly generated trade sequences including reversals |
| Partner cross-check | A divergence between our arithmetic and the partner's pushed view raises a break within seconds |
| Sellable transitions | Commit-on-release; release-once on each terminal state; settlement in and out; the DB check constraint rejects a hand-crafted oversell |
| EOD chain | Step failure halts and records `NotRun` for downstream; a re-run resumes rather than repeating; in-flight timeout proceeds and records carried exposure |
| Linked orders | Cover places one order with `book_loss_price`; bracket with both; exit calls the parent-level API; **no test asserts leg arming, because the platform does not arm legs** |
| Block propagation | Ack within 1 s → `Confirmed`; no ack → `NotConfirmed` and the console does **not** show blocked; a shard assuming ownership loads active blocks before accepting |
| Square-off | Per-position outcome for every position in scope; positions opened mid-run excluded; re-run resumes |
