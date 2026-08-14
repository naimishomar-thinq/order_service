# LLD Review Report — Order, Position and Holding Platform

**Stage:** 6 — LLD Review
**Reviewers:** `lld-reviewer` (backend), `frontend-lld-review` (frontend) — both run because scope is `fullstack`
**Subjects:** `lld-backend.md` (1,422 lines), `lld-frontend.md` (522 lines), `lld.md` (consistency pass)
**Upstream baseline:** `hld.md` (APPROVED, 1,174 lines), `docs/specs/001-order-service/` (48 requirements)
**Date:** 2026-08-14

---

## Verdict

**Verdict:** APPROVED

**Round 2.** All six findings from round 1 are discharged and verified mechanically. Backend: **Ready for Implementation** — zero P0, zero P1, zero P2. Frontend: **Ready for Implementation** — zero Critical, zero Should-address.

`lld-reviewer`'s threshold is zero-tolerance with no conditional tier, so this verdict means the documents are implementable as written, not implementable-with-caveats.

### Round 2 — discharge verification

| # | Round 1 finding | Severity | Status |
|---|---|---|---|
| 1 | No Manifest | P0 | **Discharged.** All 13 `hld.md` §7 entries enumerated — 11 Included, 3 Excluded with reasons. Verified by extracting §7 headings from the HLD and diffing against the Manifest: zero missing. Both exclusions carry real justifications, and §7.0 is listed as excluded-because-not-a-component specifically so a completeness check returns clean rather than flagging a silent gap |
| 2 | Stale baseline citation | P1 | **Discharged** by the Manifest, which cites components rather than a line count — a line count was never a version |
| 3 | Omission: Edge / BFF | P0 | **Discharged.** New §5a. The shard-routing mechanism the review found undesigned is now specified: routing table in Redis written only by the coordinator, in-process cache with pub/sub invalidation, and a **single retry on `NotOwner`** with the reasoning stated — one retry absorbs a sub-second rebalance window, two would mask a genuine routing fault. The section also makes the BFF explicitly **non-authoritative** about ownership, so a stateless autoscaling tier never holds correctness for exactly-once placement |
| 4 | Omission: order read projection | P0 | **Discharged.** New §5b, at §9's depth. Notably it resolves lag behaviour in a way the review did not ask for: beyond the freshness target the read API **stamps responses with the projection's own `current_as_of`** rather than the request time, so a lagging projection produces a visibly stale answer instead of a confidently wrong one |
| 5 | Omission: vendor adapters | P0 | **Discharged.** New §5c covering per-lane responsibilities, lifecycle, and the four `unsafe`-boundary invariants each with its rationale. Two details close real gaps: connection loss is detected by the **vendor's own connection-status callback rather than a timeout**, and licence validation failure causes the adapter to **fail readiness rather than start degraded** |
| 6 | No configuration inventory | P1 | **Discharged.** New §5d, 15 parameters each classified as Correctness, Performance, Operational or Policy — and it names the two cross-dependencies most likely to be changed in isolation: heartbeat against delivery silence, and shard count against partition count |
| 7 | Frontend: no observability | 🔴 | **Discharged.** New §21a leads with the `client_liveness_changed` event and the `connectionId` that makes `REQ-501`'s server-side join possible. Emitted on **every** transition, not sampled, because a false-liveness occurrence is rare by design and absolute by target. Adds `stale_figure_withheld` — a counter for how often the platform declines to show a number, which is otherwise invisible because withholding is correct behaviour producing no error |
| 8 | Frontend: no request cancellation | 🔴 | **Discharged.** New §21b. `AbortController` on key change plus a monotonic request ordinal on `RequirementPreview`, justified because the displayed figure is money the customer acts on. The important line is the last: **mutations are never cancelled** — aborting a submission in flight does not un-submit the order, it only destroys our knowledge of the outcome |
| 9 | Frontend: virtualisation vs screen reader | 🟡 | **Discharged.** `aria-setsize`, `aria-posinset`, `aria-rowcount`, plus a full-render fallback when assistive technology is detected. §20 and §16 now cross-reference each other so the performance and accessibility sections cannot drift apart |
| 10 | Frontend: cross-tab session | 🟡 | **Discharged.** `BroadcastChannel` propagation of session termination, with the reasoning: a stale tab would otherwise render `live` against a connection the server has closed — the platform asserting freshness on a session that no longer exists. Also states which state must be consistent across tabs and which need not |

