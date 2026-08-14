# HLD Review — Order, Position and Holding Platform

**Reviewer:** Stage 4 — `hld-reviewer`
**Date:** 2026-08-13
**Documents:** `.ai/artifacts/hld.md` (623 lines, 24 sections, 3 diagrams), `.ai/artifacts/tech-stack.md` (172 lines)
**Source of truth:** `docs/specs/001-order-service/` — index plus 7 part files, 48 requirements, scope `fullstack`
**Review type:** Eleventh delta re-review — Pass 12 immediately below, then Pass 11 and earlier.

---

## Pass 12 — seam audit of every prior fix

**Verdict:** APPROVED

Pass 11 found a defect created by a pass-9 fix, and observed that no mechanical check would catch that class — only asking *what did that change touch?* This pass applies that question deliberately to every substantive change accepted across the review.

**Four seams found. All four were created by earlier corrections, and none existed in the original draft.**

### Seam A — 🟠 The depository call was left on the write path when everything else was moved off it

Passes 8 and 9 removed synchronous external calls from the order path: the intent log went local, reference data went in-process, the sellable balance went shard-local. **The depository check was never re-tested against the rule those passes established.** §6.0 drew `ORD -.-> DEPO` labelled *"W3 sell authorisation"* while the same diagram's reading note claimed *"nothing on the path waits on a remote system except the routing partner itself"*. `HQ-4` simultaneously asked whether that surface is even synchronous — the design had placed an unmeasured external dependency on its tightest budget.

**Resolved** in new §7.2.2 by separating two things the design had conflated: a **standing DDPI mandate** is a slow-changing per-account fact and is cached in-process like limits; **per-transaction eDIS is a customer journey, not a lookup** — the order sits in an explicit *awaiting authorisation* state while a human acts, which has no relationship to a 3 ms budget. Neither is a call on the path, and the diagram now shows the depository reached only by the service lane and by the customer.

The staleness rule inverts relative to limits, and the document explains why: **a stale limit fails open because the routing partner re-checks affordability; a stale mandate fails closed because nothing downstream re-checks depository authorisation on our behalf.** That contrast is the clearest statement of `BR-PT-04`'s principle anywhere in the document — fail open where something else will catch it, fail closed where nothing will.

### Seam B — 🟠 "Ring exhaustion" became ambiguous when pass 9 split the ring

Pass 9 correctly split the ingest buffer into a memory ring and a disk ring. The shedding policy still said *"on ring exhaustion"*, there were now **four structures** (two stages × two classes), and **the memory ring had no size at all** — despite being the one that fills first.

**Resolved** with a four-row table giving size and exhaustion behaviour per stage and class. Memory ring: ~10 MB, one second of peak. Disk ring: 2 GB, three minutes. The document now states which pressure each protects against — the disk ring against broker unavailability, the memory ring against writer stall — and adds the emergency path the split created: when the writer cannot keep up, order events are written synchronously on the callback thread, **accepting a stall rather than losing a fill**. That is stated as the one circumstance in which the callback may block, and as an alarmed incident rather than normal operation. Naming a rule's exception is better than leaving two rules to conflict silently in production.

### Seams C and D — 🟠 Accumulated shard-local state invalidated the warm-up budget, and reference data lost its distribution mechanism

Every fix from pass 2 onward moved state into the order shard: dedup map, sellable balance, active blocks, depository mandates, instrument reference. §7.2.1's warm-up budget still enumerated **two** loads and claimed the cost was "the slower of the two" — a bound computed before three of the five existed. Separately, moving reference data in-process removed its Redis distribution path and nothing replaced it: one service-lane adapter, sixteen shards, no stated route between them.

**Resolved together, since they share a cause.** §7.2.1 now enumerates all five with source and population trigger, and separates them by scope — which is the insight the section needed: **per-account state gates ownership change; shard-wide state does not.** Instrument reference, the largest dataset a shard holds, is shard-wide and loaded at start of day, so it never touches the ownership-change path. Distribution is via a **compacted reference topic** every shard consumes, so sixteen shards make one vendor call and a shard joining mid-session replays rather than queries.

The section closes with the constraint this creates: *any future addition of per-account state must be added to this table and re-tested against the bound, because warm-up now governs how quickly the platform can rebalance.* That converts an accumulating problem into a checked one.

### Assessment

The seam question earns its place in the method. Four findings, none of which any other technique in this review would have surfaced — depth measurement, diagram cross-checking and contradiction hunting all pass on the pre-fix text, because in each case every individual statement remained true and only the *relationship* between an old statement and a new one was wrong.

The pattern is consistent and worth naming: **a fix that relocates something leaves its old relationships behind.** Moving reference data in-process orphaned its distribution path and created a client copy. Splitting the ring orphaned the shedding policy. Removing external calls from the write path left one behind because it was in a different section. Accumulating shard state silently invalidated a budget computed for two items.

Carried into Stage 5: when a change moves, splits or relocates anything, the checklist is **what fed it, what read it, what counted it, and what else claims a rule it just changed.**

---

## Pass 11 — directed probe of client and security

**Verdict:** APPROVED

Four findings across §13 and §16 — the two areas the reviewer had named as least-confident. All four were real. One was created by an earlier fix, which is the most useful kind to catch.

### 1 — 🟠 Nobody granted operator authority

§16 separated four operator capabilities so that viewing never confers acting. It never said **who grants them** — and granting is the most powerful action in the system. An operator able to grant themselves `square-off` holds every authority, which makes the separation theatre. §7.9.3 recorded operator actions but not authority changes, so an escalation would not even appear in the audit.

**Resolved:** capability administration moved outside the console into the identity system, held by a role no operator has; a **two-person rule** on granting or revoking the three acting capabilities, so a single administrator cannot escalate anyone including themselves; grants, revocations and attempts recorded in the operator audit with the same immutability as actions — *the authority behind an action is as auditable as the action*; and changes take effect only on the next authenticated session, so an action cannot be authorised by a permission granted after it began.

### 2 — 🟠 The most privileged surface was protected by network position

§16 asserts mTLS and workload identity throughout — a zero-trust posture. §13 then protected the **operator console** by restricting it to the corporate network. Network location is not an authentication factor, and the console is the platform's most privileged surface, not its least. The design contradicted its own stated posture at precisely the point where the posture matters most.

**Resolved:** corporate-network restriction retained explicitly as **defence in depth, never as the control**. Every request carries authenticated operator identity, second factor and a capability check, exactly as if the console were public. The document now states the test: *the design must remain correct if the network boundary is breached, because a control that fails open on a VPN misconfiguration is not a control.*

### 3 — 🟠 Untrusted vendor text reached the browser with no escaping and no CSP

`BR-OL-08` requires rejection reasons stored *exactly as received* from the routing partner. That free-form third-party text is rendered in the customer's order book. §13 specified no output encoding and **no Content Security Policy at all** — in an application whose purpose is authorising financial transactions. It also sat awkwardly against §16's "no personal data in logs", since a vendor rejection string is unstructured text that may carry identifiers.

