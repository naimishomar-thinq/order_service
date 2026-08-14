# High-Level Design — Order, Position and Holding Platform

**Stage:** 3 — Unified System HLD
**Source:** `docs/specs/001-order-service/` (PRD v1.0, iteration 4, 48 requirements)
**Scope:** `fullstack`
**Date:** 2026-08-13

This is one design covering client, edge, services, data and infrastructure together. It is deliberately not split into frontend and backend documents: the 3 ms write-path budget, the advisory affordability model and the honest-staleness contract each constrain client and server simultaneously, and deciding them apart would produce two designs that disagree.

---

## 1. Overview

The platform accepts a retail customer's intent to buy or sell listed Indian equities, validates it, hands it to the broker's order routing partner, and reports back what happened — continuously, and honestly about its own freshness. It derives intraday positions and settled holdings from the resulting trades, and gives the firm's risk desk a live view of the whole flow with the ability to intervene.

Three properties drive every decision below:

1. **The platform is not the authority on money.** It holds no funds and takes no reservations. The routing partner's risk system decides affordability at submission. The platform predicts that decision to answer the customer fast, and measures how often its prediction is wrong.
2. **The write path has a 3 ms budget and may make no synchronous external call.** Everything the order path needs is resident in the process that needs it, refreshed out of band.
3. **A screen is either current or says it is not.** There is no third state, and no component is permitted to claim liveness it cannot substantiate.

---

## 2. Goals & Non-Goals

### Goals

- Accept, amend and withdraw regular equity cash orders with exactly-once semantics under client retry.
- Sustain 3,000–5,000 orders/second at the open without degrading the write path.
- Deliver order state changes to 500,000 concurrent subscribers within 1 second, and degrade to a labelled non-live mode rather than lie.
- Derive positions and holdings that reconcile exactly to the trades that produced them.
- Retain an immutable, reconstructable record of every order, state change and operator action.

### Non-Goals

- **Order matching.** The platform routes; it never forms a book.
- **Holding customer funds.** No ledger, no balances, no reservations. Resolved definitively at PRD iteration 3.
- **Market data distribution.** Ticks are consumed for valuation and forwarded to subscribed clients; the platform is not a feed product.
- **Multi-tenant SaaS isolation.** This is one broker with many customer accounts, not many broker tenants. Account isolation is an authorisation and row-scoping concern, not a schema-or-silo concern. A schema-per-tenant or silo model is explicitly rejected: it would impose per-account DDL and connection overhead at 1M accounts to solve a problem the domain does not have.
- **AI or LLM workloads.** None exist anywhere in this system. No vector store, no inference path, no token economics. Noted explicitly so its absence is understood as a decision rather than an omission.

---

## 3. Assumptions

| # | Assumption | If wrong |
|---|---|---|
| A-1 | The routing partner's client library can be driven from a long-lived process with callback registration, per its documented model | The adapter design in §7 changes shape entirely |
| A-2 | The routing partner's limits and margin surfaces can be polled or subscribed frequently enough to keep a per-account limit snapshot within 30 seconds | `REQ-102`'s staleness bound is unachievable and the advisory check's value drops sharply |
| A-3 | Instrument reference data — tick size, lot size, freeze quantity, price bands, session calendar — is obtainable at start of day and on change | The write path cannot validate locally and the 3 ms budget is unachievable |
| A-4 | Customer identity and session authentication are provided externally, as the reference architecture states | The edge layer grows an authentication responsibility it does not currently have |
| A-5 | One routing-partner connection set is sufficient for peak order rate | §14's scaling story needs a second, independently licensed connection set |
| A-6 | Machine-based licensing permits the number of adapter hosts the scaling model requires | Adapter horizontal scaling becomes a commercial negotiation, not an engineering one |

---

## 4. Requirements

### Functional (traced to the PRD)

| Area | Requirements | Design section |
|---|---|---|
| Order placement, amendment, withdrawal, state, books | `REQ-001`–`REQ-007` | §7.2, §7.4, §9, §10 |
| Validation, affordability, limit convergence, depository authorisation, limits, blocks | `REQ-100`–`REQ-107` | §7.3, §11 |
| After-market, cover and bracket orders | `REQ-200`–`REQ-205` | §7.5 |
| Positions and intraday P&L | `REQ-300`–`REQ-306` | §7.6 |
| Holdings, settlement, reconciliation | `REQ-400`–`REQ-406` | §7.7, §18.4 |
| Live delivery, staleness, fallback, resume | `REQ-500`–`REQ-505` | §7.8, §13 |
| Risk operations | `REQ-600`–`REQ-606` | §7.9 |

### Non-Functional

| Property | Target | Source |
|---|---|---|
| Platform services, order write path | 3 ms p99, no synchronous external call | PRD, normative |
| Pre-trade check set | 1 ms p99 | PRD, normative |
| Order status to a live screen | 1 second p99 | PRD |
| Position reflects a trade | 2 seconds p99 | PRD |
| Write path availability | 99.95% of market hours | PRD |
| Read path availability | 99.9% of market hours | PRD |
| Limit staleness bound | 30 seconds | PRD |
| Affordability divergence | < 1% of orders passing the check | PRD, `R-12` |
| Peak order rate | 3,000–5,000/sec | PRD, unconfirmed |
| Concurrent live connections | 500,000 | PRD, unconfirmed |
| Data residency | India only, no cross-border replication | PRD, compliance |

---

## 5. Capacity & Workload Estimates

Derived from 1M accounts, 200k DAU, 250 trading days.

**Write path**

| Quantity | Estimate | Derivation |
|---|---|---|
| Orders/day | 1.0M | 200k DAU × ~5 orders |
| Order operations/day | 1.3M | +30% amendments and withdrawals |
| Sustained write rate | ~35/sec | 1.3M over a 6.25-hour session |
| Peak write rate | 5,000/sec | Concentrated in the first 2–3 minutes after open |
| Peak-to-mean ratio | ~140× | This ratio, not the daily total, sizes the write path |

**Inbound from the routing partner**

| Quantity | Estimate |
|---|---|
| Order update events/day | ~5M (4–5 per order) |
| Trades/day | ~600k (60% fill rate) |
| Peak inbound event rate | ~20,000/sec at the open |

**Storage**

| Store | Per day | Per year | At 7-year retention |
|---|---|---|---|
| Orders + append-only events | ~2 GB | ~500 GB | ~3.5 TB |
| Trades | ~250 MB | ~62 GB | ~440 GB |
| Positions (rebuilt daily, retained EOD) | ~50 MB | ~12 GB | ~90 GB |
| Holdings snapshots + reconciliation | ~100 MB | ~25 GB | ~175 GB |
| **Total** | **~2.4 GB** | **~600 GB** | **~4.2 TB** |

Storage is not a constraint at this scale. Retention length is gated on `EB-02`; the figures scale linearly if it lands longer.

**Fanout**

| Quantity | Estimate |
|---|---|
| Concurrent connections at peak | 500,000 |
| Order-update messages/sec at peak | ~20,000 to targeted accounts (1:~1.5 device fanout) |
| Tick messages/sec at peak | ~150,000 post-filter, per-subscriber relevant instruments only |
| Egress at peak | ~1.6–2.5 Gbps |

**The two binding constraints are the 140× open-bell write burst and the fanout egress.** Neither is a data-volume problem, and both are addressed in §14.

---

## 6. High-Level Architecture

### 6.0 Unified view — context and containers in one

The two diagrams that follow separate external context from internal containers, which is the conventional split. This one deliberately collapses them, because the questions people actually ask of this system — *where does a fill physically go?*, *what breaks if Redpanda stops?* — cross that boundary and cannot be answered from either diagram alone.

Every edge is labelled with its path and step, so a single flow can be followed end to end without tracing arrows by eye.

```mermaid
graph LR
  subgraph EXT1["External — not our scope"]
    AUTH["User auth service<br/>identity · session"]
    DEPO["Depository<br/>DDPI · eDIS"]
    SCRIP["Scrip master<br/>and market data"]
  end

  subgraph CLIENT["Client and edge"]
    CUST["Retail trader<br/>responsive web"]
    OPSU["Risk operator<br/>ops console"]
    BFF["BFF · API gateway<br/>auth resolve · validate · route"]
  end

  subgraph CORE["Core services — Rust — our scope"]
    ORD["Order service<br/>shard-affine by account<br/>dedup · checks · sellable balance"]
    ADV["Advanced order coordinator<br/>AMO queue · linked legs"]
    RSK["Risk ops service<br/>blocks · square-off · audit"]
    PRJ["Order read projection"]
    POS["Position engine"]
    HLDS["Holdings service"]
    WS["Stream gateway<br/>WebSocket fanout"]
  end

  subgraph ADAPT["Vendor adapters — Rust plus C++ shim"]
    AF["Fast lane<br/>place · modify · cancel · margin"]
    AS["Stream lane<br/>acks · fills · updates"]
    AV["Service lane<br/>limits · reference data"]
    ING["INGEST RING BUFFER<br/>durable · 2 GB · approx 3 min of peak<br/>order events ring · broadcast ring"]
  end

  subgraph VEND["Vendor and market — not our scope"]
    OMS["OMS<br/>routing · RMS · margin authority"]
    EXCH["NSE · BSE"]
    BO["Back office · DP<br/>EOD files"]
  end

  subgraph DATA["Data"]
    KA[["KAFKA<br/>order events · fills · broadcast<br/>control topic · dead letter"]]
    PG[("PostgreSQL<br/>orders · events · trades<br/>holdings · audit")]
    RD[("Redis<br/>limits · reference · subscriptions")]
  end

  CUST -->|"W1 place order"| BFF
  OPSU -->|"C1 block · square-off"| BFF
  BFF -->|"W2 routed to owning shard"| ORD
  BFF -.->|"auth"| AUTH
  ORD -->|"W3a intent log<br/>local SSD append"| ILOG["Intent log<br/>local · append-only<br/>dedup durability"]
  ORD -.->|"W3 reads cached limits<br/>fail-open only"| RD
  AV -.->|"mandate refresh<br/>out of band, cached"| DEPO
  CUST -.->|"per-transaction authorisation<br/>customer journey, not a call"| DEPO
  ORD -->|"W4 submit"| AF
  AF -->|"W5"| OMS
  OMS -->|"W6"| EXCH

  EXCH -->|"S1 fill · ack · reject"| OMS
  OMS -->|"S2 callback · must never block"| AS
  AS -->|"S3 append and return"| ING
  ING -->|"S4 publisher task<br/>advances offset after Redpanda ack"| KA
  KA -->|"S5"| PRJ
  KA -->|"S5"| POS
  KA -->|"S5"| HLDS
  KA -->|"S5"| ADV
  KA -->|"S5"| WS
  WS -->|"S6 live push"| CUST
  ADV -->|"arm · amend · cancel legs"| ORD

  ORD -->|"order event"| KA
  ORD --> PG
  PRJ --> PG
  HLDS --> PG
  POS --> RD
  WS --> RD
  RSK -->|"C2 control topic"| KA
  KA -->|"C3 apply block<br/>shard acknowledges"| ORD
  RSK --> PG

  AV -->|"limits refresh"| RD
  OMS --> AV
  SCRIP --> AV
  BO -->|"EOD reconcile"| HLDS

  CUST -.->|"R1 read fallback<br/>when stream or queue fails"| BFF
  BFF -.->|"R2"| PRJ
```

**Reading the labels**

| Path | Steps | What it is |
|---|---|---|
| **W — write** | W1 → W6 | Customer intent becomes an order at the exchange. Instrument reference and session data are **in-process** (§11) and therefore appear on no edge at all — that absence is deliberate, and is what stops Redis being a single point of failure for order placement. **The only solid edges leaving `ORD` are the local intent-log append (`W3a`) and the submit (`W4`)** — everything else is dotted: cached limits from Redis, and the durable PostgreSQL record written asynchronously *after* the customer is answered. **The depository appears on no edge from `ORD` at all** — the standing mandate is cached out of band via the service lane, and per-transaction authorisation is a customer journey rather than a call (§7.2.2). That shape is the 3 ms no-synchronous-external-call rule made visible: nothing on the path waits on a remote system except the routing partner itself |
| **S — stream** | S1 → S6 | The path you asked to see traced. Exchange fills reach the OMS, the OMS pushes into a callback that **must never block**, the stream-lane adapter appends to the durable ingest ring and returns immediately, and a separate publisher task drains the ring into Redpanda. Five consumers read independently; the gateway pushes to the customer |
| **C — control** | C1 → C3 | An operator block. Travels on a **separate control topic** so it cannot queue behind a market-open backlog, and the owning shard acknowledges before the console shows the account blocked |
| **R — read fallback** | R1 → R2 | What the customer falls back to when live delivery fails. Present in the reference architecture as *"order read API — fallback poll when stream or queue fails"*, and the reason `REQ-502` exists |