### Round 2 — new findings

**None.** Checked specifically: the Manifest against the HLD's §7 heading set (zero missing); the three new module sections against the components they claim to design; §5d's parameter list against the literals still appearing inline elsewhere (consistent); and the frontend's new sections against the contracts they consume.

### Assessment

Round 1's findings were almost entirely **absences rather than errors**, and the Manifest is why they persisted through three prior probes: with nothing enumerating what the HLD assigned to this LLD, completeness could not be checked and three whole components stayed invisible. The lesson generalises past this document — **a probe verifies that what is written is right; only an inventory verifies that what should be written exists.**

Two of the discharges went beyond what was asked and closed real gaps in doing so: the projection's staleness stamping, and the adapter's fail-readiness-on-licence-failure. Both came from writing the module properly rather than from the finding itself.

---

## Round 1 record

**Verdict:** CHANGES_REQUESTED

Backend: **Not Ready** — 1 P0 in Gate 0, 3 P0 drift Omissions in Gate 1, 1 P1 in Gate 2.
Frontend: **Not Ready** — 2 Critical, 2 Should-address.

`lld-reviewer` operates a zero-tolerance threshold with no "ready with conditions" tier: any P0 or P1 is Not Ready, full stop. That threshold is met several times over, so the combined verdict is `CHANGES_REQUESTED`.

**This is not a weak pair of documents.** Both are dense, both are specific, and both have been probed three times already. The findings below are almost entirely of one kind: **things the documents do not mention at all**, rather than things they get wrong. That is the characteristic failure of a design reviewed repeatedly for internal consistency — each probe checked whether what was written was right, and none checked whether what was missing should have been there. A Manifest exists precisely to make that check mechanical, and its absence is why three whole components went unnoticed.

---

## Backend Review (`lld-reviewer`)

### Baseline Confirmation

| Item | Status |
|---|---|
| PRD referenced | Yes — `docs/specs/001-order-service/`, 48 requirements |
| HLD referenced | **Partial** — cited as *"1,162 lines"*; the HLD is now 1,174 lines and changed after this LLD was written (§7.5.2 rewritten, §4.1 added) |
| API Contract referenced | Yes — the LLD is itself the contract source, generated to OpenAPI |
| Guardrails checked | Yes — `hld.md` non-functional targets treated as normative |
| **Manifest present** | **No** |

### Gate Results

| Gate | Result |
|---|---|
| Gate 0 — Baseline & Manifest | **Fail** — 1 P0, 1 P1 |
| Gate 1 — Consistency & Drift | **Fail** — 3 Omissions, all P0 |
| Gate 2 — Module Completeness | **Fail** — 1 P1 |
| Gate 3 — Implementability | **Pass** |

### Findings

```
Severity: P0
Gate: Baseline & Manifest
Observation: The LLD has an "Out of scope for this LLD" list in §1 naming three
exclusions, but no Manifest — no enumerated list of every module the HLD assigns
to this LLD, each marked Included or Excluded.
Impact: Completeness cannot be checked against modules nobody has listed. This is
not theoretical: the three Omissions below were all invisible without it, and
three prior probes of this document failed to catch any of them precisely because
there was no list to check against.
Recommendation: Add a Manifest enumerating all twelve components the HLD defines
in §7.1–§7.10, each marked Included or Excluded with a reason.
```

```
Severity: P1
Gate: Baseline & Manifest
Observation: §1 cites the HLD as "1,162 lines". The HLD is now 1,174 lines and has
changed materially since — §7.5.2 was rewritten for vendor-managed cover and bracket
orders, and §4.1's stream contract was added.
Impact: A line count is not a version. A reader cannot tell which HLD this LLD was
written against, and the reviewer cannot tell whether a divergence is drift or
simply a stale citation.
Recommendation: Cite the HLD by approval state and iteration, not line count.
```

```
Severity: P0
Gate: Consistency & Drift
Drift Type: Omission
Observation: HLD §7.1 defines the Edge/BFF as a component with real
responsibilities — session termination, identity resolution, request validation,
routing to the account-owning shard, and explicitly NOT rate limiting. The LLD
mentions "Edge/BFF" zero times as a module. §4 is titled "API Contract & Edge
Layer Design" but designs endpoints, DTOs and auth — not the component.
Impact: The shard-routing mechanism is undesigned. The order service is
shard-affine and rejects requests it does not own (PlaceError::NotOwner), so
something must know which shard owns an account and route accordingly — and
nothing in either LLD says what, or how it learns the mapping, or what happens
during a rebalance when the mapping changes.
Recommendation: Add a module section for the Edge/BFF covering shard-mapping
source, routing on ownership change, and the validation split already stated in §4.
```

