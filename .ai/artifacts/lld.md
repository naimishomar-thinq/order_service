# LLD Consistency Pass — Backend (5a) against Frontend (5b)

**Stage:** 5c — Consistency Pass
**Inputs:** `.ai/artifacts/lld-backend.md` (1,332 lines), `.ai/artifacts/lld-frontend.md` (461 lines)
**Method:** Mechanical extraction and set comparison of every API path, then field-level and status-level comparison of the contracts both documents describe. This is a cross-check, not a regeneration — neither source document is rewritten here.
**Date:** 2026-08-14

---

## 0a. Pass 3 — Independent Probe of Both LLDs

After pass 2 reported no discrepancies, both documents were probed directly using contradiction hunting and the seam question rather than path comparison. **Three findings, and the first is a defect introduced by pass 2's own remediation.**

### P3-1 — The stream `Delta` envelope demanded a field three of its four entity kinds cannot populate

Pass 2 added `Delta { entity: EntityKind, seq: UpdateSeq, … }`. But `UpdateSeq` is defined in backend §9.1 as the vendor's `lNorenUpdateTime` pair, and **only orders and trades have one**. A position is derived from trades by our own arithmetic; a holding from settlement. Neither has a vendor update time.

The contract written to close the previous gap therefore could not be implemented for three of the four entities it covers.

**Resolved by separating two concerns the single field had conflated:**

| Concern | Field | Purpose |
|---|---|---|
| Transport ordering | `stream_seq` — per connection, gapless from 1 | A gap means a frame was lost and the connection must resume, regardless of which entities were involved |
| Entity ordering | Inside `payload` | Orders carry the `UpdateSeq` pair; positions and holdings carry a server-assigned `revision`; trades carry neither, being immutable once reported |

The backend now states the distinction explicitly, and the frontend's delta handling checks `stream_seq` for loss and the entity's own field for staleness — never conflating them. The note that trades deliberately carry no revision is included because adding one to an immutable entity invites code that checks it.

### P3-2 — The frontend collapsed two staleness limits back into one

`hld.md` §11 splits the **price staleness limit** from the **delivery silence limit** and states they tune independently, sharing a 5-second value only by coincidence of their derivations. The frontend had a single `useStaleness(asOf, limitMs)` and never named which limit a caller passed — `PnlCell` said only *"older than the limit"*.

**Resolved** by two hooks, `usePriceStaleness` and `useDeliverySilence`, each closing over its own limit. The document now records why the obvious single-hook factoring was rejected: every call site would choose a constant, and the first to choose wrong would produce a bug visible only as a figure withheld slightly too eagerly. A unit test asserts the two do not share a constant.

This is the same defect the HLD carried at review pass 6 and had corrected — reintroduced two stages later in a different document, which is why it is recorded rather than quietly fixed.

### P3-3 — The frontend LLD stated no phasing at all

Zero mentions of Phase. The HLD carries a phase matrix and the backend LLD splits Part I from Part II, but an implementer reading the frontend alone would build positions, holdings and the entire operator console for Phase 1.

**Resolved** with §2a, a component-to-phase table. It also states the consequence for the stream client: the snapshot frame's `positions` and `holdings` arrays are **empty until Phase 2**, and the client must tolerate that rather than treat it as a load failure — a detail that would otherwise surface as a Phase 1 bug.

### Assessment

Path-set comparison in pass 2 could not have found any of these. All three are semantic: a type that cannot be populated, a distinction that was collapsed, and an absence of scope. **A consistency pass verifies that two documents agree; it does not verify that either is right.** The probe is a separate check and, on this evidence, a necessary one.

---

## 0. Pass 2 — After Remediation

All four findings from pass 1 are closed. Re-run mechanically, not by re-reading.

| Metric | Pass 1 | Pass 2 |
|---|---|---|
| Paths defined by backend | 19 | 19 |
| Paths referenced by frontend | 11 | **19** |
| Frontend references not defined by backend | **2** | **0** |
| Backend definitions not referenced by frontend | 8 | **0** |

**The path sets are now identical in both directions.**

| # | Finding | Status |
|---|---|---|
| 2.1 | `WS /v1/stream` defined by neither document | **Closed.** Backend §4.1 now defines the full contract — a tagged `StreamFrame` enum (`Snapshot`, `Delta`, `Heartbeat`, `Closing`), snapshot-before-delta as a stated server guarantee, and the sequence reusing §9.1's `lNorenUpdateTime` pair rather than inventing a second ordering scheme for the wire |
| 2.2 | Seven operator endpoints behind a wildcard | **Closed.** Frontend §11 enumerates all seven with capability, use and status handling. A missing capability **hides** the control rather than disabling it |
| 2.3 | Three endpoints with features but no contract entry | **Closed.** `convert`, `positions/{id}/trades` and `holdings/{isin}/purchases` now carry entries with their error mappings |
| 2.4 | Path parameter naming | No action, as recorded |

### Two things the remediation added that pass 1 did not ask for

