# Execution Plan — Order, Position and Holding Platform

**Stage:** 7 — Planning
**Source of truth:** `lld-backend.md` (1,566 lines, APPROVED), `lld-frontend.md` (573 lines, APPROVED), `lld.md`, `hld.md` §7.0 phase matrix
**Scope of this plan:** **Phase 1**, decomposed to task level. Phases 2 and 3 are sequenced at component level only — the LLDs design them fully, but decomposing them now would produce an ordering that the Phase 1 build will invalidate.

---

## 0. Architectural Style — Recorded, Not Decided

This planner's generic guidance assumes a modular monolith. **The finalized LLD does not define one.** It defines ten separately-deployed services across five node pools, and the separation is load-bearing rather than stylistic:

| Boundary | Why it cannot be consolidated |
|---|---|
| Vendor adapters | RHEL 9.3 runtime with the vendor toolchain and a local-SSD ingest ring — a runtime constraint no other service carries. **Not licence-pinned**: the `AR-1` reassessment at Stage 7 established the CAPI Key model is file-based rather than host-bound |
| Order shards | Pre-scaled before market open, warm-up gated; consumers scale on lag. Different signals, different pools |
| Read projection vs stream gateway | `REQ-502` requires the read path to work **when live delivery has failed**. A shared component cannot satisfy that |
| Adapter runtime | RHEL 9.3 with the vendor toolchain; every other service runs distroless |

The planner's own **Rule of Authority** ("the LLD is the unmodifiable source of truth") and its Execution Rule 7 ("if the LLD defines Microservices, do not consolidate them into a monolith") both resolve this in favour of the LLD. Task assignment below uses the LLD's crate and service structure exactly as defined, and **no module is invented, renamed, merged or split**.

**This plan defines execution order only.** It contains no dates, durations or estimates — `EB-01` records that no phase has an agreed schedule, and ordering does not require one.

---

## 1. Task Breakdown

### Foundation

**TASK-01 — Cargo workspace scaffold**
- Purpose: Establish the workspace, pinned toolchain, lint policy and CI skeleton so every subsequent crate compiles under identical rules.
- Input Dependencies: none
- Output Produced: `Cargo.toml` workspace, `rust-toolchain.toml` (1.83), `clippy` and `rustfmt` config, `unsafe_code = "forbid"` in every crate except `vendor-ffi`
- Files / Modules: `order-platform/Cargo.toml`, `rust-toolchain.toml`, `.github/workflows/`
- Module Ownership: workspace root — owns no domain boundary

**TASK-02 — Frontend monorepo scaffold**
- Purpose: Establish the two apps and four packages with TypeScript strict, Vite and the CI lint/type gate.
- Input Dependencies: none
- Output Produced: `apps/trading`, `apps/ops`, `packages/*` skeletons, strict `tsconfig`
- Files / Modules: `apps/`, `packages/`
- Module Ownership: frontend workspace root

**TASK-03 — PostgreSQL schema and migrations**
- Purpose: Create every table, index, partition and check constraint from `lld-backend.md` §2, expand-contract ready.
- Input Dependencies: none
- Output Produced: migration set; `orders`, `order_event`, `trade`, `sellable_balance` with hash and range partitioning, `committed_within_holding` constraint
- Files / Modules: `migrations/`
- Module Ownership: data layer — shared, owned by the order-path team per `hld.md` §7.9a

**TASK-04 — C++ shim over the vendor library**
- Purpose: Provide an `extern "C"`, exception-free, POD-only surface over the vendor's C++ client so Rust can bind it.
- Input Dependencies: none
- Output Produced: `shim/` compiled with g++ 13.1.0 in the RHEL 9.3 builder image, licensed via the file-based CAPI Key rather than a machine-based code — the latter is invalidated by any hostname, IP or MAC change and so cannot survive a pod reschedule (`AR-1`)
- Files / Modules: `shim/`
- Module Ownership: `vendor-ffi` boundary — marshalling only, no logic