**Resolved:** vendor text classified as untrusted input on a path to a web page — contextually escaped at render with no raw-HTML path, length-bounded and control-stripped on ingest, never used as a log format string. **The stored form stays byte-exact for audit; only rendered and logged forms are sanitised**, which is what keeps `BR-OL-08` and the sanitisation rule compatible rather than in conflict. CSP added for both applications including `frame-ancestors 'none'`, with the reasoning that clickjacking and script injection are the two web failure modes here with direct monetary consequence.

### 4 — 🟠 The client had no source for instrument reference data — a seam created by an earlier fix

The order form must validate tick size, lot size, freeze quantity and price band as the customer types. Pass 9 moved that data **in-process into the order shard** to stop Redis being a single point of failure — correctly — and in doing so created a second copy on the client with nothing making the two agree. Divergence produces the worst validation experience available: a field accepted while typing, rejected at commit, which is the rejection-comprehensibility KPI degrading by construction.

**Resolved:** a `/instruments` endpoint carrying an explicit **dataset version**, pushed updates on the existing stream connection, and — the load-bearing part — **every commit echoes the version the client validated against, and the shard rejects a commit validated against a stale version** rather than silently applying different rules from the ones the customer saw. Shaped deliberately like the affordability check: the client predicts, the server decides, disagreement is surfaced.

**This finding is the most instructive of the review.** It did not exist before pass 9; the pass-9 fix created it. A change that improves one property can open a seam elsewhere, and nothing in the mechanical checks — depth, diagram presence, contradiction hunting — would have found it, because every individual statement remained true. Only asking *what did that change touch?* surfaces this class.

### Assessment

Eleven passes. The findings have moved steadily from structural to semantic to cross-cutting: missing diagram nodes and node pools early, then wrong-field and unstated-ordering defects, and now a seam opened by a prior correction. That progression is itself a signal — the remaining defects are increasingly ones that only appear when two correct things are considered together.

Recorded for Stage 5: **after any accepted change, ask what seams it opened.** That question, applied to pass 9, would have found finding 4 immediately.

---

## Pass 10 — directed probe of the two least-confident areas

**Verdict:** APPROVED

The mechanical sweeps were exhausted, so this pass took the opposite approach: the reviewer named the two areas where confidence was genuinely lowest, and attacked those. Both turned out to be defective, and one was the most dangerous finding of the entire review.

### 1 — 🔴 The order-event sequence was undefined, and both obvious choices lose fills silently

`BR-OL-03` requires that an update whose sequence is not greater than the current recorded sequence is discarded without effect. §9 keyed `order_event` on `(order_id, sequence)` and §12 required "strictly-increasing sequences only" — **and nothing in the document said what `sequence` is.**

The routing partner offers three candidates, and the vendor's own field descriptions disqualify two:

| Candidate | Vendor description | Behaviour on a fill |
|---|---|---|
| `Kid ID` | *"increments by 1 for each **modify and cancel** order"* | **Does not increment** |
| `lNorenTimeSecEpoch` | *"updates whenever the order is **modified or cancelled**"* | **Does not increment** |
| `lNorenUpdateTimeEpoch` / `NanoSec` | *"updates on **every order update**"* | Increments |

**The failure mode is the worst kind this platform can produce.** An order filling in three parts emits three updates. Under `Kid ID` all three carry the same value, so `BR-OL-03` discards the second and third as not-newer. Filled quantity is understated, the derived position is wrong, the customer's money is wrong — **and no error is raised anywhere**, because discarding a stale update is normal, expected, correct behaviour. A correctness rule functioning exactly as designed, on the wrong input.

`Kid ID` is precisely the field a developer would choose: it is named like a sequence, starts at 1, and increments. Stage 5a would have reached for it.

**Resolved** in new §9.1, which names the correct field, tabulates both traps with the vendor's own wording as evidence, and records `Kid ID` explicitly as a rejected alternative so it is not rediscovered as an attractive one. Two further points the section adds and the design needed: fills are **ordered** by sequence but **identified** by exchange trade reference, since two fills can share a nanosecond timestamp; and the vendor's clock is used for ordering only, never for anything the customer sees as a time — ordering needs monotonicity from one source, display needs meaning.

§12's idempotency claim now points at §9.1 rather than leaving `sequence` undefined at the point of use.

### 2 — 🟠 End-of-day operations were six ordering-dependent steps in one sentence

§18.4 listed session close, day-order expiry, intraday square-off, position close-off, settlement application and reconciliation in a single line. Three problems followed:

- **The order is load-bearing and was unstated.** Reconciling before settlement is applied compares against an incomplete picture; rebuilding positions before the day's orders are terminal produces a figure that changes underneath the rebuild.
- **§18.6 demanded runbooks for procedures that were never specified.** A runbook cannot be written against a list.
- **Phase 2's entire delivery depends on this chain**, and `REQ-403` requires exactly one recorded outcome per day from it.

**Resolved** with a six-row dependency table giving trigger, prerequisites and output per step, plus three properties that were missing entirely: every operation is **idempotent and resumable**, so mid-chain recovery is a re-run rather than a manual repair; a failure **halts the chain rather than skipping forward**, recording downstream steps as *not run with a reason* — an outcome materially different from clean; and the wait for in-flight orders is **bounded**, because the silent-ack scenario (§15.1) could otherwise block end-of-day indefinitely. That last rule is stated as a judgement rather than a mechanism: *a day that cannot be closed is worse than a day closed with a named exception.*

### Assessment

Directed probing outperformed every mechanical sweep in this review. The sweeps found structural gaps — missing diagram nodes, missing node pools, disproportionate section length. The two findings here were **semantic**: a correctly-shaped design reading the wrong field, and a correctly-listed set of operations with an unstated dependency order. No amount of length-measuring or diagram cross-checking would have surfaced either.

The `Kid ID` finding in particular required reading the vendor specification against the design's own rule and noticing that the obvious field does not do what its name implies. That is the third time in this review that **checking the design against the vendor documentation** has produced a finding the design could not have produced from itself — the others being the absent reservation primitive (`EB-03`) and which lane carries a rejection. It should be a standing check in Stage 5a rather than an occasional one.

---

## Pass 9 — systematic contradiction hunt

**Verdict:** APPROVED

Passes 1–8 found defects either mechanically or because the author asked a pointed question. This pass applies the technique that produced the highest-value findings across the whole review — **contradiction hunting** — as a deliberate method rather than an accident: extract every absolute claim in the document (`never`, `always`, `only`, `cannot`, `exactly once`, `no X call`) and test each against the rest of the design.

Four findings. All were real, and one changed the architecture for the better.

### 1 — 🟠 The ingest callback's non-blocking guarantee rested on a disk write