```
Severity: P0
Gate: Consistency & Drift
Drift Type: Omission
Observation: HLD §7.10 defines the Order read projection, which owns REQ-005's
order and trade book and is the documented fallback path for REQ-502 when
streaming fails. The LLD mentions it zero times.
Impact: REQ-005 is traced to §2 (schema) and §4 (endpoints), but the consumer that
builds the read model — its consumer group, idempotency, lag behaviour, and what
it does when it falls behind — is designed nowhere. REQ-502's fallback is a
requirement precisely because live delivery can fail; the component serving that
fallback has no design.
Recommendation: Add a module section for the projection consumer, at the depth
given to the position engine in §9.
```

```
Severity: P0
Gate: Consistency & Drift
Drift Type: Omission
Observation: HLD §7.4 defines three vendor adapters, one per vendor lane, and §7.4a
defines the ingest path in detail. The LLD mentions "vendor adapters" zero times as
a module. The FFI boundary appears in tech-stack.md and the stream contract in §4.1,
but the adapter modules themselves — lifecycle, connection management, callback
registration, per-lane isolation — are undesigned.
Impact: This is the component with the licence constraint (AR-1), the C++ shim, and
the only unsafe code in the system. It is the highest-risk module in the platform
and it has no module design.
Recommendation: Add a module section covering adapter lifecycle, callback
registration, connection recovery, and the safe-wrapper boundary.
```

```
Severity: P1
Gate: Module Completeness
Area: Configuration
Observation: Tunables are stated inline throughout — the 30 s limit staleness bound,
the 2 GB ring, the 15 s warm-up target, the 1 s block-confirmation timeout, 64
partitions, 16 shards, fsync intervals — with no section pulling them into
configuration or named constants.
Impact: Several of these are described elsewhere in the same document as
"correctness parameters with a stated maximum" (AR-9, the fsync interval). A
correctness parameter scattered across prose as a literal is one an operator will
eventually tune without knowing it is one.
Recommendation: Add a configuration section listing every tunable with its default,
permitted range, and whether it is a performance knob or a correctness parameter.
```

### Implementability Score

| Module | Score |
|---|---|
| Order service, pre-trade checks, state machine | Fully specified |
| Position engine, holdings, EOD chain | Fully specified |
| Advanced order coordinator, risk operations | Fully specified |
| Ingest path | Specified with gaps — the adapter that owns it is undesigned |
| **Edge/BFF, order read projection, vendor adapters** | **Absent** |

Gate 3 passes on its own terms: every flow that *is* designed has pseudocode covering happy path and exception branches, and the test strategy is concrete and executable. The failure is Gate 1's, not Gate 3's.

---

## Frontend Review (`frontend-lld-review`)

### Defining constraints

This design is judged against three: **honesty of displayed state**, **exactly-once submission under retry**, and **graceful degradation of real-time delivery**. The document nails all three — the no-optimistic-UI rule, the once-per-ticket `clientRef` lifetime, and the liveness contract are each specified better than typical. The findings below are elsewhere.

### Three Doors

| Door | Result |
|---|---|
| Coverage | Pass — all nine frontend-owned requirements plus the client half of five more |
| Fidelity | Pass — conforms to the backend contract; §2a now states phasing |
| Readiness | **Fail** — two Critical gaps below |

### Findings

```
Severity: 🔴 Critical
Dimension: Observability & Telemetry
Observation: The document has no observability dimension. "Telemetry" appears once,
in a negative constraint ("no PII in client logs or error telemetry"). No error
tracking, no performance logging, no product analytics.
Impact: This is not a generic completeness gripe — it breaks a requirement.
hld.md §17 specifies the REQ-501 false-liveness metric as "client-reported liveness
reconciled against server-side delivery records, which requires BOTH sides to be
recorded and joined." The server side is designed. The client side, which must emit
its liveness state for the join to exist, is designed nowhere. The metric cannot be
computed, so REQ-501's central guarantee is unverifiable in production.
Recommendation: Add an observability section specifying the liveness telemetry
event, its schema and emission points, plus error tracking and the Core Web Vitals
worth watching.
```