### Shared crates and packages

**TASK-29 — Infrastructure provisioning**
- Purpose: Create the Redpanda topics, Redis instance and object storage every service assumes exists. Added after a dependency probe found six tasks consuming topics and Redis keys with no task creating them.
- Input Dependencies: none
- Output Produced: Redpanda topics with 64 partitions keyed by account, per-consumer-group dead-letter topics, the compacted reference topic and the control topic; Redis with replication and automated failover; write-once object storage for the audit archive
- Files / Modules: `infra/topics/`, `infra/redis/`, `infra/storage/`
- Module Ownership: infrastructure — not a runtime module; owned jointly, changed by the order-path team

**TASK-30 — `api-types` crate**
- Purpose: House the view DTOs — `OrderView`, `PositionView`, `HoldingView`, `LimitsResponse` — that both the API layer and the stream frames depend on. Added after a probe found `StreamFrame` in the `events` crate referencing `OrderView`, which is defined in the API contract, producing a cycle between TASK-06 and TASK-20.
- Input Dependencies: TASK-05
- Output Produced: view types with their `serde` and `utoipa` derives; the mapping from domain types at the boundary
- Files / Modules: `crates/api-types/`
- Module Ownership: `api-types` — shared contract surface; expand-contract discipline as for `events`

**TASK-05 — `domain` crate**
- Purpose: Order state machine, money and quantity newtypes, `UpdateSeq`, position arithmetic — the types every service shares.
- Input Dependencies: TASK-01
- Output Produced: `OrderState`, `OrderStateMachine::apply` as a total function, `Price`/`Quantity`/`ClientRef` newtypes, `Position::apply`
- Files / Modules: `crates/domain/`
- Module Ownership: `domain` — single owning team; additive changes only

**TASK-06 — `events` crate**
- Purpose: Event schemas and serde contracts shared by producers and consumers.
- Input Dependencies: TASK-01, TASK-05, TASK-30
- Output Produced: order event, fill, control and dead-letter envelopes; `StreamFrame`
- Files / Modules: `crates/events/`
- Module Ownership: `events` — the cross-team seam; expand-contract from first release

**TASK-07 — `telemetry` crate**
- Purpose: Tracing, metrics and OpenTelemetry setup applied uniformly.
- Input Dependencies: TASK-01
- Output Produced: subscriber init, span conventions, metric registry
- Files / Modules: `crates/telemetry/`
- Module Ownership: `telemetry`

**TASK-08 — `wal` crate**
- Purpose: The local durable append log with the memory-ring, writer-thread, committed-offset design, used by both the ingest ring and the intent log.
- Input Dependencies: TASK-01
- Output Produced: append, replay, truncate; batched `fsync` with the interval exposed as a correctness parameter
- Files / Modules: `crates/wal/`
- Module Ownership: `wal` — one mechanism, two callers

**TASK-09 — `vendor-ffi` safe wrapper**
- Purpose: Bind the shim and present a `Send`-safe async interface; the only crate permitted `unsafe`.
- Input Dependencies: TASK-01, TASK-04, TASK-05
- Output Produced: `VendorGateway` trait, paisa and symbol conversion at the boundary, `catch_unwind` on every callback
- Files / Modules: `crates/vendor-ffi/`
- Module Ownership: `vendor-ffi`

**TASK-10 — `design-system` package**
- Purpose: Tokens and primitives shared by both frontend apps, with comfortable and compact densities.
- Input Dependencies: TASK-02
- Output Produced: token set, `Button`, `Input`, `Table`, `Dialog`, `Badge`
- Files / Modules: `packages/design-system/`
- Module Ownership: `design-system`

**TASK-11 — `formatting` package**
- Purpose: Indian money and number formatting with lakh/crore grouping and paisa conversion — one implementation, because a second would eventually disagree.
- Input Dependencies: TASK-02
- Output Produced: currency, quantity, date and relative-time formatters
- Files / Modules: `packages/formatting/`
- Module Ownership: `formatting`