§7.4a's entire justification is that the vendor callback must never block. Step 2 specified appending *"to a local append-only ring buffer **on disk**, with `fsync` batched"*.

**A disk write can block regardless of `fsync` batching** — dirty-page writeback throttling, page-cache pressure, a device stall. At 20,000 events/sec this is not theoretical. The component's central guarantee was therefore not provided by its own mechanism.

**Resolved** by splitting into three stages: a **pre-allocated in-memory ring** the callback appends to and returns from, a **writer thread** owning all disk I/O and `fsync`, and the publisher. The document now states why three rather than two: making the buffer durable fixed one defect, but putting the disk write on the callback thread would have traded a data-loss risk for a stall on the vendor's own delivery thread. The memory-loss window is smaller than, and nested inside, the `fsync` window `AR-9` already governs, so the recovery story is unchanged.

### 2 — 🟠 The sequence diagram and the lane table disagreed on which lane carries a rejection

§6.3 showed the **fast-lane** adapter receiving `ack / reject (RMS may reject)`. §7.4's lane table assigned acks and order updates to the **stream lane**. Both could not be true, and `REQ-102` depends on the answer: the two readings give materially different customer experiences.

**Settled from the vendor specification rather than by preference.** `PlaceOrder` returns via `PutOrderResponse`, which confirms the *request* was received. Order outcomes arrive via the `OrderUpdate` subscription — the vendor doc notes *"even OrderUpdate will be called simultaneously"* — and the `Rejection By` field (`ORA`, `SAF`, `YEL`, `RED RMS`, `PRE-RED RMS`, `EXCH`) lives on that update.

So the **stream lane is the sole source of order outcome**. The prose was right and the diagram was wrong. §6.3 now shows both lanes with the rejecting-party codes named, and §7.4's table states explicitly that the fast lane confirms receipt only.

### 3 — 🟡 The lock-free leg race cited a property that was not quite true

§7.5.2 resolved the one-cancels-the-other race by asserting both legs are *"owned by one shard… processed sequentially by a single owner"*, while §7.5 justified it via *"always owned by the same **node**"*. But `ADV` and `ORD` are separate services in both diagrams with an `ADV --> ORD` edge — two processes on one node are not a single owner, and nothing co-schedules them.

**Resolved** by restating the serialisation on the property that actually holds: `ADV` alone owns a given account's linked-order state, and that single ownership — not co-residency — is what makes the lock unnecessary. The document now says so explicitly, adds that `ADV` uses the same epoch fencing as §7.2, and names the consequence if the property were ever broken: a customer holding a reversed position.

### 4 — 🟠 Redis was described as a cache but behaved as a single point of failure

§10 and §20 both claimed losing Redis *"is never a correctness failure"*. Technically true, and materially misleading: §11 made instrument reference data and the session calendar **fail closed**, so Redis loss meant **no order could be placed at all**. Against a 3.9-minute monthly availability budget that is a total write-path outage — and while PostgreSQL received a derived 90-second RTO with automated failover, Redis had one line in §15 and no availability story anywhere.

**Resolved by changing the architecture rather than by adding a failover story.** §11 is now split by failure semantics:

| Failure mode | Location | Rationale |
|---|---|---|
| **Fails closed** — instrument reference, session calendar | **In-process, per order shard** | Anything whose absence stops order placement must not live behind a network hop. Small, slow-changing, read on every order — ideal for in-process residency, and the same reasoning as §7.3's in-process checks applied to the data those checks read |
| **Fails open** — limits, subscriptions, prices | Redis | Loss degrades rather than stops: limits fail open per `BR-PT-04`, subscriptions rebuild on reconnect, prices only gate display of derived figures |

§15's Redis row now reads *"order placement continues"* rather than *"no orders released"*, and §20's stack entry records the split with both rejected alternatives — Redis-for-everything and in-process-for-everything — and why each loses. The unified diagram notes that reference data appears on **no edge at all**, and that the absence is the point.

This is the strongest structural improvement since the sellable-quantity resolution, and it came from testing a four-word claim.

### Assessment

**Contradiction hunting should have been in the method from pass 1.** Across nine passes it has produced: the sellable-quantity blocker, the RTO/availability contradiction, the intent-log ambiguity, and now all four of the above. Every one was an absolute claim that another section falsified, and every one was mechanically findable by extracting `never`/`only`/`always`/`cannot` and testing each in turn.

Two lessons worth carrying into Stage 5 and beyond: **an absolute claim is a testable assertion, not prose**, and **a claim that is technically true can still be the most misleading sentence in a document** — "never a correctness failure" was accurate and concealed a total outage.

---

## Pass 8 — Redpanda substitution and the intent-log defect

**Verdict:** APPROVED

Two changes, both originating from a single question: *can Redpanda replace Kafka and the queue?* The first half was adopted. The second half was correctly rejected, and investigating it exposed a genuine contradiction that had survived seven passes.

### Change 1 — Kafka replaced by self-hosted Redpanda

**Assessment: sound, and the reasoning for why it is low-risk is what makes it sound.** Redpanda is Kafka-API compatible, so `rdkafka` is unchanged and every partitioning, ordering and consumer-group decision in this document survives untouched. This is a deployment choice, not an architectural one — and the document now says exactly that, which is the property that makes the licence risk (`AR-10`) tolerable rather than blocking: reverting to Apache Kafka is a redeploy, not a rewrite.

The justification does not overstate the case. It concedes that Kafka loses on operational weight rather than capability, and that at 20k events/sec neither product is stressed. A rationale that claimed a performance need would have been false.

**Self-hosted rather than managed is the right call for a specific reason** the document gives: §16 requires all processing in India, and self-hosting makes residency a property of our own infrastructure rather than a dependency on a vendor's region availability. Choosing managed would have made a compliance obligation contingent on a commercial roadmap.

Consequences correctly followed through:

| Consequence | Handled |
|---|---|
| Self-hosted means a stateful tier | New `broker` node pool — local NVMe, 3 nodes for quorum, sized by partitions and retention rather than request rate, **explicitly never autoscaled** because growing a broker cluster means rebalancing partitions |
| Deployment diagram | Rewired from a managed-service box to the in-cluster pool |
| Licensing | `AR-10` and `HQ-7` — BSL is not Apache 2.0, and for a regulated firm that is a legal question, not an engineering one. Flagged for sign-off before Stage 8 rather than assumed |
| Operational familiarity | `AR-11` — honestly rated. Fewer engineers have run Redpanda at 03:00, offset by there being materially less to run. Mitigation requires runbook coverage for broker loss, leadership change and disk pressure rather than assuming Kafka knowledge transfers |

### Change 2 — Redpanda in place of the ingest ring: correctly rejected

The ring exists because the vendor callback must never block, and **any** Kafka-protocol producer buffers internally and can block when the broker is unreachable. Redpanda lowers the probability; it does not change the failure mode. §7.4a's rejected-alternative note was generalised from "Kafka's producer" to any protocol producer, which is the accurate statement.