**What the shape shows that prose does not**

- **`ING` is the only buffer between the vendor and everything downstream.** If it were in memory, a crash would lose every fill it held. It is durable for precisely that reason (§7.4a).
- **Redpanda has five independent consumers.** One lagging cannot stall another, which is what lets the position engine fall behind without delaying a customer's order confirmation.
- **The write path and the stream path touch only at `ORD` and `KA`.** They fail independently — the reason orders keep flowing when the update stream goes silent (§15.1).
- **`OMS` appears on both paths** — outbound as the margin and routing authority, inbound as the source of every state change. It is the single most consequential external dependency in the system, and the diagram makes that obvious in a way two separate diagrams do not.

### 6.1 System Context

```mermaid
graph LR
  C["Retail customer<br/>responsive web app"] --> E["Edge / BFF"]
  O["Risk operator<br/>ops console"] --> E
  E --> P["Order platform<br/>our scope"]
  P -->|"orders, margin,<br/>limits, updates"| K["Order routing partner<br/>vendor OMS"]
  K --> X["NSE / BSE"]
  P -->|"identity, session"| A["Auth service<br/>external"]
  P -->|"sell authorisation"| D["Depository<br/>DDPI / eDIS"]
  P -->|"instrument reference,<br/>prices"| M["Scrip master<br/>and market data"]
  P -->|"EOD files"| B["Back office / DP"]
```

### 6.2 Container View

```mermaid
graph TB
  subgraph Edge
    BFF["BFF / API gateway<br/>Rust, axum"]
    WS["Stream gateway<br/>Rust, WebSocket"]
  end
  subgraph Core["Core services — Rust"]
    ORD["Order service<br/>write path, shard-affine"]
    POS["Position engine"]
    HLD["Holdings service"]
    RSK["Risk ops service"]
    PRJ["Order read projection"]
    ADV["Advanced order coordinator<br/>AMO queue · linked legs"]
  end
  subgraph Adapters["Vendor adapters — Rust + C++ shim"]
    AF["Fast-lane adapter<br/>place / modify / cancel / margin"]
    AS["Stream-lane adapter<br/>acks, fills, updates"]
    AV["Service-lane adapter<br/>limits, reference data"]
    ING["Ingest ring buffer<br/>durable, 2 GB<br/>order events · broadcast"]
  end
  subgraph Data
    PG[("PostgreSQL primary<br/>orders, events, trades")]
    PGR[("PostgreSQL read replica")]
    RD[("Redis<br/>limits, reference, sessions")]
    KA[["Redpanda<br/>order events, fills, broadcast<br/>+ dead-letter topics"]]
  end
  OPS["Ops console<br/>corporate network only"] --> BFF
  BFF --> ORD
  ORD --> AF
  AS -->|"never blocks"| ING
  ING -->|"publisher task"| KA
  AV --> RD
  ORD -.->|"async durable record"| PG
  ORD --> KA
  PG -.->|"replication"| PGR
  KA --> PRJ
  KA --> POS
  KA --> HLD
  KA --> WS
  KA --> ADV
  ADV --> ORD
  RSK -->|"control topic"| KA
  PRJ --> PG
  PRJ -.->|"serves reads"| PGR
  POS --> RD
  HLD --> PG
  RSK --> PGR
  KA -.->|"dead letter"| RSK
  WS --> RD
  ORD -.->|"reads, never calls"| RD
  ORD -.->|"warm-up load only"| HLD
```

Four edges are dotted because they are deliberately **not** synchronous request paths: the order service reads cached state rather than calling out, it touches holdings only during warm-up (§7.2.1) and never on the order path, the projection serves reads from the replica, and dead-lettered messages flow into the risk-operations break queue rather than being retried indefinitely.

The dotted edge is load-bearing: the order service **reads** cached limits and reference data from Redis and never makes a call that can block on an external system. That is what makes the 3 ms budget achievable.

### 6.3 Place-Order Sequence

```mermaid
sequenceDiagram
  participant C as Client
  participant B as BFF
  participant O as Order service
  participant R as Redis cache
  participant A as Fast-lane adapter
  participant K as Routing partner
  participant S as Stream-lane adapter
  participant Q as Redpanda
  C->>B: place order + client reference
  B->>O: validated request, account context
  O->>O: dedup on client reference
  O->>R: read limits, tick/lot/band, session
  O->>O: eligibility + affordability check
  O->>O: persist order intent (append-only)
  O->>A: submit
  A->>K: place order
  K-->>A: request received
  O-->>C: accepted, order reference
  K-->>S: OrderUpdate — ack, or reject with source<br/>ORA / SAF / RED RMS / PRE-RED RMS / EXCH
  S->>Q: order event via ingest ring
  Q->>C: pushed via stream gateway
  Note over O,K: The fast lane confirms only that the request<br/>was received. The outcome — including an RMS<br/>margin rejection — arrives on the stream lane.
  Note over O,C: Customer is answered before the outcome is known.<br/>The partner's verdict arrives as a state change.
```

---

### 6.4 Deployment Topology

```mermaid
graph TB
  subgraph Region["Region — India only, no cross-border replication"]
    CDN["CDN<br/>static shell"]
    LB["Load balancer<br/>TLS 1.3 · WAF · DDoS"]
    subgraph K8s["Kubernetes cluster"]
      NPG["node pool: general<br/>BFF · risk ops<br/>autoscaled on CPU"]
      NPO["node pool: order<br/>order shards · advanced order coordinator<br/>pre-scaled, warm-up gated"]
      NPC["node pool: consumer<br/>projection · position · holdings<br/>scales on Redpanda lag"]
      NPS["node pool: stream<br/>stream gateway<br/>scales on connections"]
      NPB["node pool: broker<br/>Redpanda, self-hosted<br/>stateful · local NVMe · 3 nodes"]
      NPA["node pool: adapter<br/>RHEL 9.3 · vendor library<br/>ingest ring on local SSD<br/>StatefulSet · unique Client_Name per instance"]
    end
    DB[("PostgreSQL<br/>primary + sync replica + read replica<br/>automated failover, 90s RTO")]
    RDS[("Redis")]
    KFK[["Redpanda"]]
    OBJ[("Object storage<br/>write-once audit archive")]
  end
  VEN["Vendor OMS<br/>licensed endpoints"]
  CDN --> LB
  LB --> NPG
  LB --> NPS
  NPG --> NPO
  NPO --> NPA
  NPA --> VEN
  NPO --> DB
  NPG --> DB
  NPC --> DB
  NPO --> RDS
  NPC --> RDS
  NPS --> RDS
  NPO --> KFK
  NPA --> KFK
  KFK --> NPC
  KFK --> NPS
  DB --> OBJ
```

The `adapter` pool is still drawn differently, but for a narrower reason than before. Following the `AR-1` reassessment its size is **no longer a commercial input** — under the CAPI Key model the licence is file-based and the pool scales like any other. What remains distinct is the runtime: it is the only pool pinned to a specific OS image, and the only one that cannot be grown to meet load without a licence.

## 7. Component Breakdown

All core services are written in **Rust**, per the stated engineering mandate. The rationale and the one place it is qualified are in §20.

### 7.0 Phase-to-component matrix

The PRD defines three delivery phases. This design covers all three; the table states what each phase actually deploys, so Stage 7 can sequence and Phase 1 is not built to Phase 3's shape.

| Component | Phase 1 | Phase 2 | Phase 3 | Note |
|---|---|---|---|---|
| Edge / BFF | ✅ | | | Rate limiting (`REQ-104`) arrives with Phase 3 |
| Order service (write path, shard-affine) | ✅ | | | Sellable-balance state (§7.7) activates in Phase 2 |
| Pre-trade checks (in-process) | ✅ | | | Block check (`REQ-105`) arrives with Phase 3 |
| Fast-lane and stream-lane adapters | ✅ | | | |
| Service-lane adapter | ✅ | | | Required from Phase 1 for limits and reference data |
| Stream gateway | ✅ | | | |
| Order read projection | ✅ | | | |
| PostgreSQL, Redis | ✅ | | | Position and holdings tables land in Phase 2 |
| Redpanda | ✅ | | | Phase 1 needs it for the projection and gateway alone; partition count is set at 64 from the start to avoid a resize once positions and holdings consume it |
| Position engine | | ✅ | | |
| Holdings service | | ✅ | | |
| End-of-day operations and reconciliation | | ✅ | | |
| Advanced order coordinator | | | ✅ | Account-sharded on the same key as the order service and deployed in the `order` node pool, so a linked order and its constituent orders always share an owner |
| Risk operations service and console | | | ✅ | Carries `R-04`: Phases 1 and 2 run with no product-level operator stop |

**Phase 1 is a deployable subset, not a stub.** It comprises the edge, the order service with in-process checks, three adapters, the projection, the stream gateway, PostgreSQL, Redis and Redpanda — every element of the write path and the honest-delivery contract, with no derived views. Positions, holdings, advanced orders and the operator console are absent, and nothing in Phase 1 depends on them.

### 7.1 Edge / BFF
Terminates client sessions, resolves identity against the external auth service, enforces request validation, and routes to the shard owning the account. Stateless and horizontally scalable.

**Rate limiting is not enforced here.** Per-account order rate and value limits (`REQ-104`) are enforced in the account-owning order shard, not at the edge. A per-account counter on a stateless tier of N replicas permits N× the intended rate, and because replica count peaks during the open burst, the limit would be loosest exactly when it is most needed. The shard already serialises everything for an account, so the counter is local and exact there. The edge enforces only limits that are genuinely per-connection or per-IP — request size, connection rate, and WAF-level protections — which do not require cross-replica agreement.

### 7.2 Order service — the write path
Owns `REQ-001`–`REQ-005`, `REQ-100`–`REQ-105`. **Shard-affine by account:** one node owns an account's in-flight order state at a time. This is what makes exactly-once placement (`BR-OL-01`) achievable without a distributed lock on the hot path — the dedup map for an account is local memory, not a network round trip.

**Dedup durability — the intent log.** The client reference is written to an append-only intent log before submission and held in a local map. On restart a node rebuilds its map from the log for the accounts it owns. A retry arriving during rebuild is held, not answered, until the rebuild for that account completes — refusing to answer is correct where answering wrongly would double-place.

**The intent log is local, not PostgreSQL**, and this is load-bearing rather than incidental. It sits on the write path before submission, and the write path may make no synchronous external call — a database round trip here would consume most of the 3 ms budget and would widen the write path's failure domain to include the database, meaning an unreachable database would stop order placement rather than merely stop recording it.

It is therefore the same mechanism as the ingest ring (§7.4a), for the same reason and with the same properties:

| Concern | Design |
|---|---|
| Storage | Append-only file on **local SSD** on the `order` node pool |
| Write cost | Microsecond append; batched `fsync` rather than per-record |
| Content | Client reference, account, order identifier, ownership epoch, submission outcome |
| Rebuild | Replayed on restart or ownership change to reconstruct the dedup map (§7.2.1) |
| Retention | Same trading day only — a client reference is unique within an account for the day, so the log is truncated at session close after the durable order record is confirmed in PostgreSQL |
| Relationship to PostgreSQL | The intent log is a **write-path artefact**, not the system of record. The order and its full history are written to PostgreSQL asynchronously and remain the durable, queryable, auditable record |

**The `fsync` gap is bounded by the same reasoning as `AR-9`.** A crash between the last `fsync` and the submission can lose a dedup entry, which would admit a duplicate on retry. That window is why the log's `fsync` interval — like the ingest ring's — is a correctness parameter with a stated maximum rather than a throughput knob.

The symmetry with §7.4a is deliberate: both are local durable appends that decouple a latency-critical path from a remote system, and implementing them as one reusable mechanism is preferable to two similar ones that drift.

**Ownership fencing.** Restart is not the only way ownership moves; planned rebalancing (§14) moves it too, and a handoff where both nodes briefly believe they own an account would admit exactly the double placement the dedup map prevents. Ownership is therefore leased with a monotonically increasing **epoch**:

1. The incoming owner cannot accept for an account until it holds the current epoch.
2. The outgoing owner stops accepting on epoch advance, drains in-flight submissions, and thereafter **rejects** requests for that account rather than forwarding them.
3. Every write to the intent log and every vendor submission carries its epoch; a write bearing a stale epoch is refused at the log.
4. The incoming owner completes the full per-account warm-up set (§7.2.1) before accepting.

The window between epochs is a brief refusal, not a brief duplication. That is the correct trade: a customer retrying a rejected request loses a second; a customer whose order is placed twice loses money.

#### 7.2.1 Warm-up budget