```
Severity: 🔴 Critical
Dimension: Data Layer & API Design
Observation: No handling of out-of-order responses anywhere. Zero mentions of
AbortController, request tokens, or stale-response discard. The RequirementPreview
(REQ-106) refetches as the customer changes quantity and price, and /v1/limits is
polled alongside.
Impact: Rapid typing produces multiple in-flight requirement requests. An earlier
response landing after a later one displays a margin requirement for a quantity the
customer has already changed — on the screen they use to decide whether they can
afford the trade. TanStack Query mitigates this for identical query keys, but the
document neither says so nor addresses the case where the key changes per keystroke.
Recommendation: State the request-cancellation strategy explicitly — AbortController
on key change, or a monotonic request token with stale-response discard — and name
it in the RequirementPreview spec.
```

```
Severity: 🟡 Should address
Dimension: Edge Cases & Accessibility
Observation: §20 specifies virtualisation beyond 500 rows; §16 specifies WCAG 2.2 AA.
The tension between them is not addressed — no aria-setsize, aria-posinset, or
documented trade-off.
Impact: Virtualised rows are unmounted, so a screen reader cannot determine list
length or announce position. An order book that is accessible at 400 rows silently
stops being accessible at 600.
Recommendation: Specify aria-setsize and aria-posinset on rendered rows, or document
the fallback of rendering fully for assistive technology.
```

```
Severity: 🟡 Should address
Dimension: State Management
Observation: Multi-tab consistency is addressed for order submission (§23, two tabs
sharing a clientRef) but not for session state. Nothing covers logout or session
expiry in one tab while another remains open.
Impact: One tab shows an authenticated trading session while another has expired —
and the stale tab's liveness banner would show "live" against a connection the
server has closed.
Recommendation: Specify BroadcastChannel or storage-event propagation of session
termination, or scope it out explicitly.
```

### What is genuinely good

Worth naming specifically, because these are the decisions most designs get wrong:

- **The `clientRef` lifetime is specified as a lifetime, not a value.** Generated once per ticket, reused across retries. Most designs mention an idempotency key and leave its lifetime implicit, which is exactly how double-submission bugs arise.
- **`ViewState` separates `empty` from `unavailable`.** A single array with an implicit empty case cannot express "we could not load this", and REQ-005 requires the customer be able to tell them apart.
- **Two staleness hooks rather than one generic hook**, with the rejected single-hook factoring recorded and a test asserting they do not share a constant.
- **The sequence diagram's missing arrow.** No edge from the ticket into the stream store, called out in prose as deliberate. Documenting an absence is unusual and correct here.

---

## Missing Information

- Backend: shard-to-account mapping source and its behaviour during rebalance.
- Backend: projection consumer group, lag behaviour, and catch-up semantics.
- Backend: adapter lifecycle, connection recovery, callback registration.
- Backend: a configuration inventory distinguishing performance knobs from correctness parameters.
- Frontend: client telemetry schema, particularly the liveness event `REQ-501` depends on.
- Frontend: request cancellation strategy.

## Questions for the Authors

1. Were the Edge/BFF, projection and adapters deliberately deferred to a later LLD pass, or overlooked? The answer changes whether the fix is a Manifest entry marked Excluded with a reason, or three new module designs.
2. `REQ-501`'s false-liveness metric requires client-side reporting. Is that intended to be client telemetry, or was the requirement expected to be satisfiable server-side alone?
3. Does the 500-row virtualisation threshold assume a screen-reader fallback, or was the accessibility tension not considered?

## Suggested Improvements

1. Add a Manifest to `lld-backend.md` §1 enumerating all twelve HLD components as Included or Excluded with reasons. This is the highest-value single change — it makes the other three P0s self-evident and prevents the class recurring.
2. Design the three missing modules at the depth given to §9's position engine.
3. Add a configuration section to the backend LLD, marking each tunable as a performance knob or a correctness parameter.
4. Add an observability section to the frontend LLD, leading with the liveness event.
5. State the request-cancellation strategy and name it in the `RequirementPreview` spec.
6. Add `aria-setsize`/`aria-posinset` to the virtualised order book, and cross-reference it from §20 so the performance and accessibility sections do not contradict each other.

**Verdict:** CHANGES_REQUESTED