### Data access and adapters

**TASK-12 — Repository implementations**
- Purpose: `OrderRepository` and `SellableRepository` against the schema, with the contracts in §6.6 honoured exactly.
- Input Dependencies: TASK-03, TASK-05
- Output Produced: `sqlx` implementations; unique-violation-as-success on replay; optimistic locking on `sellable_balance`
- Files / Modules: `crates/persistence/`
- Module Ownership: data access — narrow traits, no shared god-repository

**TASK-13 — `adapter-fast`**
- Purpose: Transactional lane — place, modify, cancel, order margin, `GetOrderNumberByGui`.
- Input Dependencies: TASK-09, TASK-06, TASK-07, TASK-29
- Output Produced: fast-lane binary; licence validation gating readiness; per-ordinal `Client_Name` resolution, since the vendor requires a unique instance name and the adapter therefore deploys as a StatefulSet rather than a Deployment
- Files / Modules: `services/adapter-fast/`
- Module Ownership: vendor adapters

**TASK-14 — `adapter-stream` and ingest ring**
- Purpose: Streaming lane — order updates, fills, holdings callbacks — plus the three-stage ingest path.
- Input Dependencies: TASK-09, TASK-08, TASK-06, TASK-07, TASK-29
- Output Produced: stream-lane binary; memory ring, writer thread, publisher; class-based shedding
- Files / Modules: `services/adapter-stream/`
- Module Ownership: vendor adapters

**TASK-15 — `adapter-service`**
- Purpose: Informational lane — RMS limits, scrip master, session calendar, depository mandates; publishes reference data to the compacted topic.
- Input Dependencies: TASK-09, TASK-06, TASK-07, TASK-29
- Output Produced: service-lane binary; reference-topic producer
- Files / Modules: `services/adapter-service/`
- Module Ownership: vendor adapters

### Core services

**TASK-16 — Order service: shard runtime**
- Purpose: Shard-affine runtime — dedup map, sellable balance, epoch-fenced ownership, warm-up gating readiness.
- Input Dependencies: TASK-05, TASK-08, TASK-12, TASK-06, TASK-29
- Output Produced: `ShardRuntime`, ownership leases, the four-load concurrent warm-up
- Files / Modules: `services/order/`
- Module Ownership: order service

**TASK-17 — Pre-trade check chain**
- Purpose: The ordered chain — block, reference version, session, instrument, parameter, mandate, affordability — all in-process.
- Input Dependencies: TASK-05, TASK-16
- Output Produced: `Check` trait and Phase 1 chain; fail-closed eligibility, fail-open affordability
- Files / Modules: `services/order/checks/`
- Module Ownership: order service — deliberately not a separate service

**TASK-18 — Order submit, amend and withdraw orchestration**
- Purpose: The write path itself — the two-I/O-call orchestration, and amend/withdraw gated on the vendor order number.
- Input Dependencies: TASK-16, TASK-17, TASK-13
- Output Produced: `submit`, `amend`, `withdraw`; intent-log-before-submit ordering; recovery sweep via `GetOrderNumberByGui`
- Files / Modules: `services/order/`
- Module Ownership: order service

**TASK-19 — Vendor update application**
- Purpose: Apply order updates and fills — §9.1 sequence handling, fill idempotency on exchange trade reference.
- Input Dependencies: TASK-05, TASK-06, TASK-14, TASK-16
- Output Produced: consumer applying `apply_vendor_update` and `apply_fill`; unknown-order events routed to the break queue
- Files / Modules: `services/order/`
- Module Ownership: order service

**TASK-20 — Edge / BFF**
- Purpose: Session termination, identity resolution, shape validation, shard routing with one retry on `NotOwner`.
- Input Dependencies: TASK-18, TASK-07, TASK-29, TASK-30
- Output Produced: axum service; Redis routing table with pub/sub invalidation; OpenAPI spec emitted from handler types
- Files / Modules: `services/bff/`
- Module Ownership: edge — holds no per-account counters