Successive design decisions have each moved state into the order shard — the dedup map, the sellable balance, active blocks, depository mandates and instrument reference data. Each was correct individually, and together they mean **warm-up is now the gate on a shard accepting traffic**, so the full set is enumerated here rather than accumulating unstated.

**Two kinds of shard-local state, populated differently:**

| State | Scope | Source | Populated |
|---|---|---|---|
| Dedup map | Per account | Intent log, local disk | On ownership change |
| Sellable balance | Per account | Holdings service | On ownership change |
| Active blocks | Per account | Control topic + PostgreSQL | On ownership change, then live via control topic (§7.9.1) |
| Depository mandates | Per account | Service lane, out of band | On ownership change, then refreshed |
| **Instrument reference and session calendar** | **Shard-wide, not per account** | Service-lane adapter → published on a **reference topic** → every shard consumes | **At start of day, before the session opens**, then updated on change events |

**Reference data is distributed, not fetched.** The service-lane adapter retrieves the instrument master once and publishes it to a compacted reference topic; every shard consumes it independently. Sixteen shards do not make sixteen vendor calls, and a shard joining mid-session replays the topic rather than querying the vendor. This is the load path §11's in-process placement requires and is stated here because moving that data in-process removed its previous distribution mechanism.

**Warm-up cost separates cleanly along that split.** Shard-wide data is loaded once at start of day and is not on the ownership-change path at all. Only the four per-account loads gate an ownership change, and **they run concurrently**, so the cost is the slowest plus contention rather than the sum:

| Load | Bound | Basis |
|---|---|---|
| Dedup map | Same-day intent-log entries for the shard's accounts — at 1.3M daily operations across 16 shards, ~80k entries at end of session | Bulk sequential local read; target under 10 s |
| Sellable balance | One row per held instrument for the shard's accounts | Indexed bulk read; target under 10 s |
| Active blocks | Small — blocked accounts are a tiny fraction of the book | Indexed read; target under 1 s |
| Depository mandates | One row per account | Indexed bulk read; target under 10 s |
| **Combined per-account warm-up** | **Target under 15 s per shard**, `[PROPOSED: pending eng confirmation]` | Concurrent; bounded by the slowest plus contention, not by their sum |

**The bound holds only because the largest dataset was kept off this path.** Instrument reference is the biggest thing a shard holds and would dominate warm-up if loaded per ownership change — keeping it shard-wide and start-of-day is what preserves a 15-second bound as state continues to accumulate. Any future addition of *per-account* state must be added to this table and re-tested against the bound, because it is now the constraint that governs how quickly the platform can rebalance.

**This bound has an operational consequence that §14 must honour.** Pre-scaling immediately before market open would place warm-up in the worst possible window — a shard still warming at 09:15 refuses orders at exactly the moment volume arrives. Pre-scaling therefore completes **at least 15 minutes before the session opens**, and readiness is gated on warm-up completion rather than on process start. A shard that has not finished warming does not receive traffic.

### 7.2.2 Depository authorisation is not a call on the write path

`REQ-103` requires a valid depository authorisation before a delivery sell is released. An earlier draft drew this as an edge from the order service to the depository — which would have been a synchronous call to a remote system on a 3 ms path, contradicting the rule the rest of this section is built around. `HQ-4` asks whether that surface is even synchronous, so the design was placing an unmeasured external dependency on its tightest budget.

**The two authorisation models are different in kind, and only one is a lookup:**

| Model | Nature | Where it sits |
|---|---|---|
| **Standing mandate (DDPI)** | A slow-changing per-account fact: this account has authorised delivery of its holdings | **Cached like limits** — refreshed out of band by the service-lane path, checked in-process. Never fetched on the order path |
| **Per-transaction authorisation (eDIS)** | A **customer journey**, not a lookup — the customer is redirected to the depository and completes an authorisation | **Not on the write path at all.** The order is held unreleased in an explicit *awaiting authorisation* state while the customer completes or abandons it |

Neither model puts a blocking call in the order path. The first is a cached fact; the second is a state the order sits in while a human acts, which is measured in tens of seconds and has no relationship to a 3 ms budget.

**Staleness is handled the opposite way to limits, and deliberately.** A stale limit fails *open* (`BR-PT-04`) because the routing partner re-checks affordability at submission. **A stale or unknown mandate fails closed** — nothing downstream re-checks depository authorisation on our behalf, and releasing an unauthorised delivery sell would move a customer's shares without their consent. This is the clearest illustration of `BR-PT-04`'s principle: fail open where something else will catch it, fail closed where nothing will.

### 7.3 Pre-trade checks — in-process, not a service
Eligibility, parameter validation and affordability run **inside** the order service against Redis-resident reference and limit data. They are deliberately not a separate service: a network hop would consume most of the 1 ms budget to solve a modularity problem that Rust module boundaries already solve.

### 7.4 Vendor adapters — one per lane
Three separate deployments matching the partner's own segmentation, so a heavy reference-data pull cannot contend with order submission:

| Adapter | Lane | Carries |
|---|---|---|
| Fast-lane | Transactional | Place, modify, cancel, realtime margin. **Its response confirms only that the request was received** — the vendor's `PutOrderResponse` — never the order's outcome |
| Stream-lane | Streaming | Acks, fills, order/trade/position updates — **and every rejection, including an RMS margin rejection, carrying the vendor's rejecting-party code** (`ORA` order validator, `SAF` OMS, `YEL` exchange adapter, `RED`/`PRE-RED` RMS, `EXCH` exchange). This lane is therefore the sole source of order outcome, which is why `REQ-102` presents a margin rejection as a pushed state change rather than a response to the customer's request |
| Service-lane | Informational | RMS limits, scrip master, alerts |

Each is a Rust binary linking a thin `extern "C"` shim over the partner's C++ client library. See §20 for why the shim exists.

### 7.4a Inbound ingest path — the order stream service layer

The reference architecture draws a buffer inside the order stream service layer and a queue with backpressure handling between it and Redpanda. Both are load-bearing and are specified here rather than treated as an implementation detail, because the platform's strongest guarantee — that a fill is never dropped — lives or dies on this path.

**The constraint that shapes everything.** The vendor pushes updates into a callback. A callback that blocks stalls the vendor's own delivery thread, so the ingest path can never apply backpressure upstream — there is nobody to push back against. The only available responses are buffer or shed, which is exactly why this component exists.

```
vendor callback ──► marshal to owned type ──► append to durable ring ──► return
                                                      │
                                          publisher task ──► Redpanda ──► advance committed offset
```

**Three stages, deliberately separated:**

1. **Marshal.** The callback converts vendor-owned memory into an owned Rust value and returns immediately. No I/O, no allocation beyond the value itself, no Redpanda client in the callback path. Vendor-owned pointers never outlive the callback.
2. **Memory ring.** The callback appends to a **pre-allocated in-memory ring** and returns. This is the only structure the callback touches, and the distinction is load-bearing: *"the callback never blocks"* cannot be guaranteed by a disk write. Even with `fsync` batched, a write to page cache can stall on writeback throttling, dirty-page limits or a slow device — at 20,000 events/sec that is not theoretical. Pre-allocated so the append never allocates and never grows a file on the callback's thread.
3. **Writer.** A separate thread drains the memory ring to the durable on-disk log and `fsync`s in batches. This is where durability is established and where blocking is permitted, because nothing upstream waits on it. If the writer falls behind, the memory ring fills and the shedding policy below applies — the callback still returns.
4. **Publisher.** A further task reads the durable log, publishes to Redpanda, and only then advances the committed offset. Redpanda being slow or unavailable stalls the publisher, not the writer and not the callback.

**Three stages rather than two, and the reason is the guarantee itself.** Making the buffer durable corrected one defect — §12 claims a fill is never dropped, and an in-memory-only queue drops everything it holds when the process dies. But durability alone would have introduced a second: putting the disk write on the callback's thread would trade a data-loss risk for a stall risk on the vendor's own delivery thread. Memory-then-writer keeps both properties: the callback touches memory only, and the data reaches disk.

**What the memory ring costs on a crash.** Events in memory but not yet written are lost, and that window is smaller than — and nested inside — the `fsync` window `AR-9` already governs. Both are recovered by the same order-book re-sync (§15.1), so the mechanism is unchanged; there is simply one more short stage in the same recovery story.

**Sizing, derived from §5.** Peak inbound is ~20,000 events/sec.

| Buffered window at peak | Events | Approximate size |
|---|---|---|
| 5 s | 100,000 | ~0.05 GB |
| 30 s | 600,000 | ~0.31 GB |
| **60 s** | **1,200,000** | **~0.61 GB** |

A **2 GB ring** therefore absorbs roughly **three minutes of peak inbound with Redpanda entirely unavailable**, at trivial cost. Durability here is cheap; the earlier in-memory framing traded a real correctness guarantee for a saving that does not exist.

**Two classes, two rings.** Order events (acks, fills, rejections, order updates) and broadcast traffic (price ticks) are buffered separately.

**Four structures, and it matters which one is under pressure.** Splitting the callback from the writer created a memory stage and a disk stage, each carrying both classes. Their sizes and their failure behaviours are different:

| Stage | Class | Size | On exhaustion |
|---|---|---|---|
| **Memory ring** | Order events | ~10 MB — **1 second of peak inbound** | **Never shed.** The writer is signalled as urgent and, if it cannot drain, events are written synchronously on the callback thread as a last resort — accepting a stall rather than losing a fill. This is the only circumstance in which the callback may block, and it is a stated, alarmed emergency rather than normal operation |
| **Memory ring** | Broadcast | ~10 MB | **Shed oldest-first.** A stale tick has no value once a newer one exists |
| **Disk ring** | Order events | 2 GB — ~3 minutes of peak | Overflow to slower storage; critical incident. Never shed |
| **Disk ring** | Broadcast | 2 GB | Shed oldest-first |

**The memory ring is the one that fills first**, by three orders of magnitude — 1 second of headroom against the disk ring's 3 minutes — so in practice it is where every shedding decision is actually made. The disk ring's capacity protects against the broker being unavailable; the memory ring's protects against the writer thread stalling. They are different failures and the design carries both deliberately.

**The order-event emergency path is a genuine trade and is stated as one.** The callback must never block, and a fill must never be lost. When the writer cannot keep up those two rules conflict, and the design chooses to break the first rather than the second — because a stalled vendor thread is a recoverable degradation, while a lost fill is an unrecoverable money error. Reaching that path at all is an incident.

Separate rings per class are what make selective shedding implementable — a single queue cannot shed by class without inspecting and reordering, which is work the ingest path has no budget for.

**Crash recovery.** On restart the publisher replays the ring from the last committed offset, so anything durably written is republished. Events lost between the last `fsync` and the crash are recovered by the order-book re-sync in §15.1 — the vendor remains the system of record, and the ring's job is to bound how much must be re-synced rather than to be the record itself. This is why the `fsync` interval is a **recovery-window** decision rather than a durability-absolutism one.

**Why not publish to the event log directly from the callback.** It was considered and rejected. Any Redpanda-protocol producer, Redpanda included, buffers internally and its send is asynchronous, so a direct call appears to work — until a broker becomes unavailable and the producer's internal queue fills, at which point the send blocks the vendor callback and stalls the vendor's delivery thread for every account on that connection. The failure is invisible in testing and catastrophic under exactly the conditions that cause it. The durable ring exists to make the callback's latency independent of the broker's health — which is a property of the callback contract, not of which broker is chosen.

### 7.5 Advanced order coordinator

Owns `REQ-200`–`REQ-205`. This is the most stateful component in the platform: it holds orders that must survive hours of downtime, and it owns multi-leg state machines whose failure leaves a customer with unprotected exposure. Its state is durable and **account-sharded on the same key as the order service** — a separate service and a separate process, but partitioned identically, so an account's linked-order state and its order state are never split across differently-drawn boundaries.

**What the shared key does and does not give.** It does *not* co-locate the two services in one process, and this design does not assume it does — `ADV` and `ORD` are separate deployments and the calls between them cross a process boundary. What it gives is that **`ADV` alone owns a given account's linked-order state**, which is the property §7.5.2's lock-free race resolution actually depends on. The serialisation comes from single ownership of that state within `ADV`, not from co-residency with the order service.

#### 7.5.1 After-market order queue

Queued orders survive process restarts, node loss and a full overnight window — the gap between accepting an order and releasing it is measured in hours, during which routine maintenance is expected.

