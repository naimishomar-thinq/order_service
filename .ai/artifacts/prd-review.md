# PRD Review: Order, Position and Holding Platform for Retail Equity Broking

**Reviewer:** Stage 2 — `prd-reviewing`
**Review Date:** 2026-08-13
**PRD Version:** 1.0, iteration 3
**PRD Location:** `docs/specs/001-order-service/` — index plus 7 part files
**Declared scope:** `fullstack`
**Review type:** Delta re-review of iteration 17 — see Pass A immediately below — then the iteration 3 record.

---

## Pass A — iteration 17: cover and bracket orders corrected against vendor reality

**Verdict:** APPROVED_WITH_CONDITIONS

The second requirement change in this PRD driven by vendor reality rather than product preference, and the second correctly halted for authorisation rather than reinterpreted. The first was `EB-03` (no per-order reservation primitive exists); this is its exact analogue.

### What was wrong

Five acceptance criteria in `REQ-201` and `REQ-202` specified the platform releasing, amending and withdrawing individual protective legs. The routing partner does not permit any of it: the protective prices are mandatory fields **on the entry order**, the partner creates and manages the legs, and its exit and regenerate calls take only the parent order number — there is no leg identifier the platform could address.

Three further artefacts inherited the error: a performance NFR targeting *"protective leg released within 2 seconds of entry fill"*, a `protective_leg_armed` tracking event measuring *"latency from entry fill"*, and a guardrail built on that event. All measured an action the platform does not perform.

### Discharge

| Item | Status |
|---|---|
| `REQ-201` criteria | **Discharged** — rewritten around submitting the stop-loss price with the entry, deriving leg status from partner reports, and exiting the order as a unit. Change note records why |
| `REQ-202` criteria | **Discharged** — same, plus the one-cancels-the-other reframed as something the platform *reflects* rather than performs |
| Flow 2 and Flow 3 | **Discharged** — both narratives rewritten; the arm-on-fill steps are gone |
| `BR-AO-02`, `BR-AO-03`, `BR-AO-04` | **Discharged** — restated around placement-time prices and partner-enforced cancellation |
| Performance NFR | **Discharged** — replaced with a *reporting* latency of 5 s, which is what the platform actually owns |
| Tracking event and guardrail | **Discharged** — `protective_leg_armed` → `protective_leg_reported_working`; the guardrail now measures reporting, not arming |
| Feature-specific edge case | **Discharged** — the partial-fill scenario now states that the failure it guarded against cannot occur |

**Verified:** zero criteria still assert platform-side arming; 201 links resolve; no placeholders; all 48 requirement identifiers unchanged, so the traceability matrix is unaffected.

### Assessment

**The correction reduces customer risk, which is worth stating because requirement changes usually do the opposite.** The previous design had a real window — a filled entry with no protective leg yet armed — that `REQ-201` tried to bound at 2 seconds and `BR-AO-04` tried to make visible. That window does not exist under the vendor's model: the leg is created when the order is accepted. An unbuildable requirement was concealing a risk that the buildable one eliminates.

**Both vendor-driven requirement changes were found the same way** — by checking the design against the vendor specification rather than against itself. That check found the absent reservation primitive at Stage 3 and this at Stage 5a. It is now a standing item in the Stage 5a instructions, and on this evidence it should be standing at every stage that touches a vendor assumption.

### Condition

1. `REQ-205` is titled *"Re-arm a failed protective leg"* and remains a Could-Have. Its criteria are compatible with the new model — the partner's regenerate calls do exactly this — but the title's word *re-arm* echoes the removed model. Cosmetic, non-blocking, worth aligning when Phase 3 is planned.

---

## Iteration 3 record

**Review type:** Delta re-review of iteration 3, which replaced the funds-reservation model across all eight files following the Stage 3 investigation of `EB-03`, and adopted the 3 ms write-path budget as binding. Iterations 0–2 findings that were closed remain closed and are not re-derived.

---

## Verdict

**Verdict:** APPROVED_WITH_CONDITIONS

**Status:** APPROVE WITH CHANGES

The reservation model is genuinely gone rather than renamed — verified by targeted adversarial checks rather than by reading the change summary. One survivor was found, in the Executive Summary, and it is the single worst place in the document for it to be. That is the only condition.

**Iteration ledger:** iteration 0 — 2 Critical, 8 Major, 3 Minor. Iteration 1 — 6 discharged, 1 Major and 1 Minor introduced. Iteration 2 — both discharged, none introduced. Iteration 3 — model replacement across 8 files, 1 Critical introduced. Link integrity across all four: 194 → 201 → 204 → 201, zero broken at every point.

---

## Summary

Iteration 3 is the largest change the document has undergone and the one most likely to have left debris. It did not. Every acceptance criterion that formerly mandated reserving funds is gone, no criterion anywhere still uses "reserve" as a live verb, both superseded latency figures survive only inside sentences explaining their own replacement, and all 201 cross-references still resolve.

The replacement model is also better specified than the one it replaced, because it was forced to be honest about its own costs. `BR-PT-04`'s distinction between failing closed on eligibility and failing open on affordability is the strongest single rule in the document: it is a genuine engineering judgement with its reasoning stated, rather than a policy asserted. `R-11` and `R-12` name what the model costs instead of presenting it as a clean win, and `R-12` carries a numeric threshold at which the check must be reconsidered — which converts a design opinion into a falsifiable claim.