**TASK-21 — Order read projection**
- Purpose: Consume order events into the query-optimised book; serve the `REQ-502` fallback read path.
- Input Dependencies: TASK-06, TASK-12, TASK-29
- Output Produced: consumer with its own group; `current_as_of` stamping under lag; dead-lettering
- Files / Modules: `services/projection/`
- Module Ownership: order read projection

**TASK-22 — Stream gateway**
- Purpose: Terminate client WebSockets and produce the §4.1 contract — snapshot before deltas, heartbeat, close reasons.
- Input Dependencies: TASK-06, TASK-07, TASK-21, TASK-29
- Output Produced: gateway service; per-account scoping; `stream_seq` assignment; connection cap
- Files / Modules: `services/stream-gateway/`
- Module Ownership: stream gateway

### Frontend

**TASK-23 — Generated API client**
- Purpose: Generate the typed client from the emitted OpenAPI spec and wire the CI check that fails the build on a breaking change.
- Input Dependencies: TASK-20, TASK-02
- Output Produced: `packages/api-client/`, spec-diff CI gate
- Files / Modules: `packages/api-client/`
- Module Ownership: `api-client` — generated, never hand-edited

**TASK-24 — `stream` package**
- Purpose: WebSocket client, normalised store, liveness state machine, `stream_seq` gap detection, server-time offset.
- Input Dependencies: TASK-22, TASK-02
- Output Produced: `packages/stream/`; snapshot-wholesale application; `snapshot_id` discard rule
- Files / Modules: `packages/stream/`
- Module Ownership: `stream` — the one package where a library was rejected

**TASK-25 — Liveness feature**
- Purpose: Banner, diagnostics, periodic-refresh fallback, and the liveness telemetry event.
- Input Dependencies: TASK-24, TASK-10
- Output Produced: `LivenessBanner`, `useLiveness`, `client_liveness_changed` emission
- Files / Modules: `src/features/liveness/`
- Module Ownership: liveness

**TASK-26 — Order book feature**
- Purpose: Book and trade book, detail drawer, `ViewState` handling distinguishing empty from unavailable.
- Input Dependencies: TASK-23, TASK-24, TASK-10, TASK-11
- Output Produced: `OrderBookPage`, `OrderList`, `OrderDetailDrawer`, virtualisation with `aria-setsize`
- Files / Modules: `src/features/order-book/`
- Module Ownership: order book

**TASK-27 — Order entry feature**
- Purpose: The ticket — compound composition, schema validation, once-per-ticket `clientRef`, confirm dialog, request cancellation.
- Input Dependencies: TASK-23, TASK-24, TASK-10, TASK-11
- Output Produced: `OrderTicket` and children, `useOrderTicket`, dataset-version echo
- Files / Modules: `src/features/order-entry/`
- Module Ownership: order entry

**TASK-28 — Trading app assembly**
- Purpose: Compose routes, providers, error boundaries and route-level code splitting into the deployable customer app.
- Input Dependencies: TASK-25, TASK-26, TASK-27
- Output Produced: `apps/trading` deployable shell
- Files / Modules: `apps/trading/`
- Module Ownership: trading app

---

## 2. Dependency Matrix