| Concern | Design |
|---|---|
| Storage | PostgreSQL, not memory or the ingest ring. An order queued at 19:00 must be released at 09:15 regardless of what happened in between |
| Release trigger | Session-open event from the market calendar, not a wall-clock timer — an early close or an unscheduled holiday must not release orders into a market that is not open |
| Release checks | Full re-run of the live-data-dependent checks (`§7.3`): price band, instrument tradeability, session state, **and affordability**, which was deliberately not assessed at queue time because the account's limit at the next open is unknowable while the market is closed |
| Release ordering | Queued orders for a session are released in the order they were accepted. This is a fairness property, not a technical one, and it is stated so it is not lost to a parallelising optimisation |
| Failure to release | Bounded retry inside the opening window, then rejection with a stated reason. **No order remains queued into a live session** — a queued order that outlives its release window is a customer holding an intention the platform has silently abandoned |
| Duplicate release | The release path writes through the same order service and the same client-reference dedup as any other order, so a retried release cannot double-place |

#### 7.5.2 Cover and bracket orders are vendor-managed

**Corrected at Stage 5a against the vendor specification.** An earlier version of this section described the coordinator arming a protective leg after the entry fills, amending it as fills accumulate, and cancelling the sibling when one executes — with a lock-free race resolution for the one-cancels-the-other case. **That design was wrong, and it solved a problem this platform does not have.**

The routing partner takes the protective prices **on the entry order itself**:

| Product | Vendor requirement | Consequence |
|---|---|---|
| `H` — cover order | `iBookLossPrice` **mandatory** on `tsOrderParams` | The OMS creates and manages the stop leg |
| `B` — bracket order | `iBookLossPrice` **and** `iBookProfitPrice` **mandatory** | The OMS creates and manages both legs, and performs the one-cancels-the-other itself |

The vendor's own lifecycle calls confirm the ownership: `ExitCoverOrder(acNorenOrdNum, pInvUser)` and `ExitBracketOrder(...)` take **only the parent order number** — there is no leg identifier to pass, because the legs are not ours to address. `RegenerateCoverOrder` and `RegenerateBracketOrder` likewise operate on the parent.

**What the coordinator actually does:**

| Responsibility | Design |
|---|---|
| Placement | Validate the protective prices against their permitted ranges and the entry side, then place **one** order carrying product `H`/`B` and the price fields. One order, not three |
| Tracking | Maintain the linked order as a single customer-facing entity whose per-leg status is **derived from the updates the OMS sends**, never inferred from our own actions |
| Exit | `ExitCoverOrder` / `ExitBracketOrder` on the parent. The platform does not withdraw legs individually |
| Unprotected recovery | Where the OMS reports a protective leg is no longer working, offer `RegenerateCoverOrder` / `RegenerateBracketOrder` — which is precisely what those calls exist for (`REQ-205`) |
| Session close | Square off per §18.4; cover and bracket orders never survive the day |

**Three consequences of the correction, and they all reduce risk.** The arm-on-fill window disappears entirely — there is no interval during which a filled entry has no protective leg, because the OMS created it at placement. The one-cancels-the-other race disappears with it, since the OMS performs that cancellation internally and never exposes two legs we could race. And `REQ-201`'s *"protective leg armed within 2 seconds of entry fill"* is no longer a target this platform can miss, because it is not this platform's action.

**What remains ours is honesty about the OMS's reports.** `REQ-203`'s unprotected state is now *"the routing partner reports this leg is not working"* rather than *"we failed to arm it"* — a different fact with the same customer consequence, and the reason `REQ-205`'s re-arm maps cleanly onto the vendor's regenerate calls rather than needing a mechanism of our own.

The coordinator still shards by account and still uses the epoch fencing of §7.2, because it owns durable after-market queue state (§7.5.1). It no longer needs single-owner serialisation for a leg race that does not exist.

**Unprotected is a state, not an absence.** The coordinator emits an explicit `unprotected` event with the reason; risk operations consumes it into the break queue (`REQ-605`). Nothing in the platform infers protection status by observing that a leg is missing, because an inference cannot distinguish "not yet armed" from "failed to arm".

### 7.6 Position engine
Consumes fills from Redpanda, maintains net quantity, average entry price and realised P&L per account/instrument/product (`REQ-300`–`REQ-305`). Idempotent on exchange trade reference. Unrealised P&L is computed at read time against the last tick, and withheld when that tick is older than the price staleness limit.

Positions are rebuilt daily from the trade table at start of day, which must complete before market open; the rebuild is an explicit step in §18.4 rather than an assumed background task.

#### 7.6.1 Trade application arithmetic

`BR-PS-04` and `BR-PS-05` define how a trade changes a position, and the reversal case is the one most often implemented wrongly. It is specified here rather than left to the LLD, because getting it wrong produces a wrong average price that is invisible until a customer reconciles their own P&L and finds it does not add up.

Let the position hold net quantity `q` (signed: positive long, negative short) at average entry price `p`. A trade arrives with signed quantity `t` and price `x`.

| Case | Condition | Net quantity | Average price | Realised P&L delta |
|---|---|---|---|---|
| **Open or increase** | `q = 0`, or `sign(t) = sign(q)` | `q + t` | `(q·p + t·x) / (q + t)` — quantity-weighted | none |
| **Reduce** | `sign(t) ≠ sign(q)` and `abs(t) ≤ abs(q)` | `q + t` | **`p`, unchanged** | `abs(t) · (x − p) · sign(q)` |
| **Reverse** | `sign(t) ≠ sign(q)` and `abs(t) > abs(q)` | `q + t` | **`x`** — the reversing trade's price | `abs(q) · (x − p) · sign(q)` |

**The reversal is two operations, not one.** A trade that takes a position through zero closes the whole existing quantity at the existing average price, realising against it, and then opens a fresh position in the opposite direction at the trade price with no memory of the prior average. Treating it as a single weighted average is the common error and produces an average price that belongs to neither leg.

Worked example — long 100 @ ₹500, sell 150 @ ₹520:

- Close 100 at ₹500 → realised `100 × (520 − 500) × (+1)` = **+₹2,000**
- Open short 50 at ₹520 → net **−50**, average **₹520**

Not: net −50 at a blended average of **₹560**, which is what the naive weighted average `(100×500 + (−150)×520) / (100 − 150)` actually yields. Note that ₹560 is *outside the range of any price traded* — the position never saw ₹560 — which is the tell that the formula has been misapplied. Every subsequent unrealised and realised figure for that position would be wrong, and wrong in a direction that flatters or penalises the customer arbitrarily.

**Sign discipline.** `sign(q)` in the realised-P&L column is what makes shorts work: closing a short at a *lower* price realises a gain. Encoding realised P&L without that factor is the second common error, and it is silent — it only shows as a sign flip on short positions, which a delivery-only Phase 2 would not surface.

**Reduce leaves the average price untouched** (`BR-PS-04`). A closing trade never changes what the remaining quantity cost; it moves value into realised P&L instead.

#### 7.6.2 Fill to position to holdings

```mermaid
sequenceDiagram
  participant K as Routing partner
  participant A as Stream-lane adapter
  participant Q as Redpanda (fills)
  participant P as Position engine
  participant H as Holdings service
  participant S as Order shard
  participant W as Stream gateway
  K-->>A: fill report
  A->>Q: fill event (exchange trade ref)
  Q->>P: consume
  P->>P: dedup on trade ref
  P->>P: apply §7.6.1 arithmetic
  P->>W: position delta
  Q->>H: consume same fill
  H->>H: dedup on trade ref
  H->>H: delivery buy → unsettled +qty<br/>delivery sell → settlement obligation
  H->>W: holdings delta
  Note over S,H: Shard's sellable balance was already<br/>decremented at order release (§7.7).<br/>The fill does not decrement it again.
  Note over P,H: Both consume the same fill independently.<br/>Neither calls the other. Divergence surfaces<br/>at end-of-day reconciliation, never silently.
```

The two notes carry the design's two easiest mistakes: double-decrementing sellable quantity by treating the fill as the commitment point, and coupling the position engine to holdings so that one lagging stalls the other.

**`REQ-306` — position-level charges estimate — is not designed here, and is explicitly out of this design's scope** rather than deferred to Open Questions. It is a Could-Have with no committed phase, and it depends on a brokerage and levy computation that `EB-06` places outside this platform (see [Out of Scope](../../docs/specs/001-order-service/product-requirements.md#out-of-scope)). If that data becomes available, the estimate is a read-time decoration of an existing position response and requires no architectural change — which is the reason it can be excluded now without risk.

### 7.7 Holdings service and the sellable-quantity invariant
Maintains settled and unsettled quantity and the derived sellable quantity (`REQ-400`–`REQ-403`). Holdings is the **durable system of record** for these figures.

Sellable quantity is decremented at **order release**, not at fill — that is what prevents two concurrent delivery sells consuming the same shares. Because that decrement sits on the order write path, and the write path may make no synchronous external call (§7.2), the mechanism is stated here explicitly rather than left to the LLD:

**The account-owning order shard holds the account's sellable-quantity balance in the same single-owner local state that holds its dedup map.** Sellable quantity is a per-account, per-instrument figure and the shard model already guarantees exactly one owner per account, so the decrement is a local memory operation — no network call, no contribution to the 3 ms budget, and serialised by construction rather than by a lock.

| Concern | Mechanism |
|---|---|
| Source of truth | Holdings service in PostgreSQL. The shard's copy is a working balance, never the record |
| Shard warm-up | On assuming ownership of an account, the shard loads settled, unsettled and committed quantity from holdings before accepting any order for that account. This runs **concurrently with the dedup-map rebuild** (§7.2); both must complete before acceptance. See §7.2.1 for the combined bound |
| Sell arriving during warm-up | **Held, not answered**, until warm-up for that account completes — the same rule as a retry arriving during dedup rebuild, and for the same reason: answering wrongly is worse than answering late |
| Commit on release | Local decrement, then an asynchronous durable commitment record to holdings. The local balance is authoritative for admission control; holdings is authoritative for what is owed |
| Restore on reject/cancel/expiry | Local increment on the terminal event, reconciled against holdings at end of day |
| Divergence | Any disagreement between shard balance and holdings at end of day is a reconciliation break (`REQ-403`), never a silent correction |

**Why not the alternative.** Decrementing directly in the holdings service would either be a synchronous cross-service call — breaking the write-path budget and widening its failure domain — or asynchronous, which admits the oversell this invariant exists to prevent: two concurrent sells of the full holding both reading a pre-decrement projection, both passing, both routing, and the firm buying in to settle. The shard-local balance is the only formulation that preserves both the budget and the invariant.

### 7.8 Stream gateway

Terminates client WebSocket connections and enforces the liveness contract (`REQ-500`–`REQ-503`) — the platform's central trust claim, and the reason this component carries more obligation than its requirement count suggests.

| Concern | Design |
|---|---|
| Connection state | Stateless per connection; subscription state in Redis. A node loss costs a reconnect and a full state re-delivery, never a silent gap |
| Connect sequence | **Full current state first, then deltas** (`REQ-500`). A client is never fed deltas against a baseline it does not have — the ordering is a contract, not an optimisation |
| Resume | Every reconnection re-delivers full state, regardless of gap length (`REQ-503`). The gateway does **not** attempt to replay only what it believes was missed, because it cannot know what the client actually received |
| Account scoping | One connection carries exactly one authenticated account. Fanout is keyed by account, so a delivery bug cannot cross accounts by omission — there is no code path that broadcasts to more than one |
| Heartbeat | 2 s, below the 5 s delivery silence limit, carrying server time (§13). This is what lets a client distinguish a quiet market from a dead connection |
| Connection limit | Per-account cap on concurrent connections; beyond it the **oldest is closed with an explicit reason**, never silently dropped |
| Backpressure to a slow client | A client that cannot keep up has its **broadcast** traffic shed first and its order events preserved — the same class asymmetry as the ingest ring (§7.4a), for the same reason. A client that cannot keep up even with order events alone is disconnected and told why, because a silently lagging screen is precisely what the liveness contract exists to prevent |
| Scaling | On concurrent connections and egress, in its own `stream` node pool — a fanout tier's load has no relationship to request rate |

**Why fanout is not in the projection.** The read projection and the gateway both serve order state, and merging them would remove a hop. They are separate because their failure modes must be independent: `REQ-502` requires that when live delivery fails, the read API still works. A shared component cannot satisfy a requirement that one of the two keeps working when the other does not.

### 7.9 Risk operations service

Owns `REQ-600`–`REQ-605` — six requirements, more than any other component, and the only ones that take control away from a customer. Square-off submits through the ordinary order path; there is no privileged route that bypasses checks.

#### 7.9.1 Block propagation

`REQ-601` requires a block to take effect within **1 second**, and `BR-RO-01` requires it to be all-or-nothing: an operator must never be left unsure whether trading is actually stopped. The block is enforced in the account-owning shard (§7.1), and there are 16 shards — so "write it to the database" is not a mechanism, it is a hope.

