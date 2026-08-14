# Technology Stack — Order, Position and Holding Platform

**Stage:** 3 — companion to [`hld.md`](hld.md)
**Date:** 2026-08-13

The *why* for each major choice is in [`hld.md` §20](hld.md#20-technology-stack-summary) and is not repeated here. This document is the concrete build: versions, crates, images, node pools and toolchain, at the level an engineer needs to stand the system up.

---

## Architecture Overview

Rust for every service the platform owns. One Cargo workspace, one binary per service, shared crates for domain types so the order state machine, money types and event schemas are defined once and cannot drift between services.

```
order-platform/                     Cargo workspace
  crates/
    domain/                         order state machine, money, instrument types
    events/                         Redpanda event schemas, serde contracts
    telemetry/                      tracing, metrics, OTel setup
    vendor-ffi/                     bindings + build script for the C++ shim
    wal/                            local durable append log: ingest ring + intent log
  services/
    bff/                            edge, REST + auth context
    order/                          write path, shard-affine
    position/                       fill consumer, P&L
    holdings/                       settlement, sellable quantity
    riskops/                        operator surface
    projection/                     order/trade read model
    stream-gateway/                 WebSocket fanout
    adapter-fast/                   vendor: place, modify, cancel, margin
    adapter-stream/                 vendor: acks, fills, updates
    adapter-service/                vendor: limits, reference data
  shim/                             C++ extern "C" wrapper over the vendor library
```

The `domain` crate is the reason for the workspace. Order state, terminal-state rules and monotonic sequencing are enforced by Rust's type system in one place — an illegal transition is a compile error in every service that consumes it, rather than a runtime check each service implements separately.

### Money and quantity types

Money is never `f64`. The vendor carries prices in paisa with a multiplier and precision, so `domain` defines a fixed-point `Price` (i64 paisa) and `Quantity` (i64), with conversion at the vendor boundary only. This directly implements `BR-OL-06` — exact price handling with no rounding introduced anywhere — and makes a floating-point price a type error rather than a code-review catch.

---

## Language & Toolchain

| Item | Version | Note |
|---|---|---|
| Rust | 1.83 stable, pinned via `rust-toolchain.toml` | Stable only; no nightly features |
| Edition | 2021 | |
| Build | Cargo workspace, committed `Cargo.lock` | Reproducible builds |
| Lints | `clippy::pedantic` as warnings, `unsafe_code = "forbid"` in every crate except `vendor-ffi` | The one crate permitted `unsafe` is the one that must have it |
| Formatting | `rustfmt`, enforced in CI | |
| C++ (shim only) | g++ 13.1.0 | Fixed by the vendor's stated requirement |

### Core crates

| Purpose | Crate |
|---|---|
| Async runtime | `tokio` (multi-thread, runtime pinned for shard affinity) |
| HTTP / REST | `axum`, `tower`, `tower-http` |
| gRPC (internal) | `tonic` |
| WebSocket | `tokio-tungstenite` via `axum` upgrade |
| PostgreSQL | `sqlx` — compile-time checked queries, no ORM |
| Redis | `fred` |
| Redpanda | `rdkafka` — Redpanda is Kafka-API compatible, so the client is unchanged and the broker choice is reversible without touching code |
| Local durable append log | Hand-rolled in a shared `wal` crate, used by **both** the ingest ring (§7.4a) and the order service's intent log (§7.2). One mechanism, two callers |
| Serialisation | `serde`, `serde_json`; `prost` for gRPC |
| OpenAPI | `utoipa` — spec generated from handler types, satisfying the Stage 8 Swagger gate |
| Observability | `tracing`, `tracing-opentelemetry`, `opentelemetry-otlp`, `metrics` |
| Fixed-point money | Hand-rolled in `domain` over `i64` — no decimal crate, because the vendor's paisa representation is already integral and a decimal type would invite implicit conversion |
| FFI binding | `bindgen` over the shim's C header |
| Testing | `proptest` for state-machine properties, `testcontainers` for integration |

`sqlx` over `diesel` or an ORM: queries are few, hand-written and performance-sensitive, and compile-time verification against a live schema catches drift better than a mapping layer hides it.

---

## Vendor Integration Layer

The single place the Rust mandate is qualified, and the reasoning is mechanical rather than preferential.

The vendor client is a **C++** library — class-based (`pNorenControl->PlaceOrder(...)`), with `#pragma pack` structs and callback registration. Rust has no C++ ABI, so it cannot bind this directly. The chain is:

```
vendor .so  ←  shim/ (C++, extern "C")  ←  vendor-ffi (bindgen)  ←  adapter-* (safe Rust)
```

**Shim rules, enforced in review:**
- Marshalling only. No business logic, no validation, no retry, no state.
- Every function `extern "C"`, POD arguments only, no exceptions crossing the boundary.
- Callbacks convert to owned Rust types immediately and hand off through a channel; no vendor-owned pointer outlives the callback.
- Built with sanitisers in CI.

**Safe wrapper** in `vendor-ffi` presents a `Send`-safe async interface. `unsafe` exists only there, is confined to the FFI boundary, and every block carries a safety comment justifying it.

Three adapter binaries share `vendor-ffi` but deploy separately, one per vendor lane, so a reference-data pull cannot contend with order submission.

### Local durable append log — one mechanism, two callers

Two places in this design need a latency-critical path decoupled from a remote system by a local durable append: the **ingest ring** (`hld.md` §7.4a), where the vendor callback must never block on the broker, and the **order service's intent log** (`hld.md` §7.2), where dedup durability must not wait on PostgreSQL. Both are implemented by a shared `wal` crate rather than twice, because two similar mechanisms drift and this one carries correctness weight in both callers.

| Caller | Node pool | Retention | Rebuild consumer |
|---|---|---|---|
| Ingest ring | `adapter` | ~3 min of peak (2 GB) | Publisher replays from committed offset |
| Intent log | `order` | Trading day; truncated at session close | Dedup map rebuild on restart or ownership change |

Shared properties in both cases: append-only file on **local SSD**, batched `fsync` whose interval is a **correctness parameter with a stated maximum** rather than a throughput knob, and a committed-offset marker that advances only after the downstream write is confirmed.

Implementation notes for the ingest ring specifically:

| Concern | Choice |
|---|---|
| Stages | **Memory ring → writer thread → durable log.** The callback touches only the pre-allocated memory ring; the writer thread owns all disk I/O and `fsync`. A disk write on the callback thread would not satisfy the never-block guarantee |
| Storage | Append-only file on **local SSD** on the `adapter` node pool — not network-attached |
| Size | 2 GB, ~3 minutes of peak inbound |
| Rings | Two — order events and broadcast — so shedding can be class-based without inspecting or reordering a shared queue |
| Durability | Batched `fsync` by time or count. **The interval is a correctness parameter with a stated maximum, not a throughput knob** (`AR-9`) — it sets how far the order-book re-sync must reach back |
| Crate | Hand-rolled over `std::fs` with explicit `fsync`, rather than an embedded database. A log-structured store would add a dependency, a compaction thread and a page cache to a component whose entire job is an append and an offset |
| Recovery | Publisher replays from the last committed offset on restart |

---

## Infrastructure & Runtime Topology

| Layer | Choice |
|---|---|
| Orchestration | Kubernetes, single region, in India |
| Core service image | `gcr.io/distroless/cc` — statically-linked Rust binary, no shell, minimal attack surface |
| Adapter image | RHEL 9.3 base, matching the vendor's stated platform, carrying the vendor library and the file-based CAPI Key. Deployed as a **StatefulSet** so each instance holds a unique `Client_Name` |
| Builder image | RHEL 9.3 with g++ 13.1.0 and the Rust toolchain, for adapters only |
| Ingress | Layer 7 load balancer, TLS 1.3 termination, WAF and DDoS protection |
| Service mesh | mTLS with workload identity between services |
| Secrets | External secrets manager; vendor licence and connection credentials mounted at runtime, never in an image |

### Node pools

| Pool | Workload | Sizing driver |
|---|---|---|
| `general` | BFF, risk ops | CPU, autoscaled. Note the BFF holds no per-account counters — per-account rate limiting lives in the order shard (`hld.md` §7.1), precisely because this pool's replica count varies |
| `consumer` | Order read projection, position engine, holdings service | **Redpanda consumer lag**, not CPU. Kept separate from `general` because a request-serving tier and a consuming tier have different scaling signals, and averaging them hides the one that matters. Parallelism bounded by partition count. Projection from Phase 1; position and holdings join in Phase 2 |
| `order` | Order service shards | Pre-scaled before market open; not reactively autoscaled — the open burst is faster than any autoscaler. Ownership moves under epoch-fenced leases, so rebalancing is a deliberate operation rather than a side effect of scaling |
| `adapter` | Three vendor adapters | **StatefulSet, not Deployment** — the vendor requires a unique `Client_Name` per instance, so replicas are not interchangeable; each ordinal carries its own config and its own vendor session. Sized by concurrent vendor sessions per instance — a figure not yet known (`HQ-8`) — and explicitly **not by licence** — the `AR-1` reassessment established that the CAPI Key model is file-based rather than host-bound, so this pool scales normally. Nodes remain pinned and labelled for the RHEL 9.3 runtime and local-SSD ingest ring, which is a runtime constraint, not an engineering one |
| `stream` | Stream gateway | Connection count and network egress |
| `broker` | Redpanda, self-hosted | **Stateful, local NVMe, 3 nodes for quorum.** Sized by partition count and retention, not request rate. Never autoscaled — growing a broker cluster means rebalancing partitions, which is a deliberate operation |

The `adapter` pool is the platform's hardest capacity ceiling and the only one that cannot be resolved by spending on infrastructure. It is called out here so it is not discovered during load testing.

### Managed data services

| Service | Configuration |
|---|---|
| PostgreSQL | Managed, in-region, synchronous replica for RPO 0, read replica for the projection. Hash-partitioned on account, range-partitioned on trade date. **Automated failover is mandatory, not optional** — `hld.md` §15 derives a 90-second RTO from the 99.95% availability target, and manual failover cannot meet it. Application-side connection-pool failover must be configured to match |
| Redis | Managed, replicated. Holds only derived, reconstructable state |
| Redpanda | **Self-hosted** on its own node pool, not managed — self-hosting keeps §16's India data-residency requirement a property of our own infrastructure rather than a dependency on a vendor's region availability. Single C++ binary, no JVM, no separate coordination quorum. 64 partitions keyed by account — an integer multiple of the 16 order-service shards, which must be preserved on any resize. Short retention for broadcast, long for order events. **A dead-letter topic per consumer group**, with depth alerted and items routed to the risk-operations break queue. Licensing is BSL, not Apache 2.0 — see `HQ-7` |
| Object storage | In-region, write-once for audit archive |

---

## Frontend Stack

| Item | Choice |
|---|---|
| Framework | React 18 + TypeScript, strict mode |
| Build | Vite |
| Routing | React Router |
| Server state | TanStack Query for REST reads |
| Stream state | Custom normalised store fed by the WebSocket client; deliberately not a general-purpose state library, because the liveness and staleness contract is domain logic rather than caching |
| API client | Generated from the OpenAPI spec — no hand-written request types, so a contract change breaks the build rather than production |
| Styling | CSS Modules with design tokens |
| Testing | Vitest, Testing Library, Playwright for end-to-end |
| Accessibility | `eslint-plugin-jsx-a11y` in CI, axe checks in Playwright |

Two applications share the workspace and design system: the customer trading app, and the internal risk-operations console deployed separately and reachable only from the corporate network.

---

## Continuous Integration

1. `cargo fmt --check`, `cargo clippy -- -D warnings`
2. `cargo test` — unit, property-based state-machine tests
3. Shim built under AddressSanitizer and UndefinedBehaviorSanitizer
4. Integration tests via `testcontainers` — PostgreSQL, Redis, Redpanda
5. `cargo audit` and `cargo deny` — vulnerability and licence policy
6. OpenAPI spec generated and diffed; a breaking change fails the build
7. Frontend: type-check, lint, unit, accessibility, Playwright
8. Container images scanned before push

---

## Deferred and Explicitly Rejected

| Item | Status |
|---|---|
| Service mesh sidecars for the adapter pool | Rejected — added latency on the one path with a 3 ms budget; mTLS terminated in-process instead |
| ORM | Rejected — `sqlx` compile-time checking is stronger than a mapping layer for this query set |
| Nightly Rust, `async fn` in traits via unstable features | Rejected — stable only on a money path |
| Multi-region active-active | Rejected in `hld.md` §15 — exchange connectivity is regionally anchored |
| GraphQL | Rejected in `hld.md` §8 |
| Any AI, LLM, vector or inference component | Not applicable — no such workload exists in this system |