Both emerged from writing the contract rather than from the finding itself, and both close races the earlier design left open:

- **`snapshot_id` on every delta.** On reconnection, a delta from the previous connection can still be in flight. Tagging each delta with the snapshot it follows means a stale one is discarded rather than applied to a newer baseline — the wire-level counterpart of `BR-OL-03`'s monotonic rule, which the design had at the entity level but not at the transport level.
- **`server_time` on the heartbeat and the snapshot.** The client performs all staleness arithmetic against it, so a device with a wrong clock cannot make a current view appear stale or a stale view appear current. The frontend already required this (`hld.md` §13); nothing was producing it.

### One decision worth recording

**There is no subscribe message.** A connection receives everything for its account; only price ticks are scoped, via a `watch` frame. The absence is deliberate — an account's own order flow is small and always wanted, so a subscription protocol would add a negotiation round trip and a class of "subscribed to the wrong thing" bugs to solve a problem that does not exist at this volume.

**Pass 2 verdict: no discrepancies.** The remainder of this document is the pass 1 record, retained because the findings it describes are the reason the current contracts exist.

---

## 1. Summary of Agreement — Pass 1 Record

| Dimension | Result |
|---|---|
| Paths defined by backend | 19 |
| Paths referenced by frontend | 11 |
| **Paths referenced by frontend but not defined by backend** | **2 — one is a genuine gap** |
| Paths defined but not referenced | 8 — mostly explicable, one class is a frontend omission |
| DTO field agreement on shared types | Agrees |
| Error code and status agreement | Agrees |
| Behavioural contract agreement | Agrees, and in two places the frontend enforces a backend rule more strictly than the backend requires |

**Verdict of this pass: one blocking discrepancy, one major, one minor, one cosmetic.** The blocking one is not a mismatch between the two documents — it is a contract **neither** of them defines, which each assumed the other owned.

---

## 2. Discrepancies

### 2.1 Blocking — `WS /v1/stream` is defined by neither document

The frontend LLD consumes it (§11, §12) and builds `packages/stream`, the liveness machine and the entire `REQ-500`–`REQ-503` contract on top of it. **The backend LLD does not mention `/v1/stream` anywhere.**

The cause is a seam, and each side is individually defensible:

- Backend LLD §1 scopes out *"stream gateway internals — the contract it consumes is defined in §4; its connection handling is a client-facing design and belongs with Stage 5b."*
- Frontend LLD §11 states it conforms to the backend contract and *"no endpoint is proposed here that the backend has not defined."*

Backend deferred the contract to the frontend; frontend assumed the backend had defined it. **The result is that the platform's most consequential realtime contract — snapshot-then-deltas, heartbeat cadence, close codes, resume semantics — is specified in neither low-level design.**

What is missing, concretely:

| Undefined | Needed by |
|---|---|
| Snapshot message shape, and its ordering guarantee relative to deltas | `REQ-500` |
| Delta message envelope — entity kind, sequence, payload | `REQ-500` |
| Heartbeat message shape and the server time it carries | `hld.md` §13, and the client's clock-skew defence |
| Close codes mapped to `Liveness.cause` (`network` / `platform` / `session`) | `REQ-505`, and `LivenessBanner`'s three states |
| Subscription semantics — what a connection subscribes to, and whether the client asks | `REQ-500` |
| Per-account connection cap behaviour on exceeding it | `hld.md` §7.8 |

The frontend's `Liveness` discriminated union names three causes that must originate somewhere; today nothing produces them.

**Recommendation:** the backend LLD owns this, because the message envelope and sequence semantics are server-side facts — in particular the sequence, which must be the same `lNorenUpdateTime` pair the backend already established in §9.1. Stage 5a adds a stream contract section; Stage 5b then conforms to it rather than assuming it.

### 2.2 Major — the frontend addresses seven operator endpoints as one wildcard

Frontend §11 lists `/v1/ops/*` as a single row. The backend defines seven distinct operator endpoints with different capability requirements — `view`, `block`, `square_off`, `limit_change` — and different request shapes.

A wildcard cannot be cross-checked, so **no field-level or authorisation-level agreement has been verified for the entire operator console**. The frontend's `BlockAccountDialog` is specified in detail in §7 and its `confirmed` handling does agree with the backend — but that agreement was verified from a component spec, not from the API table where a reviewer would look for it.

**Recommendation:** enumerate the seven endpoints in frontend §11 with their capability requirements, so the console's contract is checkable rather than assumed.

### 2.3 Minor — three backend endpoints have frontend features but no frontend contract entry

| Endpoint | Frontend feature that needs it | Requirement |
|---|---|---|
| `POST /v1/positions/{id}/convert` | Position product conversion | `REQ-304` |
| `GET /v1/positions/{id}/trades` | Position traceability to contributing trades | `REQ-303` |
| `GET /v1/holdings/{isin}/purchases` | Cost-basis detail | `REQ-404` |