| Step | Design |
|---|---|
| 1. Record | The block is written to PostgreSQL first, with operator, reason and effective time. This is the durable record and the audit source |
| 2. Propagate | Published to a **dedicated control topic**, separate from order events. Control messages must not queue behind a market-open backlog — this is the one case where a control-plane message is more urgent than a data-plane one |
| 3. Apply | The owning shard applies the block to local state on receipt. Only one shard owns the account, so only one apply matters |
| 4. Confirm | The shard acknowledges the applied block. **The console shows the account blocked only after that acknowledgement**, never on the write in step 1 |
| 5. Timeout | No acknowledgement within 1 second → the console shows the block as **not confirmed**, with the reason, and the operator is told plainly that trading may still be possible |

Step 5 is the one that implements `BR-RO-01` honestly. Showing "blocked" on the strength of a database write would be showing an operator a state the platform has not achieved — and a risk desk acting on a block it believes is in force, when it is not, is worse than one that knows the block failed.

**Shard warm-up interaction.** A shard assuming ownership loads active blocks alongside the dedup map and sellable balance (§7.2.1), so an account blocked while its shard was elsewhere is still blocked when the new owner accepts.

#### 7.9.2 Forced square-off orchestration

| Concern | Design |
|---|---|
| Trigger | Scheduled from the market calendar, or operator-initiated with explicit confirmation |
| Scope | Enumerated from the position engine at the moment the run starts, and **frozen** — a position opened after enumeration belongs to the next run, not this one, so a run can actually complete |
| Submission | Through the ordinary order path, marked as square-off, subject to every check including affordability |
| Per-position outcome | Each position recorded as **closed by this run**, **already closed**, or **not closed with a reason**. A run never reports success while any position is unaccounted for (`BR-RO-06`) |
| Partial fills | The unfilled remainder stays listed as not squared off and is retried within the session |
| Session close reached | Remaining open positions raised as **exposure carried past the session** — a distinct alert from a failed order, because the consequence is the firm's, not the customer's |
| Idempotency | A re-run for the same trading day resumes rather than re-submitting; positions already closed by the run are skipped, not closed twice |

#### 7.9.3 Operator audit

Append-only, in the same schema-enforced manner as `order_event`. Records successful **and declined** actions — an attempt refused for insufficient authority is itself information, and `BR-RO-08` requires it. Searchable by operator, account and time range, retained for the statutory period, archived to write-once storage.

### 7.9a Module ownership and organisational scaling

The Cargo workspace with a shared `domain` crate (see `tech-stack.md`) is the right structure for one team and becomes a coordination point for three, because `domain` holds the order state machine and money types — the hottest and most consequential code in the system. Left unaddressed, every team's change queues behind the same file, and the temptation is to fork the types, which is exactly how two services come to disagree about what a filled order means.

| Boundary | Owner | Rule |
|---|---|---|
| `domain`, `events` | **Single owning team** — the order-path team | Changes reviewed by that team. Additive by default; a breaking change to an event schema requires the expand-contract discipline of §18.5, since consumers deploy independently |
| Order service, pre-trade, adapters | Order-path team | Owns the 3 ms budget and every invariant that depends on shard affinity |
| Position, holdings, end-of-day | Portfolio team | Consumes events; never writes order state |
| Risk ops, console | Risk team | Reads across accounts; writes only blocks, limits and square-off intents through the ordinary order path |
| Stream gateway, client applications | Client team | Owns the liveness contract end to end, which is why it spans server and browser rather than splitting at the network |

The seam that matters is `events`: it is the only crate three teams both depend on and change. It is versioned and expand-contract from the first release rather than when the second team arrives, because retrofitting that discipline onto a live event stream is far more expensive than starting with it.

### 7.10 Order read projection
Consumes order events, maintains the query-optimised order and trade book (`REQ-005`, `REQ-006`), and serves the read API used both normally and as the documented fallback when streaming fails (`REQ-502`).

---

## 8. API Design & Network Perimeter

**Client-facing: REST over HTTP/2 for commands and queries, WebSocket for delivery.** REST is chosen over gRPC-web for the command surface because the client is a browser, the surface is small, and OpenAPI generation is a Stage 8 gate requirement. GraphQL is rejected: a trading client's read patterns are few and fixed, and GraphQL's flexibility would buy nothing while making per-field authorisation and query-cost control harder on an account-scoped dataset.

**Service-to-service: gRPC over mTLS.** Chosen over REST internally for schema enforcement and lower serialisation cost on the hot path.

**Command surface** (account-scoped, second factor required for the trading session):

| Method | Path | Requirement |
|---|---|---|
| POST | `/orders` — carries mandatory client reference | `REQ-001` |
| PATCH | `/orders/{id}` | `REQ-002` |
| DELETE | `/orders/{id}` | `REQ-003` |
| GET | `/orders`, `/orders/{id}`, `/orders/{id}/history` | `REQ-004`, `REQ-005` |
| GET | `/trades` | `REQ-005` |
| GET | `/positions`, POST `/positions/{id}/exit`, POST `/positions/{id}/convert` | `REQ-300`–`REQ-304` |
| GET | `/holdings` | `REQ-400`–`REQ-401` |
| GET | `/limits` — returns value **and the time it was obtained** | `REQ-102` |
| GET | `/instruments` — tick, lot, freeze, band, session, **and a dataset version** the client echoes back on commit | `REQ-100`, §13 |
| WS | `/stream` — full state on connect, then deltas | `REQ-500`, `REQ-503` |

Every response carrying a derived or cached figure includes the timestamp it is current as of. This is a contract-level obligation, not a presentation choice, because §13's honest-staleness requirement cannot be met by a client that is not told.

**Versioning.** The OpenAPI spec is generated from handler types and a breaking change fails CI — but that catches a break, it does not ship one. When a breaking change is genuinely needed:

- **Additive changes** (new optional field, new endpoint) ship unversioned. Clients ignore unknown fields; this is the overwhelmingly common case.
- **Breaking changes** ship under a path version (`/v2/orders`) with both versions served concurrently for a stated overlap window. The old version is removed only once its traffic is zero, measured rather than assumed.
- **The overlap window is currently short** because the only client is a browser application the platform controls and can refresh. If a native mobile client is ever added — Future Scope in the PRD — the window must lengthen to the app's slowest realistic update tail, because an uninstalled update becomes a client the platform cannot fix. That dependency is recorded here so the decision is not rediscovered later.

**Perimeter:** WAF and DDoS protection at the edge; TLS 1.3 terminating at the edge; mTLS with SPIFFE-style workload identity between services; the vendor adapters reachable only from the order service and the projections, never from the edge.

---

## 9. Data Model, Privacy, Account Isolation & Lifecycle

### Core entities

| Entity | Key | Notes |
|---|---|---|
| `order` | `(account_id, order_id)` | Current state; one row per order |
| `order_event` | `(order_id, sequence)` | **Append-only.** Every state change. Never updated or deleted. See §9.1 for what `sequence` is — the choice is not obvious and the obvious choices are wrong |
| `trade` | `exchange_trade_ref` | Natural idempotency key |
| `linked_order` | `(parent_order_id, leg)` | Cover and bracket legs |
| `position` | `(account_id, instrument, product, trade_date)` | Derived; rebuildable from trades |
| `holding` | `(account_id, isin)` | Settled, unsettled, committed, sellable |
| `limit_snapshot` | `account_id` | Value plus `obtained_at`; Redis-primary |
| `operator_action` | `action_id` | Append-only audit |
| `reconciliation_run` / `break` | `(trade_date, ...)` | Exactly one outcome per day |

`order` is a materialised current state; `order_event` is the source of truth. Any disagreement is resolved in favour of the event log, and the current state is rebuildable from it.

### 9.1 The order-event sequence — and two traps

`BR-OL-03` requires that an update whose sequence is not greater than the order's current recorded sequence is discarded without effect. That rule is only as good as the sequence it compares, and the routing partner offers three candidate fields of which **two would silently lose fills**.

| Candidate | Vendor's own description | Verdict |
|---|---|---|
| `Kid ID` | *"increments by 1 for each **modify and cancel** order"* | **Trap.** Does not increment on a fill. It is a revision counter for amendments, not an update sequence |
| `lNorenTimeSecEpoch` / `NanoSec` | *"updates whenever the order is **modified or cancelled**"* | **Trap.** Same defect — it records when the OMS received the order, not when it last changed |
| **`lNorenUpdateTimeEpoch` / `lNorenUpdateTimeNanoSec`** | *"This field updates on **every order update**"* | **Correct.** The only field the vendor documents as advancing on every update |

**`sequence` is therefore `(lNorenUpdateTimeEpoch, lNorenUpdateTimeNanoSec)`**, compared as a pair, nanosecond-resolution.

**Why the traps matter, concretely.** An order filling in three parts emits three updates. Under `Kid ID` all three carry the same value, so `BR-OL-03` discards the second and third as not-newer. The filled quantity is understated, the position derived from it is wrong, and the customer's money is wrong — **with no error raised anywhere**, because discarding a stale update is normal, expected behaviour. This is the most dangerous class of defect in the platform: a correctness rule working exactly as designed on the wrong input.

`Kid ID` is the field a developer would reach for first — it is named like a sequence, it starts at 1, and it increments. It is recorded here as a rejected alternative precisely so that Stage 5a does not rediscover it as an attractive one.

**Fills are ordered but not deduplicated by sequence.** Two fills for the same order can share a timestamp at nanosecond resolution. Fill identity is therefore the **exchange trade reference** (`Fill ID`), consistent with `BR-PS-02` in the position engine — the sequence orders updates, the trade reference makes each fill idempotent, and neither substitutes for the other.

**Where the clock comes from matters too.** `lNorenUpdateTime*` is the routing partner's clock, not ours and not the exchange's. It is used for ordering only, never for anything the customer sees as a time — customer-facing timestamps come from `lExchTimeEpoch` where the exchange supplied one, and platform times otherwise. Ordering by one clock while displaying another is deliberate: ordering needs monotonicity from a single source, display needs meaning.

### Account isolation
Every query is scoped by `account_id` derived from the authenticated session at the edge and propagated as a signed context — never taken from a request parameter. Operator access is separately authorised and every access recorded (`REQ-600`).

### Privacy and deletion
Personal data lives in the external identity system; this platform stores account identifiers and trading records. Under DPDP erasure obligations, trading records are **retained** under the statutory record-keeping exemption while identity linkage is severed at the identity system. This platform therefore performs no cascading hard delete of order history, and that is a deliberate compliance position rather than an unimplemented feature. Deletion of a personal-data field, where one exists, cascades to the read projection and search indices within one business day; the immutable event log is redacted in place by tokenisation rather than row deletion, preserving the audit chain.

---

## 10. Data Storage & Partitioning

**PostgreSQL** for orders, events, trades, holdings and audit. Chosen over a document store because the domain is relational and the correctness properties are transactional; chosen over a wide-column store because query patterns are account-scoped and bounded, not analytical at scale.

| Table | Partitioning | Rationale |
|---|---|---|
| `order`, `order_event` | Hash on `account_id` (16 shards) then range on `trade_date` | Account-affinity matches the write path's shard model; date range makes retention a partition drop |
| `trade` | Same | Same |
| `position` | Hash on `account_id` | Rebuilt daily |
| `holding` | Hash on `account_id` | Long-lived |
| `operator_action` | Range on date | Append-only, rarely read |

Retention is executed by dropping date partitions once past the statutory window, then archiving to object storage in the same region. Cold archive remains in India per residency.

**Redis** for limit snapshots, stream subscription state and last-traded prices. Everything in Redis is derived, reconstructable, and — critically — **fails open**: see §11 for why the two caches that fail closed are held in-process instead. Redis loss degrades the platform without stopping order placement, which is what keeps it off the write path's critical dependency list.

**Redpanda** for order events, fills and broadcast, partitioned by `account_id` so per-account ordering is preserved without global ordering cost.

---

## 11. Caching Strategy

| Location | Cache | Contents | Refresh | On staleness or loss |
|---|---|---|---|---|
| **In-process**, per order shard | Instrument reference | Tick, lot, freeze, band | Loaded at start of day, updated on change events | Fail **closed** — no order released on unknown parameters |
| **In-process**, per order shard | Session calendar | Market hours, holidays, early closes | Loaded at start of day | Fail closed |
| **In-process**, per order shard | Depository mandate | Standing DDPI authorisation per account | Refreshed out of band via the service lane | Fail **closed** — nothing downstream re-checks it (§7.2.2) |
| Redis | Limits | Per-account available limit + `obtained_at` | Service-lane adapter subscription, plus poll | Beyond 30 s: mark stale, **keep trading** (`BR-PT-04` fail-open) |
| Redis | Stream subscriptions | Per-connection subscription state | On connect | Rebuilt when clients reconnect |
| Redis | Price | Last traded price per instrument | Continuous | Beyond price staleness limit: withhold derived figures |