---

## Findings

### Critical

- [ ] **`product-requirements.md`, Executive Summary — the old model survives in the most-read sentence of the document.** The summary still states that success means *"money set aside for an order is always released when the order dies"*. Nothing is set aside any more, and nothing is released; the platform holds no money at any point, which `REQ-101`, `REQ-102`, `BR-PT-01` and the Flow 1 postcondition all now say explicitly. The Executive Summary is the one section written to be read alone by people who will not read the rest, so a stale claim here propagates further than a stale claim anywhere else in the set — and it directly contradicts four sections that were corrected. → **Recommendation:** Replace the clause with the guarantee the new model actually offers: that the buying power a customer is shown is either current or labelled with its age, and that an order is never presented as affordable when the platform cannot know that it is.

### Verified Clean (checks run, nothing found)

| Check | Method | Result |
|---|---|---|
| No acceptance criterion still mandates reserving | Grepped every `SHALL` line across all 8 files for reserve/reservation | Clean — zero hits |
| No surviving claim that the platform holds or releases funds | Grepped for holds/sets aside/releases-funds phrasings, excluding explicit negations | One hit, the Critical above; nothing else |
| Superseded latency figures do not survive as live targets | Grepped for 500 ms and 150 ms | Four hits, all inside sentences explaining that those figures were replaced — correct |
| The authority model is stated, not assumed | Counted authority references per file | Present in 7 of 8; absent only from Realtime Updates, which correctly has no affordability concern |
| Cross-file link integrity | All internal links and anchors resolved against actual heading sets | 201 checked, zero broken |
| No placeholders introduced | Scanned all 8 files | Clean |
| Requirement identifiers unchanged | Compared against `traceability.md` | 48 requirements, none added, removed or renumbered — traceability matrix unaffected |

### Observations (not defects)

- **`REQ-101` and `REQ-102` kept their identifiers while changing meaning substantially.** Defensible — they occupy the same slot in the pre-trade sequence and the traceability matrix stays stable — but anyone holding an earlier copy of this PRD will find the same identifier now means something different. The iteration-3 change notes on both requirements make this discoverable, which is why it is an observation rather than a finding.
- **The advisory model is strictly safer in one respect than the model it replaced**, and the document says so where it matters: with nothing held, nothing can leak. The old model's worst failure — a silent orphaned reservation reducing buying power with no visible cause — is now structurally impossible rather than merely guarded against. The Problem Statement was updated to reflect this rather than left describing a hazard that no longer exists.
- **`R-12`'s 1% divergence threshold is the most useful number added in this iteration.** It gives the affordability check a condition under which it must be abandoned, which is unusual discipline: most advisory checks are defended indefinitely once built.

---

## Carried Forward, Unchanged

- **Critical — `R-04`, no operator stop in Phases 1 and 2.** Objection registered at iteration 0, deferred to the author's deliberate phasing decision. The manual intervention procedure named in its mitigation is still unowned.
- **Major — `EB-01`, no dates on any phase.** Blocks Stage 7, not Stage 3.
- **Major — performance envelope largely provisional.** Partially improved: the two most important figures on the write path are now normative rather than proposed, because iteration 3 adopted the reference architecture's budget instead of guessing. The peak-load and concurrency figures remain unconfirmed.
- **Minor — stakeholder sign-off column, holdings wording alignment, competitive analysis assertion.** Unaddressed by choice.

---

## Split-File Consistency (re-run — all 8 files touched)

| Check | Result |
|---|---|
| Every file the index requires exists | Pass — 7 declared, 7 on disk |
| Breadcrumb first line in every feature file | Pass |
| Index links every feature file | Pass |
| No feature's content split across two files | Pass — no content moved between files |
| No fact restated in two files | Pass. `BR-OL-02` still references `BR-PT-01` rather than restating it — and iteration 3 proved the value of that: the rule was rewritten in one place, and had it been duplicated, one copy would now be wrong. The file says exactly this |
| No clarification markers in any file | Pass |
| Gates run across all files as one PRD | Pass |
| Output reporting listed every file produced | Pass |

---

## Recommendation

Approve with one condition. The model replacement was executed cleanly and the residual risks are named honestly rather than minimised. The single defect is one clause in one sentence, but it is in the section most likely to be read in isolation and it contradicts four sections that were corrected.

**One condition to discharge before Stage 3:**

1. Correct the Executive Summary's claim about money being set aside and released. — **DISCHARGED in iteration 4.** Verified: the clause now states that buying power is never presented as more certain than it is, and adds an explicit statement that the platform holds none of the customer's money at any point. The grep that found the defect returns clean.

**Unchanged, carried into Stage 3 as inputs:**

2. `R-04` — the Phase 3 kill switch. The author's deliberate decision.
3. `R-11` and `R-12` — the residual exposures of the advisory model. Not defects; Stage 3 should design so that `R-12`'s divergence rate is actually measurable in production, since the requirement depends on it.

`EB-01` blocks Stage 7, not Stage 3. `EB-03` and `R-10` are closed.