| Task | Depends On | Unlocks | Dependency Type |
|---|---|---|---|
| TASK-01 | — | 05, 06, 07, 08, 09 | Independent |
| TASK-29 | — | 13, 14, 15, 16, 20, 21, 22 | Independent |
| TASK-30 | 05 | 06, 20 | Hard Dependency |
| TASK-02 | — | 10, 11, 23, 24 | Independent |
| TASK-03 | — | 12 | Independent |
| TASK-04 | — | 09 | Independent |
| TASK-05 | 01 | 06, 09, 12, 16, 17, 19 | Hard Dependency |
| TASK-06 | 01, 05, 30 | 13, 14, 15, 16, 19, 21, 22 | Hard Dependency |
| TASK-07 | 01 | 13, 14, 15, 20, 22 | Hard Dependency |
| TASK-08 | 01 | 14, 16 | Hard Dependency |
| TASK-09 | 01, 04, 05 | 13, 14, 15 | Hard Dependency |
| TASK-10 | 02 | 25, 26, 27 | Hard Dependency |
| TASK-11 | 02 | 26, 27 | Hard Dependency |
| TASK-12 | 03, 05 | 16, 21 | Hard Dependency |
| TASK-13 | 09, 06, 07, 29 | 18 | Hard Dependency |
| TASK-14 | 09, 08, 06, 07, 29 | 19 | Hard Dependency |
| TASK-15 | 09, 06, 07, 29 | — | Hard Dependency |
| TASK-16 | 05, 08, 12, 06, 29 | 17, 18, 19 | Hard Dependency |
| TASK-17 | 05, 16 | 18 | Hard Dependency |
| TASK-18 | 16, 17, 13 | 20 | Hard Dependency |
| TASK-19 | 05, 06, 14, 16 | — | Hard Dependency |
| TASK-20 | 18, 07, 29, 30 | 23 | Hard Dependency |
| TASK-21 | 06, 12, 29 | 22 | Hard Dependency |
| TASK-22 | 06, 07, 21, 29 | 24 | Hard Dependency |
| TASK-23 | 20, 02 | 26, 27 | Hard Dependency |
| TASK-24 | 22, 02 | 25, 26, 27 | Hard Dependency |
| TASK-25 | 24, 10 | 28 | Hard Dependency |
| TASK-26 | 23, 24, 10, 11 | 28 | Hard Dependency |
| TASK-27 | 23, 24, 10, 11 | 28 | Hard Dependency |
| TASK-28 | 25, 26, 27 | — | Hard Dependency |

Every dependency above is technical: the dependent task cannot compile or function without the prerequisite's output. No dependency records preference, grouping or ownership.

---

## 3. Execution Stages (Topological Layering)

| Stage | Tasks | Unlocked by |
|---|---|---|
| **Stage 1** | TASK-01, TASK-02, TASK-03, TASK-04, **TASK-29** | — (zero dependencies, all parallel) |
| **Stage 2** | TASK-05, TASK-07, TASK-08, TASK-10, TASK-11 | Stage 1 |
| **Stage 3** | **TASK-30**, TASK-09, TASK-12 | TASK-05 |
| **Stage 3b** | TASK-06 | TASK-30 |
| **Stage 4** | TASK-13, TASK-14, TASK-15, TASK-16, TASK-21 | TASK-06, TASK-09, TASK-12 |
| **Stage 5** | TASK-17, TASK-22 | TASK-16, TASK-21 |
| **Stage 5b** | TASK-19 | TASK-16, TASK-14 |
| **Stage 6** | TASK-18, TASK-24 | TASK-17, TASK-22 |
| **Stage 7** | TASK-20, TASK-25 | TASK-18, TASK-24 |
| **Stage 8** | TASK-23 | TASK-20 |
| **Stage 9** | TASK-26, TASK-27 | TASK-23 |
| **Stage 10** | TASK-28 | TASK-26, TASK-27 |

Every task appears in exactly one stage. No task is duplicated. Stages 3b and 5b exist because TASK-30 and TASK-16 are prerequisites discovered by the dependency probe; splitting rather than renumbering keeps the stage identifiers stable for anything already referencing them.

---

## 4. Critical Path

```
TASK-01 → TASK-05 → TASK-30 → TASK-06 → TASK-16 → TASK-17 → TASK-18 → TASK-20 → TASK-23 → TASK-27 → TASK-28
```

**Eleven sequential tasks — recomputed after the dependency probe, and one longer than first stated.** The original path ran through `TASK-12` (repositories); the true longest chain runs through `TASK-30` (`api-types`) and `TASK-06` (`events`), because the shard consumes event schemas which consume view types which consume domain types. That chain was invisible while `api-types` had no owning task, and its absence made the plan understate its own critical path.