**The two fail-closed caches are in-process, and that placement is deliberate.** Everything that fails closed is, by definition, something whose absence stops order placement. Holding those in Redis would make Redis a single point of failure for the entire write path: an unreachable Redis would mean no order could be released at all, which is a total trading outage measured against a 3.9-minute monthly budget.

Instrument reference data and the session calendar are the ideal candidates for in-process residency — a few thousand instruments with a handful of numeric fields each, changing rarely and read on every order. They are loaded into each shard at start of day, refreshed on change events, and never fetched on the order path. **This is the same reasoning as §7.3's in-process checks, applied to the data those checks read.**

What remains in Redis is what can tolerate its loss: limits fail open by `BR-PT-04`, subscriptions are rebuilt when clients reconnect, and prices only gate the display of derived figures. **Redis loss therefore degrades the platform; it does not stop it.** That is what makes the "never a correctness failure" claim honest rather than merely technically true.

The asymmetry between the first row and the rest is the direct implementation of `BR-PT-04`, and it is the most consequential caching decision in this design: affordability fails open because the routing partner re-checks it anyway, while eligibility fails closed because nothing downstream would catch it.

No semantic or prompt caching exists, as no AI workload exists.

---

## 12. Async, Messaging & Event Pipelines

Redpanda carries three logical streams: order events, fills, and client broadcast. Consumers — read projection, position engine, holdings updater, stream gateway — are independent consumer groups, so a slow projection cannot stall delivery to customers.

**Every consumer is idempotent.** Order events key on `(order_id, sequence)` and apply strictly-increasing sequences only (`BR-OL-03`) — where `sequence` is the vendor update-timestamp pair defined in **§9.1**, not the revision counter it is easily mistaken for; fills key on exchange trade reference (`BR-PS-02`). This is what allows at-least-once delivery throughout, which is the only delivery guarantee worth engineering for here.

**Backpressure** is owned by the ingest path (§7.4a), not by Redpanda. Because the vendor pushes into a callback that must never block, there is no upstream to push back against: the choice is buffer or shed. The durable ring buffers up to ~3 minutes of peak inbound, and shedding is class-based — broadcast is shed oldest-first, order events are never shed. A customer seeing a delayed tick is an inconvenience; a dropped fill is a settlement failure.

**Dead-lettering.** Idempotency handles duplicate delivery; it does not handle a message that can never be processed — a fill referencing an order the platform has no record of, a payload malformed by a vendor-side change, or a schema mismatch after a partial deploy. Because partitions are keyed by account, an unhandled poison message blocks its partition and silently freezes order updates for roughly 1/64th of the customer base while the rest of the platform reports healthy.

Each consumer group therefore has a dead-letter topic. A message is retried with backoff a bounded number of times, then dead-lettered with its full context and the failure reason, and the partition advances. **Dead-lettered items are routed into the risk-operations break queue (`REQ-605`)**, which already exists as the destination for exactly this class of exception — including the PRD's own requirement that a status update for an unknown order be retained and surfaced as a break rather than discarded. Dead-letter depth is alerted on; a non-zero depth is an incident, not a statistic.

**Partition and shard counts are related, not independent.** Redpanda partitions (64) must remain an integer multiple of order-service shards (16) so that an account's partition and its owning shard stay consistently co-located. Resizing either without preserving that multiple breaks per-account ordering across the boundary, and both counts must be changed together.

---

## 13. Client, Rendering, Offline Synchronisation, Accessibility & i18n

**Responsive web application, client-rendered, served as a static shell from a CDN.** Server-side rendering is rejected: every meaningful view is authenticated and per-account, so SSR would add a server round trip and a rendering tier while caching nothing. The shell is cacheable; the data never is.

**State model.** A normalised client store keyed the same way as the server's entities, updated by WebSocket deltas after a full state snapshot on connect. **Optimistic UI is prohibited for order state** — an order is displayed only in a state the server has confirmed. This is a direct consequence of the PRD's exactly-once and honest-status obligations: an optimistically-rendered order is indistinguishable to the customer from an accepted one.

**Offline.** No offline order entry. A queued order the customer believes was placed, held on a device the platform cannot see, is precisely the failure the exactly-once model exists to prevent. Offline is limited to read-only display of last-known state, prominently labelled with its age.

**Liveness rendering.** The live / not-live state is conveyed by text and iconography, never colour alone. The client marks itself not live after the delivery silence limit elapses without a message, independently of any server signal, because a client that waits to be told it is stale cannot detect the case where the server has stopped talking.

**Heartbeat.** Client-side silence detection alone would mislabel a legitimately quiet market as a dead connection — the PRD requires distinguishing "no changes to send" from "not connected", and a client cannot make that distinction from silence. The stream gateway therefore emits a heartbeat at an interval **comfortably below the delivery silence limit** (5 s bound → 2 s heartbeat, giving two missed beats before the limit elapses). The heartbeat carries the server's current time, so the client can also detect its own clock skew rather than trusting a local clock for staleness arithmetic. Silence means disconnected; a heartbeat with no data means connected and quiet. Those are different states and the customer sees them differently.

**Accessibility:** WCAG 2.2 AA, keyboard-operable order entry, screen-reader announcements for order state transitions. **i18n:** English at launch, with all currency, date and number formatting locale-aware and Indian digit grouping (lakh/crore) supported from day one, since it is the customer's native reading of monetary values.

**Ops console** is a separate application sharing the design system and the stream client, deployed separately.

**Network position is not an authentication factor.** An earlier draft protected the console by restricting it to the corporate network, which contradicts the zero-trust posture §16 asserts everywhere else — and the console is the *most* privileged surface in the platform, not the least. Corporate-network restriction is retained as **defence in depth**, never as the control: every request carries an authenticated operator identity with a second factor and an explicit capability check, exactly as it would if the console were on the public internet. The design must remain correct if the network boundary is breached or bypassed, because a control that fails open on a VPN misconfiguration is not a control.

**Instrument reference data on the client.** The order form must validate tick size, lot size, freeze quantity and price band *as the customer types*, and §11 places that data in-process in the order shard — so the client needs its own copy, and a divergence between the two produces the worst validation experience available: a field accepted while typing and rejected at commit.

| Concern | Design |
|---|---|
| Delivery | Fetched from the read API on session start and cached in the client, with an explicit dataset version |
| Change during a session | Pushed on the existing stream connection, since the client already has a delivery channel and a change is rare |
| Divergence | Every order commit carries the dataset version the client validated against. **The shard rejects a commit validated against a stale version** and tells the client to refresh, rather than silently applying different rules from the ones the customer saw |
| Authority | The shard's in-process copy is authoritative. The client's copy exists to give fast feedback, never to decide |

This is deliberately the same shape as the affordability check: the client predicts, the server decides, and disagreement is surfaced rather than hidden. It is stated here because the §11 change that moved reference data in-process created this seam — the client and the shard now hold two copies of the same data, and nothing else in the design was making them agree.

---

## 14. Scaling Strategy

| Dimension | Approach |
|---|---|
| Edge / BFF | Stateless, horizontal, CPU-triggered autoscale |
| Order service | Shard-affine by account, 16 shards; scale by adding shard replicas and rebalancing ownership under epoch-fenced leases. **Pre-scaled to completion at least 15 minutes before the open**, with readiness gated on warm-up (§7.2.1) rather than process start — never reactively |
| Open-bell burst | The 140× peak is **provisioned for, not autoscaled into** — autoscaling cannot react within a 2-minute burst. Capacity is raised ahead of the open on a schedule and lowered after |
| Vendor adapters | **Deployed as a StatefulSet, not a Deployment.** The vendor's configuration requires a *"Unique `Client_Name` … for every instance"*, so adapter replicas are **not interchangeable** — each carries its own identity and each identity is a distinct vendor session. A Deployment's identical pods would collide on `Client_Name`. Scaling is therefore adding a named ordinal with its own config, not raising a replica count. Sizing above the 2-per-lane availability floor is bounded by sessions per instance, which is `HQ-8` |
| Stream gateway | Stateless per connection, subscription state externalised; scale on connection count and egress |
| Event backbone | Self-hosted Redpanda on its own **stateful `broker` pool** with local NVMe — 3 nodes for quorum, sized by partition count and retention rather than by request rate. Not autoscaled: a broker cluster is grown deliberately, with partition rebalancing, never reactively |
| Position/holdings/projection consumers | Their own `consumer` node pool, scaled on **Redpanda consumer lag** rather than CPU. Separated from the `general` pool deliberately: a request-serving tier scales on latency and a consuming tier scales on backlog, and mixing them means the signal that matters is averaged away. Consumer parallelism is bounded by partition count, set at 64 to allow headroom without a later rebalance. **All three consumers are Phase 2 except the projection**, so the pool exists from Phase 1 with a single tenant and grows into its name |
| PostgreSQL | Vertical first, then read replicas for the projection. Sharding is already latent in the partition key if write volume demands it |

---

## 15. Reliability & Failure Handling

| Failure | Behaviour |
|---|---|
| Routing partner unreachable | Orders held in `submitted`, retried for a bounded window, then rejected with a stated reason. Never silently dropped |
| Fast-lane adapter loss | Order service fails the submit and rejects; the customer is told the order did not reach the market |
| Stream-lane adapter loss | Order state stops advancing. **Detected by the vendor's own keep-alive**, which the configuration governs: idle probe after 5 s, 2 probes at 5 s intervals, disconnect callback after a 14,990 ms user timeout — so a dead connection surfaces in roughly 15 seconds. Clients mark not live within the delivery silence limit; recovery re-syncs via `GetAllOrders` from the last durably-committed sequence |
| **Partner accepts orders but its update stream goes silent** | See §15.1 — the most dangerous failure in this system, because nothing appears broken |
| Redpanda unavailable | Write path continues — orders are persisted and submitted. **The ingest ring absorbs ~3 minutes of peak inbound** (§7.4a) so no vendor event is lost in a short outage; beyond that, order events overflow to slower storage and raise a critical incident rather than being dropped. Projections lag. Clients fall back to the read API (`REQ-502`), which is why that fallback is a requirement and not a nicety |
| Ingest ring exhausted (order events) | Critical incident. Events overflow to slower storage rather than being shed; the platform never drops an order event to relieve pressure |
| Ingest ring exhausted (broadcast) | Oldest ticks shed silently by design. Clients see reduced tick frequency, not incorrect data |
| Adapter host loss with events in the ring | Events durably written are republished on restart from the committed offset. Events between the last `fsync` and the crash are recovered by order-book re-sync (§15.1). The `fsync` interval therefore sets the re-sync window, not the loss window |
| Redis loss | **Order placement continues.** Instrument reference and session data are in-process (§11), so the fail-closed checks are unaffected. Limits fail open per `BR-PT-04` — trading proceeds with limits marked stale and the condition raised. Stream subscriptions rebuild as clients reconnect; derived price figures are withheld. Degradation, not outage — this is the direct result of splitting the caches by failure semantics |
| PostgreSQL primary loss | Write path halts. This is the one unavoidable hard stop, and it sizes the 99.95% target |
| Stream gateway node loss | Clients reconnect, receive full state, and are told the period they were not live |
| Position engine lag | Positions marked as current-as-of; never presented as live when behind |

**Circuit breakers** on every adapter, with the vendor's own guidance followed: service-lane degradation must never impede order placement.

### 15.1 Silent acknowledgement stream

Adapter *loss* is easy: the connection drops and every layer notices. The dangerous case is the routing partner continuing to accept submissions while its update stream returns nothing. Submission succeeds, the customer is answered, and no ack, fill, rejection or position update ever arrives. Every component reports healthy. Orders accumulate in `pending acknowledgement` and the customer cannot tell whether they are working in the market or not — which is the precise state the platform's honesty contract exists to make impossible.

**Detection.** A continuously-evaluated divergence signal: the count and maximum age of orders submitted but unacknowledged. Under normal operation this is near zero and seconds old. The alarm condition is age, not count — a single order unacknowledged for 30 seconds is as diagnostic as a hundred.

**Why this exists alongside the vendor's keep-alive.** The partner's configuration already detects a *dead* connection in about 15 seconds. It cannot detect a *live* connection that has stopped delivering, because the socket stays healthy and the probes keep succeeding. That is precisely the failure this section addresses, and it is why our first threshold is 10 seconds — tighter than the vendor's own detection, deliberately, because the case it catches is the one nothing else will.

**Posture, stated as a decision rather than left to the moment:**