### The defect this question exposed

**§4 asserted the write path makes no synchronous external call. The container diagram drew `ORD --> PG` as a solid edge, and §7.2 required the intent log to be written before submission. The document never said whether that log was PostgreSQL or local storage.**

If PostgreSQL: the rule was false and the 3 ms budget was in serious doubt. If local: the rule held, but nothing said so, and Stage 5a would have had to guess — on the mechanism that guarantees exactly-once placement.

This is the same class as the pass-1 blocker: two load-bearing claims that cannot both be true, with the resolution left unstated. Seven passes missed it because both halves read as reasonable in isolation.

**Resolved** as a local append-only log on the `order` pool's SSD, mirroring the ingest ring. §7.2 now specifies storage, write cost, content, rebuild, retention and — importantly — its relationship to PostgreSQL: the intent log is a **write-path artefact**, not the system of record; the durable order record is written to PostgreSQL asynchronously, after the customer has been answered. The unified diagram was corrected accordingly: `ORD --> PG` is now dotted and labelled *async durable record*, and a new solid `W3a` edge shows the local append.

**A better mechanism fell out of it.** The intent log and the ingest ring are the same thing — a local durable append decoupling a latency-critical path from a remote system — so `tech-stack.md` now specifies one shared `wal` crate with two callers rather than two similar mechanisms that would drift. The `fsync` interval is a correctness parameter in both.

### New findings

**None.** Verified: no stale `Kafka` references outside the four deliberate ones (Apache Kafka as rejected alternative, the BSL comparison, `AR-11`, `HQ-7`) plus `Kafka-API` and `rdkafka`; six node pools all represented in the deployment diagram; six mermaid blocks with balanced fences; no placeholders.

### Assessment

The write-path claim is now true as stated rather than true-if-you-assume-the-right-thing. That matters more than the broker swap: **the only solid edges leaving the order service are a local disk append and the submit to the routing partner.** Everything else — cached limits, depository authorisation, the durable record — is dotted. The 3 ms no-synchronous-external-call rule is now a property a reader can verify from the diagram rather than a claim they must trust.

---

## Pass 7 — unified context-and-container view

**Verdict:** APPROVED

A sixth diagram was added at the author's request: §6.0, collapsing system context and container view into one, with the vendor stream path traced explicitly through the ingest ring into Kafka.

### Assessment

This is an addition rather than a correction, and it is a good one for a reason worth stating: the C4-style split between context and container is a documentation convention, not a reasoning aid. The questions people actually ask of this system — *where does a fill physically go*, *what breaks if Kafka stops* — cross that boundary, and neither diagram could answer them alone. Six passes of review had not surfaced this, because each diagram was individually consistent with the prose.

**Edge labelling by path and step** (`W1`–`W6` write, `S1`–`S6` stream, `C1`–`C3` control, `R1`–`R2` read fallback) is what makes a 23-node, 30-edge diagram legible. Without it a combined view of this size would be less useful than the two it replaces, not more.

### What the shape makes visible that the prose does not

Three properties are now readable directly off the diagram, each of which previously required holding several sections in mind:

- **No solid edge leaves the order service except the submit.** The checks are dotted — cached limits from Redis, depository authorisation. The 3 ms no-synchronous-external-call rule is now a visual property rather than a claim a reader has to take on trust across §7.2, §7.3 and §11.
- **The ingest ring is the sole buffer between the vendor and everything downstream.** Seeing it as the only path from `AS` to `KA` makes the durability argument self-evident — an in-memory buffer there loses every fill it holds on a crash.
- **The write path and the stream path touch at only two points**, `ORD` and `KA`. That independence is why orders keep flowing when the update stream goes silent (§15.1), and it is far more obvious drawn than described.

### Consistency check

Verified mechanically: both the unified and container diagrams carry the **same 12 components**, no more and no fewer. Subgraphs balanced (6 opened, 6 closed). No unquoted parentheses or ampersands in labels. The four labelled paths were each traced against their governing sections — `W` against §7.2 and §7.3, `S` against §7.4a and §12, `C` against §7.9.1, `R` against §15 and `REQ-502` — and all four agree with the prose.

### New findings

**None.** One cosmetic note, not a defect: the holdings service is `HLD` in the container diagram and `HLDS` in the unified one, because `HLD` would collide confusingly with the document's own abbreviation. Node identifiers are diagram-local, so this is correct, but it is recorded so a future reader does not mistake it for two components.

---

## Pass 6 — systematic depth sweep

**Verdict:** APPROVED

Passes 1–5 found defects reactively, three of them only because the author asked a pointed question. This pass hunts the pattern deliberately instead: **a load-bearing mechanism compressed into one sentence, or named in prose but absent from a diagram.** Rather than re-reading for impressions, the sweep measured section length against requirements owned, and cross-checked every named component against the container diagram and the node-pool assignments.

### The measurement, before

| Component | Lines | Requirements owned | In container diagram | In a node pool |
|---|---|---|---|---|
| §7.5 Advanced order coordinator | **1 paragraph** | **5** | **No** | **No** |
| §7.9 Risk operations | **1 paragraph** | **6 — most of any component** | Yes | Yes |
| §7.8 Stream gateway | **1 paragraph** | 2, plus the liveness contract | Yes | Yes |

**§7.5 was the worst instance in the document — worse than the ingest queue.** The most stateful component in the platform, holding orders across an overnight window and owning multi-leg state machines whose failure leaves a customer unprotected, existed as one paragraph, in no diagram, and in no node pool. It repeated the ingest-path failure exactly: prose asserts a component, diagrams do not contain it.

### Discharge

| Component | Status | What it now specifies |
|---|---|---|
| §7.5 Advanced order coordinator | **Discharged** — 1 paragraph → 33 lines, plus diagram node and node-pool assignment | Split into the after-market queue (§7.5.1) and the linked-leg state machine (§7.5.2). Durability in PostgreSQL rather than memory, because the accept-to-release gap is hours. Release triggered by the **market calendar rather than a wall clock**, so an early close cannot release orders into a shut market. Affordability re-checked at release, tying back to why it was deliberately skipped at queue time. Release ordering stated as a fairness property so it is not lost to a parallelising optimisation. Leg transitions tabulated, with amend-never-add on further fills. **The one-cancels-the-other race resolved by ownership rather than locking** — both legs belong to one linked order owned by one shard, so a distributed lock is unnecessary; the shard model already serialises |
| §7.9 Risk operations | **Discharged** — 1 paragraph → 35 lines | Split into block propagation (§7.9.1), square-off orchestration (§7.9.2) and audit (§7.9.3). See below — this section was concealing a genuinely undesigned mechanism |
| §7.8 Stream gateway | **Discharged** — 1 paragraph → 16 lines | Connect ordering as a contract; full re-delivery on every resume with the reasoning stated; one account per connection so no code path can broadcast across accounts; per-account connection cap with explicit closure; slow-client backpressure using the same class asymmetry as the ingest ring. Adds why fanout is **not** merged into the projection: `REQ-502` requires the read API to work when live delivery fails, and a shared component cannot satisfy a requirement that one of two things survives the other |