Every link is a hard compile-or-function dependency with no parallel alternative:

- `domain` cannot exist before the workspace, and nothing else can exist before `domain` — the state machine and money types are consumed by every service.
- `api-types` cannot exist before `domain`, because the view types map from domain types at the boundary.
- `events` cannot exist before `api-types`, because `StreamFrame` carries view types in its snapshot and delta payloads.
- The shard runtime cannot exist before the event schemas it produces and consumes.
- The check chain runs inside the shard, so it cannot precede it.
- The write path composes the shard and the checks.
- **The BFF emits the OpenAPI spec** from its handler types, so the generated client cannot exist before the BFF.
- The order ticket consumes the generated client.

**The single highest-leverage link is TASK-20 → TASK-23.** The whole frontend beyond the design system is blocked on the API client, which is blocked on the BFF emitting its spec. Any slip in the backend write path propagates in full to every customer-facing feature.

**Delays on this path block:** TASK-26 and TASK-27 (both frontend features), and therefore TASK-28. Tasks off the path — TASK-15, TASK-19, TASK-25 — absorb slack without blocking assembly.

---

## 5. Optimized Execution Plan

### Sequential Execution Path (critical path — strict ordering)

`TASK-01` → `TASK-05` → `TASK-30` → `TASK-06` → `TASK-16` → `TASK-17` → `TASK-18` → `TASK-20` → `TASK-23` → `TASK-27` → `TASK-28`

### Parallel Execution Sets

| Stage | Runs simultaneously |
|---|---|
| 1 | TASK-01 ∥ TASK-02 ∥ TASK-03 ∥ TASK-04 ∥ TASK-29 |
| 2 | TASK-05 ∥ TASK-07 ∥ TASK-08 ∥ TASK-10 ∥ TASK-11 |
| 3 | TASK-30 ∥ TASK-09 ∥ TASK-12 |
| 3b | TASK-06 |
| 4 | TASK-13 ∥ TASK-14 ∥ TASK-15 ∥ TASK-16 ∥ TASK-21 |
| 5 | TASK-17 ∥ TASK-22 |
| 5b | TASK-19 |
| 6 | TASK-18 ∥ TASK-24 |
| 7 | TASK-20 ∥ TASK-25 |
| 8 | TASK-23 |
| 9 | TASK-26 ∥ TASK-27 |
| 10 | TASK-28 |

**The frontend workspace, design system and formatting package are deliberately on the earliest possible stages** despite the frontend being blocked late. They have no backend dependency, so starting them in Stages 1–2 removes them from the critical path entirely.

---

## 6. Layered Mermaid DAG

```mermaid
graph LR

subgraph S1["Stage 1 - Foundation"]
A[Rust Workspace]
B[Frontend Workspace]
C[DB Schema]
D[C++ Shim]
end

subgraph S2["Stage 2 - Shared Primitives"]
E[Domain Crate]
F[Telemetry]
G[WAL Crate]
H[Design System]
I[Formatting]
end

subgraph S3["Stage 3 - Contracts"]
J[Events Crate]
K[Vendor FFI]
L[Repositories]
end

subgraph S4["Stage 4 - Adapters and Shard"]
M[Fast Lane]
N[Stream Lane and Ingest]
O[Service Lane]
P[Shard Runtime]
Q[Read Projection]
end

subgraph S5["Stage 5 - Order Logic"]
R[Pre-Trade Checks]
S[Update Application]
T[Stream Gateway]
end

subgraph S6["Stage 6 - Write Path"]
U[Submit Amend Withdraw]
V[Stream Package]
end

subgraph S7["Stage 7 - Edge"]
W[BFF and Routing]
X[Liveness Feature]
end

subgraph S8["Stage 8 - Client Contract"]
Y[Generated API Client]
end

subgraph S9["Stage 9 - Features"]
Z[Order Book]
AA[Order Entry]
end

subgraph S10["Stage 10 - Assembly"]
AB[Trading App]
end

A --> E
A --> F
A --> G
B --> H
B --> I
C --> L
D --> K
E --> J
E --> K
E --> L
J --> M
J --> N
J --> Q
K --> M
K --> N
K --> O
G --> N
G --> P
L --> P
L --> Q
P --> R
N --> S
Q --> T
R --> U
M --> U
T --> V
U --> W
V --> X
H --> X
W --> Y
Y --> Z
Y --> AA
V --> Z
V --> AA
X --> AB
Z --> AB
AA --> AB
```