| Threshold | Behaviour |
|---|---|
| Oldest unacknowledged > 10 s | Raise to risk operations. Mark affected clients not live. Keep accepting orders |
| Oldest unacknowledged > 30 s | Alert as a platform incident. Show every affected customer that order confirmation is delayed and that their orders may or may not be working. Keep accepting orders |
| Oldest unacknowledged > 120 s | **Continue accepting orders.** Present each new order with an explicit warning that confirmation is currently unavailable |

**Why keep accepting.** The instinct is to stop, and it is wrong here. A customer holding an open position whose exit we refuse is strictly worse off than one whose exit we route without being able to confirm it — the first is trapped, the second is merely uncertain. Refusing to accept converts a confirmation outage into an inability to exit during exactly the market conditions likely to have caused it. The obligation is therefore to keep the path open and be unambiguous about the uncertainty, never to protect the platform's reporting accuracy at the cost of the customer's ability to trade.

**Recovery.** On stream restoration, re-sync from the partner's order book for every account with unacknowledged orders rather than waiting for deltas, and reconcile each against local state before clearing the degraded posture.

**Disaster recovery.** RPO 0 for committed orders via synchronous replication within the region.

**RTO is derived from the availability target, not chosen independently.** Market hours are 6.25 h × ~21 trading days = **131.25 hours per month**. The targets therefore permit:

| Path | Target | Permitted downtime per month | Implied RTO |
|---|---|---|---|
| Order write path | 99.95% | **3.9 minutes** | **90 seconds**, allowing two failovers per month within budget |
| Read path | 99.9% | **7.9 minutes** | **3 minutes** |

A 90-second RTO requires **automated** failover to the synchronous replica — leader election and promotion without human involvement — with connection-pool failover on the application side. Manual failover cannot meet it, and a manual RTO of 15 minutes would consume nearly four monthly budgets in a single event. This is the correction of an earlier inconsistency in this document, where a 15-minute RTO was stated alongside a 99.95% target that it breaches by roughly 4×.

PostgreSQL primary loss is consequently **not** an unavoidable hard stop: it is a 90-second automated failover, and the availability target depends on it being automated. If automated failover proves unachievable, the availability target must be lowered and the business acceptance recorded — the two figures move together and neither may be set alone.

Cross-region is constrained by data residency to within India. Multi-region active-active is rejected: exchange connectivity is regionally anchored, so a second active region could not place orders independently and would add split-brain risk for no availability gain.

---

## 16. Security & Compliance

- **Authentication** delegated to the external identity service; second factor mandatory for the trading session. Session context is signed and propagated; no service derives an account from a request parameter.
- **Authorisation** is per-account for customers and per-capability for operators — view, block, square-off and limit-change are separately granted (`BR-RO-04`), so viewing never confers acting.
- **Authority administration is itself a privileged capability, and is not held by operators.** Granting a capability is the most powerful action in the system: an operator able to grant themselves square-off authority effectively holds every authority, and separating the four capabilities would be theatre. Therefore:
  - Capability grants are administered **outside the risk-operations console**, in the firm's identity system, by a role no operator holds.
  - **Two-person rule** on granting or revoking `block`, `square-off` or `limit-change` — a single administrator cannot escalate anyone, including themselves.
  - Every grant, revocation and attempted change is recorded in the operator audit (§7.9.3) with the same immutability as an operator action, because the authority behind an action is as auditable as the action itself.
  - Capability changes take effect on the operator's next authenticated session, never mid-session, so an action cannot be authorised by a permission granted after it began.
- **Transport:** TLS 1.3 externally, mTLS internally. **At rest:** encrypted volumes and encrypted backups.
- **Secrets and licences:** the vendor licence key and connection credentials are mounted from a secrets manager, never baked into images. The **CAPI Key** file is mounted at the path `COZY_LICENSE_FILE_PATH` names, and is **not** host-bound — the machine-based alternative would be invalidated by any hostname, IP or MAC change, which every pod reschedule performs (`AR-1`). Licence material is treated as a deployment secret.
- **Audit immutability:** `order_event` and `operator_action` are append-only at the schema level, with archival to write-once object storage.
- **PII discipline:** no personal data in logs. Account identifiers are pseudonymous within this platform.
- **Vendor-supplied text is untrusted input, and it reaches the customer's browser.** `BR-OL-08` requires a rejection reason to be stored *exactly as received* from the routing partner, and that text is then displayed in the order book. It is free-form third-party data on a path to a web page, so it is treated as untrusted throughout: **contextually escaped at render** with no raw-HTML injection path, length-bounded and control-character-stripped on ingest, and **never interpolated into a log line as a format string**. The stored form remains byte-exact for audit; only the rendered and logged forms are sanitised, which is what keeps `BR-OL-08` and this rule compatible rather than in conflict.
- **Content Security Policy** on both customer and operator applications: no inline script, no `eval`, explicit allow-lists for script, style, image and connect sources, and `frame-ancestors 'none'` so neither application can be framed. For an application whose whole purpose is authorising financial transactions, clickjacking and script injection are the two failure modes with direct monetary consequence.
- **Residency:** all storage, processing, backup and archive within India.
- **Regulatory:** SEBI record-keeping, unique client code on every order, depository authorisation before delivery sell, order-to-trade ratio recorded per account.

---

## 17. Observability

**Metrics** — write-path latency histogram per stage (the 3 ms budget is meaningless unless attributable), submit success rate, rejection rate by source with the routing partner's risk system distinguished from platform checks, Redpanda consumer lag per group, connection count and egress, and the reconciliation outcome per day.

**Two metrics exist because the PRD's requirements depend on them, and the design must make them obtainable:**
- **Affordability divergence** (`R-12`): every case where the platform's check passed and the partner then rejected for margin. This requires correlating a rejection reason back to the check's recorded outcome, so the check's verdict and the limit age it used are persisted with the order — a design obligation, not an afterthought.
- **False liveness** (`REQ-501`): client-reported liveness reconciled against server-side delivery records, which requires both sides to be recorded and joined.

**Tracing:** OpenTelemetry, trace context propagated from the edge through the adapters, with vendor calls as spans so partner latency is separable from ours.

**Alerting** on unprotected linked orders, limit refresh stalls, reconciliation not run, and consumer lag beyond the position freshness target.

---

## 18. Deployment, Operations & QA

### 18.1 Runtime
Containers on Kubernetes, in-region. Core services run on a standard minimal base image. **The vendor adapters are the exception**: they run on a RHEL 9.3 base image matching the vendor's stated requirement, with the vendor library and its licence material, and are the only workload with a vendor-imposed runtime constraint. The licence is the **file-based CAPI Key**, not a host-bound machine code — see `AR-1` for why that distinction is what makes running them on Kubernetes possible at all.

### 18.2 Build
Rust workspace, one binary per service. The adapter crates additionally compile a C++ shim with g++ 13.1.0 in the RHEL 9.3 builder image and link the vendor library. Reproducible builds with a committed lockfile; dependency and licence scanning in CI.

### 18.3 Environments
Development, a UAT environment connected to the partner's UAT endpoints, and production. Order placement is never exercised against production exchange connectivity from a non-production environment.

### 18.4 End-of-day operations

Six operations, and **their order is not arbitrary** — each consumes the settled output of the one before it. Reconciling before settlement has been applied compares against an incomplete picture; rebuilding positions before the day's trades are final produces a figure that changes underneath the rebuild. The sequence is therefore part of the design, not an operational detail.

| # | Operation | Trigger | Depends on | Produces |
|---|---|---|---|---|
| 1 | **Intraday square-off** | Scheduled from the market calendar, before session close | Live positions | Per-position outcome: closed by run, already closed, or not closed with a reason (§7.9.2) |
| 2 | **Session close** | Exchange session end for that segment | — | Session marked closed; no further orders accepted for it |
| 3 | **Day-order expiry** | After session close | 2 | Every working day-validity order recorded as expired (`BR-OL-07`) |
| 4 | **Position close-off** | After all in-flight order activity has reached a terminal state | 2, 3 | Day's positions frozen; realised P&L final |
| 5 | **Settlement application** | On settlement date for the relevant trades | 4, and the depository record | Unsettled quantity moves to settled; delivered quantity removed (`REQ-402`) |
| 6 | **Reconciliation** | When back-office and depository files arrive | 4, 5 | Exactly one outcome: clean, clean with attributed breaks, or not run with a reason (`REQ-403`) |

**Every operation is idempotent and resumable.** A re-run for the same trading day resumes rather than repeating: square-off skips positions already closed, expiry skips orders already terminal, settlement skips quantities already moved, reconciliation regenerates its comparison rather than duplicating breaks. This is what makes recovery from a mid-chain failure a re-run rather than a manual repair.

**A failure does not skip forward.** If step 4 cannot complete, steps 5 and 6 do not run — they would compare against a position set that is not final. The chain halts at the failure, alerts, and records that the subsequent steps were **not run with a stated reason**, which is a materially different outcome from clean and must never be recorded as one.

**Waiting on in-flight activity is bounded.** Step 4 requires every order to have reached a terminal state, which the silent-ack scenario (§15.1) can prevent indefinitely. It therefore waits a bounded period and then proceeds, recording the unresolved orders as **exposure carried past the session** rather than blocking the entire end-of-day chain on a vendor that has stopped responding. A day that cannot be closed is worse than a day closed with a named exception.

**Each operation records exactly one outcome per trading day**, and a missing outcome alerts in its own right (`REQ-403`) — a chain that never ran is otherwise indistinguishable from one that ran clean.

These six are the procedures §18.6's runbooks are written against.

### 18.5 Schema migration and rollback

The write path halts if PostgreSQL is unavailable, so a migration that must be reverted mid-session is an availability event against a 3.9-minute monthly budget. Migrations are therefore **expand-contract only**:

1. **Expand** — add columns, tables and indexes; never drop or rename in the same release. Deployed independently of application code.
2. **Migrate** — application code writes both old and new shapes, reads the new.
3. **Contract** — the old shape is dropped only after the release that stopped writing it has been stable across a full trading day.

Every step is independently reversible by deploying the previous application version, because no step makes the old code invalid. There is no `DOWN` migration on a live schema — reverting is a code rollback, not a schema rollback. Index creation is concurrent; partition drops for retention run outside market hours.

### 18.6 On-call and runbooks

Five end-of-day operations (§18.4) can each fail, and each alerts. Alerting without a runbook is a page nobody can act on, so each of the following has a documented procedure covering detection, immediate mitigation, and the decision on whether to reopen the day: session close and day-order expiry, intraday square-off, position close-off and rebuild, settlement application, and reconciliation.

Market-hours and out-of-hours rotations are distinct. During market hours the escalation target is order-path availability, where the budget is minutes. Outside them it is the end-of-day chain, where the budget is until the next open — a materially different urgency, and conflating the two produces either over-paging at night or under-response at 09:20.

### 18.7 QA
Unit and property-based tests for the state machine and money arithmetic; integration tests against a partner simulator; **replay tests** driving recorded partner event sequences — including out-of-order and duplicated updates — through the order service; load tests reproducing the 140× open burst; chaos exercises for adapter loss, Redpanda loss and Redis loss.

---

## 19. Cost Analysis & FinOps

Every figure below is derived from §5. All are `[PROPOSED: pending eng confirmation]` as absolute spend, but the *ratios* are structural and hold regardless of unit pricing.

| Component | Quantified driver | Note |
|---|---|---|
| Compute — order tier | Sized for **5,000 orders/sec** against a sustained rate of **~35/sec** — a **143× peak-to-mean ratio**. Held for the full session, the tier runs at **~0.7% utilisation** outside the burst | Dominant cost, and the ratio is the whole story: 99.3% of the tier's session-hours are headroom |
| Compute — other core services | Scales with read and event volume, not the order burst | Autoscaled; not a major line |
| Compute — adapters | 3 lanes × 2 replicas for availability = **6 minimum**. Above that floor, sizing is bounded by how many concurrent vendor sessions one adapter instance can hold — **a figure this design does not have** (`HQ-8`) | **No longer a fixed commercial floor**, following the `AR-1` reassessment: under the CAPI Key model the licence is file-based, so adapter replicas scale like any other workload. Should the engagement turn out to permit only machine-based licensing, this reverts to a fixed licensed-host count and becomes the least elastic line item again |
| Egress | Peak **~2.5 Gbps**; session average **~0.5 Gbps** → **~29.5 TB/month** | Second-largest line. Falls directly out of the fanout design and scales linearly with concurrent connections |
| PostgreSQL | **~600 GB/year**, **~4.2 TB at 7-year retention**, plus one synchronous and one read replica → **~12.6 TB provisioned** at steady state | Modest and predictable. Retention length is gated on `EB-02` and scales linearly |
| Redpanda | 64 partitions. Broadcast retention hours; order events days | Broadcast retention is deliberately short — it is replayable from the order event log, so paying to store it twice buys nothing |
| Object archive | Cold, in-region, grows ~600 GB/year | Negligible against the above |