### The mechanism §7.9 was hiding

`REQ-601` requires a block effective within **1 second** and `BR-RO-01` requires it to be all-or-nothing. Blocks are enforced in the account-owning shard, and there are **16 shards**. The prior text said the service performs "blocks" — which is a responsibility, not a mechanism. Writing a row to PostgreSQL does not stop an order in a shard's memory.

§7.9.1 now specifies record → propagate on a **dedicated control topic** → apply in the owning shard → **acknowledge** → and, critically, a 1-second timeout after which the console shows the block as **not confirmed**. That last step is what makes `BR-RO-01` honest: showing "blocked" on the strength of a database write would display a state the platform has not achieved, and a risk desk acting on a block it wrongly believes is in force is worse off than one told the block failed.

Also closed: the control topic is separate from order events specifically so a block cannot queue behind a market-open backlog — the one case in this design where a control-plane message outranks a data-plane one.

### Sweep, after

Every one of the 12 components is now present in the container diagram and assigned to a node pool. No component owning more than two requirements is under 16 lines.

Two sections remain short and both are **correct as they stand**: §7.1 Edge/BFF at 4 lines owns no requirements and is a router — and it now earns its length by stating what it deliberately does *not* do. §7.3 Pre-trade checks at 2 lines is a pointer whose substance genuinely lives in §11 and the PRD's `BR-PT` rules. Flagging them as thin would be measuring the wrong thing; the test is length against consequence, not length alone.

### New findings