---

## 7. Professional Dependency Graph

```
ROOT NODES (no dependencies)
  TASK-01 Rust workspace ──┬─────────────────────────────────────────┐
  TASK-02 FE workspace  ───┼──┐                                      │
  TASK-03 DB schema     ───┼──┼──┐                                   │
  TASK-04 C++ shim      ───┘  │  │                                   │
                              │  │                                   │
CONVERGING                    │  │                                   │
  TASK-05 domain ◄────────────┼──┼───────────────────────────────────┘
     │                        │  │
     ├──► TASK-06 events ─────┼──┼──► TASK-13/14/15 adapters ──┐
     ├──► TASK-09 vendor-ffi ─┘  │                             │
     └──► TASK-12 repos ◄────────┘                             │
              │                                                │
              ├──► TASK-16 shard ──► TASK-17 checks ──► TASK-18 write path
              └──► TASK-21 projection ──► TASK-22 gateway ──┐  │
                                                            │  │
DIVERGING                                                   │  ▼
  TASK-24 stream pkg ◄──────────────────────────────────────┘  TASK-20 BFF
     │                                                             │
     ├──► TASK-25 liveness ──┐                                     ▼
     ├──► TASK-26 book ◄─────┼──────────────────────── TASK-23 api-client
     └──► TASK-27 entry ◄────┤                                     │
                             │                                     │
TERMINAL NODE                ▼                                     │
  TASK-28 trading app ◄──────┴─────────────────────────────────────┘
```

---

## 8. Visual Execution Flow

```text
🚀 Stage 1 (Start)
├── Rust Workspace
├── Frontend Workspace
├── DB Schema
└── C++ Shim

        │
        ▼

⚙️ Stage 2 — Shared Primitives
├── Domain Crate
├── Telemetry
├── WAL Crate
├── Design System
└── Formatting

        │
        ▼

⚙️ Stage 3 — Contracts
├── Events Crate
├── Vendor FFI
└── Repositories

        │
        ▼

⚙️ Stage 4 — Adapters and Shard
├── Fast Lane
├── Stream Lane and Ingest
├── Service Lane
├── Shard Runtime
└── Read Projection

        │
        ▼

⚙️ Stage 5 — Order Logic
├── Pre-Trade Checks
├── Update Application
└── Stream Gateway

        │
        ▼

⚙️ Stage 6 — Write Path
├── Submit / Amend / Withdraw
└── Stream Package

        │
        ▼

⚙️ Stage 7 — Edge
├── BFF and Shard Routing
└── Liveness Feature

        │
        ▼

⚙️ Stage 8 — Client Contract
└── Generated API Client

        │
        ▼

⚙️ Stage 9 — Features
├── Order Book
└── Order Entry

        │
        ▼

✅ Stage 10 (Final Assembly)
└── Trading App
```

---

## 9. Structured Architecture Execution Graph (Spark DAG)