Each appears in the frontend's component hierarchy or folder structure but is absent from its API contract table. Not a mismatch — an incompleteness on the frontend side, and the kind that surfaces as a surprise during implementation rather than as a defect in production.

### 2.4 Cosmetic — path parameter naming differs

Backend uses `{order_id}`, `{position_id}`, `{account_id}`, `{isin}`; the frontend writes `{id}` throughout. **Not a real discrepancy** — the client is generated from the backend's OpenAPI spec, so generated parameter names come from the backend regardless of how the design document abbreviates them. Recorded so a reviewer does not raise it as one.

---

## 3. API Contract Agreement — Verified

Where both documents specify the same thing, they agree. Checked field by field.

### 3.1 Order placement

| Element | Backend (5a §4) | Frontend (5b §11, §8) | Agree |
|---|---|---|---|
| `client_ref` required on request | Yes, `ClientRef` | Yes, branded `ClientRef`, generated once per ticket | Yes |
| `instrument_ref_version` echoed | Yes, `u64` | Yes, from `useInstrumentRef()` | Yes |
| `deduplicated` on response | `bool` | Treated as **success, not error** | Yes |
| 200 for a deduplicated retry | Explicit, with reasoning | Explicit — *"200 with `deduplicated: true` is success, not a duplicate error"* | Yes |
| 409 `REFERENCE_DATA_STALE` | Defined | Silent refetch then re-prompt | Yes |
| 422 `INSUFFICIENT_FUNDS` carries shortfall | `ErrorDetail` | Shortfall plus add-funds route (`REQ-107`) | Yes |
| 409 `ORDER_NOT_YET_ACKNOWLEDGED` | Defined (`OA-4`) | Control disabled with explanation, not an error toast | Yes |

### 3.2 Staleness-carrying responses

| Element | Backend | Frontend | Agree |
|---|---|---|---|
| `/v1/limits` returns `obtained_at` and `stale` | Yes | Rendered with age; `RequirementPreview` consumes both | Yes |
| `PositionView.unrealised` nullable when price stale | `Option<Money>` | `PnlCell` withholds and shows an em dash | Yes |
| `current_as_of` on every derived view | Contract-level obligation | `ViewState.currentAsOf` on the ready and stale variants | Yes |
| `HoldingView.not_sellable_reason` | `Option<NotSellableReason>` | `SellableCell` renders the reason | Yes |

### 3.3 Block confirmation

Both documents treat `confirmed: false` as **HTTP 200 with a warning**, not an error status. The backend states the reasoning — a 5xx would imply nothing happened, which is false and would push an operator to retry rather than investigate. The frontend branches on the field rather than the status. This is the sharpest agreement in the pass, and the one most likely to have diverged, since the intuitive choice on both sides is an error status.

---

## 4. Where the Frontend Is Stricter Than the Backend Requires

Two cases, both deliberate, recorded so a future change does not "simplify" them:

1. **`rejectReason` is sanitised twice.** The backend sanitises for display (`hld.md` §16); the frontend additionally never routes it through `dangerouslySetInnerHTML`. Neither layer is the sole defence, which is the correct posture for untrusted third-party text on a path to a browser.
2. **The client validates before submitting** even though the server re-validates everything. Justified by the dataset-version echo: the client validates against the same version the server checks, so the two cannot silently disagree — the version check catches it at submit.

---

## 5. Behavioural Contracts — Cross-Checked

| Contract | Backend position | Frontend position | Consistent |
|---|---|---|---|
| Order state advances only on vendor report | *"the state advances only when the vendor reports it"* (§6.2) | No optimistic UI; the ticket never writes to the stream store | Yes, strongly |
| Exactly-once on `client_ref` | Dedup in shard, 200 on retry | One `clientRef` per ticket, reused across retries | Yes |
| Fail-open affordability, fail-closed mandate | `BR-PT-04` in the check chain | A stale limit does not block submission on the client either | Yes |
| Liveness never claimed without delivery | Heartbeat produced server-side | Client marks stale from its own timer, independent of any server signal | Yes |
| Snapshot before deltas | **Undefined — see 2.1** | Assumed and depended upon | **No** |

The last row is the same gap as §2.1, reached from the behavioural direction rather than the path direction. Two independent methods finding it raises confidence that it is real rather than an artefact of how the extraction was done.

---

## 6. Conclusion

The two low-level designs agree wherever both specify the same thing, and they agree on the details most likely to diverge: deduplication semantics, staleness fields, the block-confirmation flag, and the prohibition on optimistic order state.

**The material finding is not a disagreement but an absence.** The realtime stream contract, on which four requirements and the platform's central trust claim depend, is specified by neither document because each scoped it to the other. That is the characteristic failure mode of a fullstack split, and catching it is precisely why this pass exists as a separate stage rather than being folded into either side's review.

**Required before Stage 6:** close §2.1 by adding the stream contract to the backend LLD. §2.2 and §2.3 should be closed at the same time. §2.4 requires no action.