**None.** Checked: `ADV --> ORD` and `RSK --> KA` edges against the prose (consistent); the advanced order coordinator's shard-key claim against §7.2's shard model (consistent — same key, same pool, which is what makes §7.5.2's lock-free race resolution valid); block propagation against §7.2.1's warm-up list (consistent — active blocks load alongside the dedup map and sellable balance).

### Assessment

The document is 910 lines with 5 diagrams. Six passes have now been run, and the honest summary of where the value came from:

- **Passes 1–3** found the blocker and the arithmetic contradictions — genuine and mechanical, the kind of thing this review method is good at.
- **Passes 4–5** found defects only because the author asked pointed questions about position/holdings and the ingest queue.
- **Pass 6** found three more by measuring instead of reading, which is what passes 1–3 should have done.

The lesson is recorded because it generalises: **prose-length-versus-consequence and named-in-prose-versus-present-in-diagram are both cheap mechanical checks, and both caught defects that four passes of careful reading missed.** They belong in the method, not in hindsight.

---

## Pass 5 — inbound ingest path

**Verdict:** APPROVED

Prompted by a direct challenge: the reference architecture draws the vendor stream feeding a queue, and the queue feeding Kafka with backpressure handling. Both diagrams supplied by the author make it a labelled box. The HLD had it as **one clause in §12** and in **zero diagrams** — the container view drew `AS --> KA`, a direct edge.

This is a diagram–text inconsistency, which is a Step 2 check in this review's own method, and it was missed in all four prior passes. Two of those passes explicitly examined the container diagram and did not notice that a component named in the prose was absent from it.

### What the challenge exposed beyond the missing box

The single clause said *"a bounded local queue"*. §12 simultaneously guaranteed that an order event is never dropped. **A bounded in-memory queue drops everything it holds when the process dies**, so the design asserted a correctness property and specified a mechanism that violates it. That is a genuine defect, not a documentation gap, and it sat under a sentence short enough that four passes read past it.

### Discharge

| Item | Status | Evidence |
|---|---|---|
| Component design | **Discharged** | New §7.4a, named to match the reference architecture's *order stream service layer*. Three explicitly separated stages — marshal, durable ring, publisher — with the governing constraint stated first: the vendor pushes into a callback that cannot block, so there is no upstream to apply backpressure to and the only choices are buffer or shed |
| Durability | **Discharged, and the defect corrected** | The ring is now durable on local SSD with batched `fsync`, replacing the in-memory framing. The document states plainly that the earlier version traded a real correctness guarantee for a saving that does not exist |
| Sizing | **Discharged** | Derived from §5's 20,000 events/sec peak: 5 s / 30 s / 60 s tabulated, and a **2 GB ring sized at ~3 minutes of peak inbound with Kafka entirely unavailable**. At ~0.61 GB per minute the durability is close to free, which is what makes the correction obviously right rather than a trade |
| Shedding mechanism | **Discharged** | Two rings, not one. Order events never shed and overflow to slower storage with a critical incident; broadcast sheds oldest-first. The reasoning for separate rings is given — a single queue cannot shed selectively without inspection and reordering, which the ingest path has no budget for |
| Crash recovery | **Discharged** | Replay from committed offset, with the gap between last `fsync` and crash recovered by the §15.1 order-book re-sync. The key framing: the vendor remains the system of record and the ring's job is to **bound how much must be re-synced**, so the `fsync` interval is a recovery-window decision rather than a durability-absolutism one |
| Diagrams | **Discharged** | Ingest ring is now a node in the container diagram with labelled edges (`never blocks`, `publisher task`); the direct `AS --> KA` edge is gone. Deployment diagram notes the ring on local SSD in the `adapter` pool |
| Failure handling | **Discharged** | Four new rows in §15: Kafka unavailable (now absorbed for ~3 minutes), order-event ring exhausted, broadcast ring exhausted, and adapter host loss with events in the ring |
| Rejected alternative | **Discharged** | §7.4a records why publishing to Kafka directly from the callback was rejected — the producer's internal buffer makes it appear to work until a broker is unavailable, at which point the send blocks the vendor's delivery thread for every account on the connection. Invisible in testing, catastrophic under exactly the conditions that cause it |

### New finding raised by this work

**`AR-9` — the `fsync` interval will be tuned as a throughput knob and silently widen the recovery window.** Rated High/Medium. The mitigation states it is a correctness parameter with a stated maximum, and — the part that matters — ties it to `HQ-6`: the ring's recovery window is only useful if the vendor's order-book replay reaches back at least as far. `HQ-6` was amended to ask for the replay window explicitly, not just whether re-sync exists. A ring that can lose 5 seconds against a vendor that replays only the last second is a silent data-loss path, and nothing before this pass would have surfaced it.

### Assessment

The design is materially stronger for the challenge. The ingest path is now the second most thoroughly specified component in the document after the sellable-quantity invariant, and both reached that state the same way: an outside question found a load-bearing mechanism described in one sentence.

Worth recording honestly — **three of the four substantive defects found in this HLD were found by the author's questions rather than by the review passes**: position and holdings depth, the node-pool gap, and this. The review method's diagram-consistency and coverage checks are mechanically sound but have proven weak at noticing when a component named in prose is simply absent from a diagram, and at judging whether a section's *length* is proportionate to its consequence.

---

**Review type (passes 1–4):** Third delta re-review. Pass 1: `CHANGES_REQUESTED`, 1 blocker + 7 majors, 8 required items. Pass 2: `APPROVED_WITH_CONDITIONS`, 8 discharged, 7 conditions raised. Pass 3: `APPROVED`, all 7 discharged. **Pass 4** re-examines position and holdings coverage specifically, following a direct challenge to whether those two services were integrated at the same depth as the order service.
**Review confidence:** High.

---

## Verdict

**Verdict:** APPROVED

The document is 781 lines with **5 diagrams**. Every item raised across four passes is discharged.

### Pass 4 — position and holdings depth

The challenge was fair and it found two things three prior passes missed. Both are now closed.

| # | Finding | Status | Evidence |
|---|---|---|---|
| P4-1 | **Neither the position engine nor the holdings service was assigned to a node pool.** §6.4 defined `general`, `order`, `stream` and `adapter`; two Phase 2 services belonged to none of them. Folding them into `general` would have been an assumption rather than a decision, and a wrong one — a request-serving tier scales on latency, a consuming tier scales on backlog | **Discharged** | New `consumer` node pool in §6.4, §14 and `tech-stack.md`, holding the projection, position engine and holdings service, **scaled on Kafka consumer lag rather than CPU**. The reasoning is stated: mixing the two signals averages away the one that matters. Noted that the pool exists from Phase 1 with the projection alone and grows into its name |
| P4-2 | **The position engine was one paragraph, with `BR-PS-05`'s reversal split undesigned and no fill-to-position sequence diagram** — while the order path had both a dedicated arithmetic treatment and a sequence diagram | **Discharged** | New §7.6.1 specifies all three trade-application cases as a table over signed quantity, with the reversal treated explicitly as two operations. New §7.6.2 adds the fifth diagram, fill → position → holdings, carrying two notes that name the design's easiest mistakes: double-decrementing sellable quantity at fill, and coupling the two consumers so one lagging stalls the other |

**Verified by execution, not by reading.** All seven trade-application cases were computed against the rule as written:

| Case | Net | Average | Realised |
|---|---|---|---|
| Open long | 100 | ₹500.00 | 0 |
| Increase long | 150 | ₹503.33 | 0 |
| Reduce long | 60 | ₹500.00 unchanged | +₹800 |
| **Reverse long → short** | −50 | **₹520.00** | +₹2,000 |
| Open short | −100 | ₹500.00 | 0 |
| **Reduce short at a lower price** | −60 | ₹500.00 unchanged | **+₹800** |
| Reverse short → long | 50 | ₹480.00 | +₹2,000 |

The sixth row is the one that matters: closing a short below its entry correctly yields a **gain**. The `sign(q)` factor in the realised-P&L formula is what produces that, and the document calls out its omission as the second common error — silent, because it only manifests as a sign flip on short positions, which a delivery-only Phase 2 would never surface.

**One error was found and corrected during this pass.** The worked example originally stated that a naive weighted average would yield ₹512. Executing the formula gives **₹560**. The document now carries the correct figure and adds the diagnostic that makes it obvious: ₹560 lies *outside the range of any price traded*, so an average price the position never saw is the tell that the formula has been misapplied. A wrong number in an example warning against wrong numbers would have been a poor place for one.

### Pass 4 — new findings

**None.** Checked specifically: the new `consumer` pool against §7.0's phase matrix (consistent — projection Phase 1, position and holdings Phase 2); §7.6.2's sellable-quantity note against §7.7's decrement-at-release rule (consistent, and the note exists to prevent the contradiction); and the five diagrams against the prose (consistent).

### Position and holdings — coverage summary

| Aspect | Position | Holdings |
|---|---|---|
| Component design | §7.6, §7.6.1 arithmetic, §7.6.2 sequence | §7.7 with a six-row mechanism table and `AR-8` |
| Diagrams | Container, deployment, fill sequence | Container, deployment, fill sequence |
| Data model & partitioning | §9, §10 — keyed and partitioned | §9, §10 |
| Node pool | `consumer`, Kafka-lag scaled | `consumer`, Kafka-lag scaled |
| Phase | 2 | 2 |
| End-of-day | Close-off and pre-open rebuild, §18.4 | Settlement, reconciliation, §18.4 |
| Requirements | `REQ-300`–`REQ-306`, all traced | `REQ-400`–`REQ-406`, all traced |

Both are now designed to the depth the order service is. Holdings carries the deeper treatment of the two, which is correct — the sellable-quantity invariant is the platform's only self-owned correctness guarantee on the money path.

### Pass 3 — condition discharge

| # | Condition | Status | Evidence |
|---|---|---|---|
| 1 | Sequence the two warm-up dependencies and bound them | **Discharged** | New §7.2.1. States they run **concurrently**, so cost is the slower not the sum; bounds each and the combined target at 15 s per shard; and — the part that matters — derives an operational consequence: pre-scaling must complete **15 minutes before the open**, with readiness gated on warm-up rather than process start. §14 updated to match, closing the loop the pass-2 finding opened |
| 2 | Quantify §19 | **Discharged** | Rewritten with derived figures: 143× peak-to-mean, ~0.7% order-tier utilisation outside the burst, 6-host licensed adapter floor, ~29.5 TB/month egress, ~12.6 TB provisioned storage. The lever is now sized — a 30-minute peak window instead of 6.25 hours cuts the dominant tier's provisioned hours ~92% — and correctly identifies that **warm-up time, not cost appetite, sets the floor on that lever**, tying §19 back to §7.2.1 |
| 3 | Deployment diagram; container diagram updated | **Discharged** | New §6.4 deployment topology showing four node pools with the licence-pinned adapter pool called out, region boundary, and the 90 s automated-failover database. Container diagram gains the read replica, the ops console, dead-letter routing and the warm-up-only edge to holdings — with a note explaining why four edges are dotted, which pre-empts the misreading that the order path calls out synchronously |
| 4 | API versioning strategy | **Discharged** | §8 distinguishes additive from breaking, specifies path versioning with a measured-to-zero cutover, and records the dependency worth recording: the overlap window is short *only* because the sole client is a browser app the platform can refresh, and must lengthen if a native client is ever added |
| 5 | Schema migration rollback | **Discharged** | New §18.5. Expand-contract only, three stages, with the key property stated: every step is reversible by deploying the previous application version because no step invalidates old code. Explicitly no `DOWN` migration on a live schema |
| 6 | On-call and runbook surface | **Discharged** | New §18.6. Runbook per end-of-day operation, and a distinction most designs miss — market-hours rotation targets order-path availability where the budget is minutes; out-of-hours targets the end-of-day chain where the budget is until next open. Notes that conflating them produces over-paging at night or under-response at 09:20 |
| 7 | Client heartbeat | **Discharged** | §13. 2 s heartbeat against the 5 s silence limit, giving two missed beats of margin. Carries server time so the client can detect its own clock skew rather than trusting a local clock for staleness arithmetic. Silence and quiet are now distinguishable, which the PRD required and pass 2 found unimplementable |
| — | **Organisational scaling** (stress test 6, unaddressed in passes 1 and 2) | **Discharged** | New §7.9a. Five ownership boundaries; `domain` and `events` assigned to a single owning team; and the seam correctly identified — `events` is the only crate three teams both depend on and change, so it is expand-contract from the first release rather than when the second team arrives |

### Pass 3 — new findings

**None.** The seven fixes introduced no new inconsistency. Specifically checked: §7.2.1's 15-minute pre-scale requirement against §14's scaling text (consistent, §14 updated); §19's warm-up-floor claim against §7.2.1's bound (consistent); the heartbeat interval against the delivery silence limit defined in the PRD (2 s against 5 s, two beats of margin); and §6.2's new dotted edges against the no-synchronous-external-call rule (consistent — the holdings edge is labelled warm-up-only).

### Stress-test pass — final state

All seven scenarios now addressed. Scenario 3 (data inconsistency) and scenario 6 (organisational scaling), open after pass 2, are closed by the §7.7 divergence handling with `AR-8` and by §7.9a respectively.

### Scoring — final

| Dimension | Pass 1 | Pass 2 | Pass 3 |
|---|---|---|---|
| Requirements & scope fidelity | 7 | 9 | 9 |
| Architecture & trade-off rigor | 6 | 9 | 9 |
| System design & boundaries | 8 | 8 | 9 |
| Data & state architecture | 7 | 8 | 8 |
| API design & contracts | 8 | 8 | 9 |
| Security, compliance & privacy | 9 | 9 | 9 |
| Reliability & disaster recovery | 5 | 9 | 9 |
| Performance & scalability | 7 | 8 | 9 |
| Observability & operability | 8 | 8 | 9 |
| **Overall** | **7.2** | **8.4** | **8.9** |

### Remaining open items — none are design defects

- `R-04` — no operator stop until Phase 3. A deliberate phasing decision; objection registered across three reviews and deferred to the author.
- `EB-01` — no dates. Blocks Stage 7, not Stage 5.
- `HQ-1` — licence host count. Now materially more consequential, since §19 quantifies the adapter tier as a fixed 6-host floor and `AR-1` makes it the hardest scaling ceiling.
- `HQ-2` — limit refresh throughput at 1M accounts, which determines whether the 30-second staleness bound in `REQ-102` is achievable.
- `HQ-3`–`HQ-6` — retention period, depository latency, observed burst shape, partner order-book re-sync cost.

`HQ-1` and `HQ-2` should be answered before Stage 8 commits code against assumptions they would invalidate.

---

## Superseded — pass 2 record retained below

**Pass 2 verdict:** APPROVED_WITH_CONDITIONS

All 8 required items are discharged, and the two findings that were arithmetic rather than opinion are now arithmetically correct — verified by computation, not by reading the prose. The blocker is resolved in the way the first review indicated was available, and the resolution is stated in the document rather than left inferable.

Conditions remaining are the five carried items the first review explicitly permitted into Stage 5 as inputs, plus one new minor introduced by the fixes. None blocks the LLD.

---

## Discharge Verification

Verified against the document, not the change summary.

| # | Required item | Status | Evidence |
|---|---|---|---|
| 1 | **Resolve the sellable-quantity blocker** | **Discharged** | §7.7 renamed and rewritten. The account-owning shard holds the sellable balance in the same single-owner local state as the dedup map, making the decrement a local memory operation — no network call, serialised by construction. A six-row table specifies source of truth, warm-up, the held-not-answered rule during warm-up, commit, restore and divergence handling. The rejected alternative is stated with its failure mode. The contradiction is gone: the write path's no-external-call claim (4 occurrences) and the decrement now describe the same mechanism |
| 2 | **Resolve the RTO/availability contradiction** | **Discharged, and now correct by computation** | §15 derives RTO from the target rather than stating it independently: 131.25 market hours/month, 99.95% → 3.9 min budget → **90-second RTO**, permitting 2 failovers/month within budget. Read path 99.9% → 7.9 min → 3-minute RTO, also 2 failovers. Verified arithmetically. The document also retracts its own earlier "unavoidable hard stop" framing and states that automated failover is a precondition of the target, with the fallback being to lower the target and record the acceptance |
| 3 | **Specify shard-rebalancing fencing** | **Discharged** | §7.2 adds epoch-fenced ownership leases: incoming owner cannot accept without the current epoch; outgoing owner drains then rejects; every intent-log write and vendor submission carries its epoch and stale-epoch writes are refused at the log. `AR-3` extended to cover planned rebalancing, not only unclean loss. The trade is stated explicitly — a brief refusal rather than a brief duplication |
| 4 | **Move per-account rate limiting off the stateless tier** | **Discharged** | §7.1 now states rate limiting is *not* enforced at the edge, gives the N-replica reasoning including that the limit is loosest during the open burst, and relocates it to the account-owning shard where the counter is local and exact. The edge retains only per-connection and per-IP controls, which genuinely do not need cross-replica agreement |
| 5 | **Add a dead-letter path** | **Discharged** | §12 adds a dead-letter topic per consumer group with bounded retry, and routes dead-lettered items into the risk-operations break queue (`REQ-605`) — reusing an existing destination rather than inventing one. Depth is alerted, and the document states a non-zero depth is an incident. The poison-message-freezes-a-partition failure mode is named |
| 6 | **Add a phase-to-component matrix** | **Discharged** | New §7.0. Fourteen components mapped across three phases, with a closing statement that Phase 1 is a deployable subset and an explicit list of what it comprises. Two useful details survive the mapping: rate limiting and the block check are noted as arriving with Phase 3 on components that otherwise ship in Phase 1, and the 64-partition decision is justified as avoiding a resize later |
| 7 | **Resolve `REQ-306` coverage** | **Discharged** | §7.6 declares it explicitly out of the design's scope with the reason (`EB-06` places brokerage computation outside the platform) and the justification for excluding it safely — it is a read-time decoration requiring no architectural change. Traceability re-pointed from `#23-open-questions` to `#76-position-engine`. Open Questions is no longer used as a coverage target |
| 8 | **Address the silent-ack-stream posture** | **Discharged, and it is the strongest addition in this revision** | New §15.1. Detection by age rather than count, with the reasoning stated. A three-tier posture table. Most importantly it *decides* — and defends — that the platform keeps accepting orders at every tier, on the ground that a customer whose exit is refused is strictly worse off than one whose exit is routed without confirmation. Recovery specified as order-book re-sync rather than waiting for deltas |

---

## Requirement Coverage / Traceability

Parts-aware check re-run across the index and all seven part files.

| Coverage class | Count | Change from first review |
|---|---|---|
| **Covered** | 47 | +5 |
| **Explicitly out of design scope, with reason** | 1 (`REQ-306`) | New class; previously miscounted as covered via Open Questions |
| **Not covered** | 0 | −1 |
| **Undesigned mechanism** | 0 | −1 (the blocker) |

**Verified mechanically:** 49 anchor references, **zero unresolved**; zero empty HLD cells; no requirement identifier added, removed or renumbered. Four cells re-pointed to reflect the design changes — `REQ-104` from the edge to the order service, `REQ-400`/`REQ-401` to the renamed §7.7, and `REQ-306` as above. Each re-point reflects a real relocation of the design, not a relabelling.

**Coverage integrity restored.** The first review's concern — that Open Questions was serving as a coverage target and Stage 9's gate would read it as covered — no longer applies.

---

## The Three Doors

| Door | First pass | Now | Reasoning |
|---|---|---|---|
| **Door 1 — Coverage** | Pass with concerns | **Pass** | Every requirement either designed or explicitly scoped out with a reason. No requirement traced to a non-design section |
| **Door 2 — Fidelity** | Pass with concerns | **Pass** | The phasing gap is closed by §7.0. The advisory affordability model, the fail-open/fail-closed asymmetry and the honest-staleness contract remain faithfully carried |
| **Door 3 — Readiness** | **Fail** | **Pass** | The one undesigned load-bearing mechanism is now designed to the level an LLD can implement without inventing architecture |

---

## Findings

### New — introduced by the fixes

**🟡 Minor — §7.7's shard-local balance introduces a second rebuild dependency on the same critical path, and the two are not sequenced.** §7.2 requires the dedup map to be rebuilt from the intent log before accepting; §7.7 requires the sellable balance to be loaded from holdings before accepting. Both gate acceptance for an account on ownership change, and both are described independently. The document does not say whether they proceed in parallel, or what the combined warm-up latency is — which matters because §14 pre-scales the order tier immediately before market open, so warm-up happens at the worst possible moment.
*Recommendation:* State that both complete before acceptance, whether they run concurrently, and give an expected warm-up bound. If warm-up is slow enough to matter at the open, pre-scaling must move earlier.

**⚪ Nit — `AR-8` is rated Likelihood: Low without stated reasoning**, unlike its neighbours. Divergence between a local working balance and a durable record is the kind of thing that is low-likelihood only if the reconciliation is actually exercised.

### Carried forward — permitted into Stage 5 as inputs by the first review

- **🟠 Cost analysis remains qualitative.** §19 still names the drivers without sizing them, despite §5 supplying the inputs. The peak-provisioning multiple in particular remains unquantified, so its value as a lever cannot be judged.
- **🟡 No deployment diagram**, despite four node pools with one licence-pinned.
- **🟡 No API versioning strategy** beyond a CI check that fails on a breaking change.
- **🟡 No schema-migration rollback story.**
- **🟡 No client heartbeat**, so a legitimately quiet market may read as a dead connection.
- **🟡 No on-call or runbook surface** for the five end-of-day operations.

### Resolved since the first review

Blocker (sellable quantity), and majors: RTO/availability, PostgreSQL "hard stop" framing, rebalance fencing, rate-limit placement, dead-letter path, phase mapping. Minors: `REQ-306` coverage, partition/shard relationship (§12 now states the multiple must be preserved and both counts changed together), position rebuild source and timing (§7.6 now states it is from the trade table and must complete before open).

---

## Stress-Test Pass — re-run

| # | Scenario | First pass | Now |
|---|---|---|---|
| 1 | Traffic spike | Handled | Handled |
| 2 | Dependency outage | Handled | Handled |
| 3 | Data inconsistency | Implicit but undocumented | **Improved.** `AR-8` and the §7.7 divergence row now name shard-versus-holdings divergence and route it to reconciliation. Position-versus-trade divergence between daily reconciliations remains undocumented |
| 4 | Mutation under network failure | Handled | Handled |
| 5 | Deployment failure | Partial | Partial — schema rollback still unaddressed |
| 6 | Organizational scaling | Not addressed | **Still not addressed.** The shared `domain` crate remains a coordination point on the hottest code with no ownership discussion |
| 7 | Silent ack stream (generated) | Not addressed | **Addressed and decided** — see §15.1. The posture is argued rather than asserted, which is what this scenario needed |

---

## Diagram–Text Consistency

| Diagram | Status |
|---|---|
| Context (§6.1) | Consistent |
| Container (§6.2) | **Two carried minors.** The projection's read-replica path is still not shown, and the risk-operations console still does not appear. Neither is newly introduced; both remain worth fixing before the frontend LLD reads this document |
| Place-order sequence (§6.3) | Consistent, and still the clearest artefact in the set |
| Deployment | Still missing |

Note: §7.0's phase matrix and §15.1's posture table are both new claims about system behaviour that no diagram expresses. Not a defect — but the container diagram now lags the prose by more than it did.

---

## Scoring

| Dimension | First pass | Now | Movement |
|---|---|---|---|
| Requirements & scope fidelity | 7 | 9 | Phase matrix and `REQ-306` resolution |
| Architecture & trade-off rigor | 6 | 9 | Blocker resolved; fencing specified |
| System design & boundaries | 8 | 8 | Unchanged |
| Data & state architecture | 7 | 8 | Dead-letter path; partition/shard invariant |
| API design & contracts | 8 | 8 | Versioning still open |
| Security, compliance & privacy | 9 | 9 | Unchanged; still the strongest dimension |
| Reliability & disaster recovery | 5 | 9 | RTO derived rather than asserted; §15.1 |
| Performance & scalability | 7 | 8 | Rate limiting relocated; costs still unquantified |
| Observability & operability | 8 | 8 | Rollback and on-call still thin |
| **Overall** | **7.2** | **8.4** | |

---

## Conditions

**None blocking Stage 5.** The following should be discharged during or before Stage 5, and are recorded so they are not lost:

1. Sequence the two warm-up dependencies in §7.7/§7.2 and bound the combined latency (new minor, above).
2. Quantify §19 — at minimum the peak-provisioning multiple, monthly egress and the adapter tier's fixed floor.
3. Add the deployment diagram, and bring the container diagram up to date with the read replica and the operator console.
4. State an API versioning strategy.
5. Address schema-migration rollback and the on-call surface.
6. Specify a server heartbeat below the delivery silence limit.
7. Address organizational scaling — ownership of the shared `domain` crate.

Carried from earlier stages and unresolved by design: `R-04` (no operator stop until Phase 3), `EB-01` (no dates, blocks Stage 7), `HQ-1` (licence host count, blocks capacity planning), `HQ-2` (limit refresh throughput, blocks `REQ-102`'s staleness bound).

**Verdict:** APPROVED_WITH_CONDITIONS