```text
   +------------------+  +------------------+  +------------------+  +------------------+
   | TASK-01          |  | TASK-02          |  | TASK-03          |  | TASK-04          |
   | Rust Workspace   |  | FE Workspace     |  | DB Schema        |  | C++ Shim         |
   +------------------+  +------------------+  +------------------+  +------------------+
            │                     │                     │                     │
     ┌──────┼──────┐        ┌─────┴─────┐               │                     │
     │      │      │        │           │               │                     │
+------------------+ +------------------+ +------------------+ +------------------+
| TASK-05          | | TASK-07          | | TASK-10          | | TASK-08          |
| Domain Crate     | | Telemetry        | | Design System    | | WAL Crate        |
+------------------+ +------------------+ +------------------+ +------------------+
     │                                             │                     │
     ├─────────────┬─────────────┐                 │                     │
     │             │             │                 │                     │
+------------------+ +------------------+ +------------------+           │
| TASK-06          | | TASK-09          | | TASK-12          |◄──────────┘
| Events Crate     | | Vendor FFI       | | Repositories     |
+------------------+ +------------------+ +------------------+
     │                     │                     │
     └──────┬──────────────┴──────┬──────────────┘
            │                     │
+------------------+  +------------------+  +------------------+
| TASK-14          |  | TASK-16          |  | TASK-21          |
| Stream Lane      |  | Shard Runtime    |  | Read Projection  |
+------------------+  +------------------+  +------------------+
            │                     │                     │
            │          +------------------+  +------------------+
            │          | TASK-17          |  | TASK-22          |
            │          | Pre-Trade Checks |  | Stream Gateway   |
            │          +------------------+  +------------------+
            │                     │                     │
            └─────────────┐       │                     │
                          │       │                     │
                 +------------------+          +------------------+
                 | TASK-18          |          | TASK-24          |
                 | Write Path       |          | Stream Package   |
                 +------------------+          +------------------+
                          │                             │
                 +------------------+          +------------------+
                 | TASK-20          |          | TASK-25          |
                 | BFF and Routing  |          | Liveness Feature |
                 +------------------+          +------------------+
                          │                             │
                 +------------------+                   │
                 | TASK-23          |                   │
                 | API Client       |                   │
                 +------------------+                   │
                          │                             │
            ┌─────────────┴─────────────┐               │
+------------------+          +------------------+      │
| TASK-26          |          | TASK-27          |      │
| Order Book       |          | Order Entry      |      │
+------------------+          +------------------+      │
            │                             │             │
            └─────────────┬───────────────┴─────────────┘
                          │
                 +------------------+
                 | TASK-28          |
                 | Trading App      |
                 +------------------+
```

---

## 10. Phase 2 and Phase 3 — Component Sequencing Only

Not decomposed to task level. The Phase 1 build will establish real module shapes, and a task decomposition written now would be invalidated by it.

| Phase | Components, in dependency order |
|---|---|
| **Phase 2** | Position engine → Holdings service → End-of-day chain → Positions and holdings frontend features → Requirement preview → Outcome notifications |
| **Phase 3** | Advanced order coordinator → Risk operations service → Rate and value limits → Block check → Ops console features |

Within Phase 2, the position engine precedes holdings because the sellable balance depends on settled and unsettled quantities the engine's trade application establishes; the end-of-day chain depends on both, since it closes off positions before applying settlement.

---

# Coding Agent Execution Rules

The coding agent MUST adhere to the following rules while implementing this execution plan:

1. Treat the finalized LLD as the sole architectural authority.
2. Preserve the exact module, package, namespace, and folder structure defined by the finalized LLD.
3. Implement code only within the module assigned in the Task Breakdown.
4. Never create new architectural modules unless they already exist in the finalized LLD.
5. Never rename, merge, split, or reorganize existing modules.
6. Never move files across module boundaries.
7. Preserve the architectural style defined by the finalized LLD.
   - If the LLD defines a Modular Monolith, do not introduce microservices, additional deployables, or new architectural layers.
   - If the LLD defines Microservices, do not consolidate them into a monolith.
8. Interact with other modules only through the interfaces, contracts, APIs, or boundaries defined by the finalized LLD.
9. Do not bypass module boundaries by directly accessing another module's internal implementation.
10. If implementation appears to require an architectural change, stop implementation and request an updated LLD instead of modifying the architecture.
11. The execution plan defines implementation order only. It never authorizes architectural changes.