**The lever, sized.** The order tier is the dominant cost and it is 99.3% idle outside the burst. Holding peak capacity for a **30-minute window** (pre-open warm-up through post-open settle) rather than the full **6.25-hour** session reduces that tier's provisioned hours by roughly **92%**. That is the single largest available saving and it costs nothing architecturally — it is a scheduling decision.

What makes it non-trivial is §7.2.1: warm-up must complete 15 minutes before the open, so the window cannot shrink below roughly 20 minutes without risking a shard refusing orders at the bell. **The floor on this lever is set by warm-up time, not by cost appetite** — which is why bounding warm-up is a cost decision as much as a correctness one.

No token or inference economics apply; no AI workload exists in this system.

---

## 20. Technology Stack Summary

| Component | Choice | Alternatives considered | Why rejected | Why this choice |
|---|---|---|---|---|
| Core service language | **Rust** | Go, Java, C++ | Go's GC pauses are hard to reconcile with a 3 ms p99 under a 140× burst; Java the same with a larger footprint; C++ gives the latency without the memory-safety guarantees that matter on a money path | Stated engineering mandate. Independently justified: predictable latency with no GC, memory safety on a path where a use-after-free is a financial incident, and a strong type system for state-machine correctness |
| Vendor integration | **Rust binary + thin `extern "C"` C++ shim** | Pure Rust FFI; C++ adapter service | Direct Rust-to-C++ binding is not possible — the vendor exposes C++ classes and packed structs, not a C ABI. A wholly C++ adapter would put vendor toolchain constraints on service logic | Keeps every line of business logic in Rust per the mandate, while confining C++ to a few hundred lines of ABI glue and the vendor's own RHEL 9.3 / g++ 13.1.0 requirement to one build image |
| Web framework | axum | actix-web, warp | Comparable performance; axum's tower middleware ecosystem is the better fit for the tracing and auth layers | Mature, tokio-native, strong OpenAPI generation support for the Stage 8 gate |
| Async runtime | tokio | async-std, glommio | async-std is effectively unmaintained; glommio's thread-per-core model is appealing for the shard design but has a far smaller ecosystem | Ecosystem depth, and thread-per-core is achievable within tokio via runtime pinning |
| Primary datastore | PostgreSQL | MySQL, MongoDB, Cassandra | Document and wide-column stores trade away the transactional guarantees the money path needs, for scale this workload does not require | Relational domain, transactional correctness, native partitioning for retention, mature in-region managed offerings |
| Cache | Redis, **plus in-process for fail-closed data** | Redis for everything; in-process for everything | Redis-for-everything makes it a single point of failure for the write path, since instrument reference and session data fail closed. In-process-for-everything cannot share per-account limit state across shard replicas or subscription state across gateway nodes | Split by failure semantics rather than by convenience: what fails closed lives in-process so its loss is impossible while the process runs; what fails open lives in Redis, where loss degrades rather than stops |
| Event backbone | **Redpanda, self-hosted** | **Apache Kafka**, RabbitMQ, NATS JetStream, SQS | **Kafka** is the closest alternative and was the original choice — it loses on operational weight rather than capability: a JVM to tune and a separate coordination quorum, for a workload peaking at 20k events/sec that neither product finds demanding. RabbitMQ and SQS offer no replayable partitioned log for the projections to rebuild from. NATS JetStream was close but has a thinner track record at this event rate | Kafka-API compatible, so the client (`rdkafka`) and every partitioning and consumer-group decision in this document are unchanged — this is a deployment choice, not an architectural one. Single C++ binary, no JVM, no separate coordination cluster, better tail latency. **Self-hosted rather than managed**, which keeps §16's data-residency requirement a property of our own infrastructure rather than a dependency on a vendor's region availability |
| Client | React + TypeScript | Svelte, Vue, server-rendered | Comparable technically; ecosystem and hiring depth decide it for a long-lived trading surface | Mature accessibility tooling, strong typed API client generation from the OpenAPI contract |
| Client rendering | CSR with CDN-served shell | SSR, SSG, ISR | Every view is authenticated and per-account, so SSR caches nothing and adds a tier | Static shell caches perfectly; data is always live or explicitly stale |
| Transport (client) | REST + WebSocket | gRPC-web, GraphQL, SSE | GraphQL adds flexibility the fixed read patterns do not need while complicating per-field authorisation; SSE is unidirectional and the client must send subscription changes | Small fixed surface, mandatory OpenAPI generation, bidirectional stream |
| Transport (internal) | gRPC over mTLS | REST, message-only | REST costs more serialisation on the hot path without schema enforcement | Typed contracts, low overhead, native mTLS integration |
| Orchestration | Kubernetes | VMs, serverless | Serverless cannot hold the long-lived vendor connections the adapters require; plain VMs lose the deployment ergonomics. Note that a **machine-based** vendor licence would have made Kubernetes untenable for the adapters entirely, since every reschedule invalidates it — the CAPI Key model is what keeps this choice available (`AR-1`) | Standard operational model, with the adapters on their own pool for the RHEL 9.3 runtime rather than for licensing |

---

## 21. Risk Analysis

| # | Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|---|
| AR-1 | ~~Vendor licence host-binding caps adapter scale-out~~ **REASSESSED at Stage 7 — the original framing was wrong and the corrected one is more urgent** | High | Medium | The vendor offers **two** licence models, and the design had assumed the wrong one. A **machine-based code** is invalidated by *"any changes to the hostname, IP address, or MAC address"* — which every Kubernetes pod reschedule performs, so the adapters would fail on their first eviction, not merely fail to scale. A **CAPI Key** (`CAPI.key` with `COZY_LICENSE_FILE_PATH`), which the vendor offers to brokers specifically, is file-based and not host-bound. **The design now assumes the CAPI Key model**, which removes the fixed-host constraint from §14 and §19 entirely. This is a documentation reading, not a contract: it requires commercial confirmation before Phase 1, and if only machine-based licensing is available the adapters must move to pinned nodes with stable identity and the fixed-host cost floor returns |
| AR-2 | **The 3 ms budget proves unachievable once every local check is included**, forcing either a check to move off the path or the budget to be renegotiated | High | Medium | Per-stage latency attribution from day one (§17). Renegotiate the budget explicitly if breached — never silently drop a check |
| AR-3 | **Shard-affine dedup loses its map on an unclean node loss, or two nodes briefly both believe they own an account during a planned rebalance** — either admits a duplicate placement | High | Low | Intent log written before submission; rebuild on restart; **epoch-fenced ownership leases** for planned handoff (§7.2), with the outgoing owner draining and then rejecting, and stale-epoch writes refused at the log. Requests are held or rejected during transition rather than answered. Refusing to answer is the safe failure |
| AR-8 | **The shard-local sellable balance diverges from the holdings system of record**, admitting an oversell or blocking a legitimate sale | High | Low | Warm-up loads from holdings before accepting; asynchronous commitment records; end-of-day reconciliation treats any divergence as a break (`REQ-403`) rather than a silent correction. Divergence rate is monitored, not assumed zero |
| AR-4 | **Open-bell burst exceeds provisioned capacity** because the 140× ratio is an estimate over an unconfirmed peak | High | Medium | Load-test to 2× the assumed peak before Phase 1. Per-account rate limits (`REQ-104`) exist partly as protection here but land only in Phase 3 — a real gap, related to `R-04` |
| AR-5 | **Limit refresh cannot sustain 30 s across 1M accounts** via the partner's service lane, which the vendor itself describes as the lane permitted to lag | High | Medium | Validate refresh throughput against `A-2` early. If unachievable, the staleness bound widens and `R-12`'s divergence rate rises — which the 1% threshold is designed to detect |
| AR-6 | **The C++ shim becomes a memory-safety hole** in an otherwise Rust system, on the highest-consequence path | Medium | Medium | Keep the shim minimal and mechanical; no business logic; sanitiser builds in CI; treat every shim change as requiring the same review as a money path |
| AR-7 | **Redpanda loss during market hours degrades every read view simultaneously** while the write path keeps accepting | Medium | Low | The read-API fallback (`REQ-502`) is a requirement precisely for this, and the ingest ring (§7.4a) means a short outage costs latency rather than data. Exercise both in chaos testing rather than assuming they work |
| AR-10 | **Redpanda's core is under the Business Source License, not Apache 2.0**, and the firm is regulated. A licence objection discovered late would force a migration of the event backbone after code is written against it | Medium | Medium | The swap is protocol-compatible in both directions, so reverting to Apache Kafka is a deployment change rather than a rewrite — that is the property that makes this risk tolerable rather than blocking. Obtain legal sign-off on BSL terms before Stage 8, and record the outcome. See `HQ-7` |
| AR-11 | **Redpanda operational familiarity is thinner than Kafka's**, so an incident at 03:00 has a smaller pool of people who have seen it before | Medium | Medium | Offset by there being materially less to operate — one binary, no JVM heap tuning, no coordination quorum. Require runbook coverage (§18.6) for broker loss, partition leadership change and disk pressure before Phase 1 goes live, rather than relying on general Kafka knowledge transferring |
| AR-9 | **The ingest ring's `fsync` interval widens the recovery window** | ~~High~~ **Low** | Medium | **Downgraded at Stage 7, `HQ-6` resolved.** The vendor's `GetAllOrders(lUpdateTimeSec, lUpdateTimeNsec)` replays every order updated after a given time, and with both set to zero returns **the entire trading day** — keyed by the same `lNorenUpdateTime` pair §9.1 already uses as the sequence. The ring's loss window is therefore bounded by a day of replay rather than by seconds, so the `fsync` interval cannot outrun recovery. It remains a correctness parameter with a stated maximum, but the failure it guarded against is no longer reachable. The vendor documents this as its own disconnection-recovery procedure |

---

## 22. Migration & Legacy Integration Strategy

**None applicable.** The platform is greenfield: no order service exists, so there is no strangler-fig boundary, no dual-write period, no anti-corruption layer over a legacy system, and no cutover. This is stated explicitly rather than omitted, because its absence is what removes an entire class of risk normally present in a system of this kind.

The one integration that behaves *like* a legacy constraint is the vendor client library, whose toolchain and licensing requirements are absorbed by the adapter boundary in §7.4 rather than allowed to shape the rest of the system. That boundary is the anti-corruption layer in everything but name.

---

## 23. Open Questions

| # | Question | Blocks | Owner |
|---|---|---|---|
| HQ-8 | **How many concurrent vendor sessions can one adapter instance hold, per lane?** Raised at Stage 7's re-review: resolving `AR-1` removed the licensed-host ceiling and replaced it with "vendor connection capacity", which nothing defines. Substituting an undefined constraint for a defined one is worse than the constraint it replaced — the old ceiling was at least a number someone could ask for | Adapter tier sizing above the 6-replica availability floor; §19's cost model | Chief Technology Officer with vendor |
| HQ-1 | **PARTIALLY RESOLVED at Stage 7.** The vendor documents two licence models; the CAPI Key model is file-based rather than host-bound and is offered to brokers. The design now assumes it. **Commercial confirmation still required** that this engagement is entitled to a CAPI Key rather than a machine-based code — the engineering answer is settled, the commercial one is not | ; if machine-based only, the fixed-host floor returns to §14 and §19 | Chief Technology Officer with vendor |
| HQ-2 | Can the service lane sustain per-account limit refresh within 30 s at 1M accounts, or is the bound wider? | `A-2`, `AR-5`, `REQ-102` | Chief Technology Officer with vendor |
| HQ-3 | What is the statutory retention period? (`EB-02`) | Partition retention, archive sizing | Head of Compliance |
| HQ-4 | Is the depository authorisation surface synchronous, and what is its latency? | Delivery-sell path shape | Head of Compliance |
| HQ-5 | What is the actual observed shape of the open-bell burst at a comparable broker? | Peak provisioning window, cost | Head of Retail Broking |
| HQ-6 | **RESOLVED at Stage 7.** `GetAllOrders(lUpdateTimeSec, lUpdateTimeNsec)` replays every order updated after a supplied timestamp; with both set to zero it returns the full trading day, keyed by the same `lNorenUpdateTime` pair used as the sequence in `lld-backend.md` §9.1. The vendor documents this as its own disconnection-recovery procedure | Closed. `AR-9` downgraded High → Low | Resolved from the vendor specification |
| HQ-7 | Does legal accept Redpanda's Business Source License terms for a regulated broking platform? | `AR-10`. Not blocking design — the choice is protocol-compatible with Apache Kafka in both directions — but must be answered before Stage 8 commits operational tooling to it | Head of Compliance with Chief Technology Officer |

Carried from the PRD and unresolved by design: `R-04` (no operator stop until Phase 3), `EB-01` (no dates, blocks Stage 7).
