# Legal Review Request — Redpanda Business Source Licence

**From:** Order platform engineering
**To:** Legal / Compliance
**Date:** 2026-08-14
**Decision needed by:** Before implementation begins

---

## The question

May we use **Redpanda** (self-hosted, Community Edition) as the event streaming layer in the order platform, given that its core is distributed under the **Business Source License (BSL)** rather than a conventional open-source licence such as Apache 2.0?

---

## What Redpanda is, and what we would use it for

Redpanda is an event streaming system — the component that carries order events between the platform's internal services. It is API-compatible with Apache Kafka, which is the widely-used alternative under Apache 2.0.

We would run it **on our own infrastructure, inside India**, as an internal component. It would not be offered to customers, resold, or exposed outside the firm.

---

## Why we are asking rather than just proceeding

The Business Source Licence is a **source-available** licence, not an open-source one. Its characteristic restriction is on offering the software *as a service to third parties*; ordinary internal production use is typically permitted, and each version converts to Apache 2.0 after a set period.

We believe our use is squarely within the permitted scope, because we are an end user running it internally rather than offering it to anyone. But we are a SEBI-regulated broking business, and we would rather have that confirmed by legal than assumed by engineering.

**The specific points we would like checked:**

1. Does our internal, self-hosted use fall within the BSL's permitted use, given that we do not offer the software or any service built directly on it to third parties?
2. Does operating a customer-facing trading platform that *internally* uses Redpanda constitute "offering a service" under the licence's definition?
3. Are there notice, attribution or record-keeping obligations we should meet?
4. Does the licence raise any issue with our regulatory obligations — for example around auditability of the systems processing order records?

---

## What happens under each answer

| Outcome | Consequence |
|---|---|
| **Permitted** | We proceed as designed. No change |
| **Not permitted, or too uncertain to accept** | We revert to **Apache Kafka**, which is Apache 2.0 and raises none of these questions |

**The cost of reverting is low, and that is deliberate.** Redpanda is Kafka-API compatible, so our client code, our message schemas and every partitioning and consumer decision in the design are unchanged either way. Switching is a deployment change, not a rewrite. We chose Redpanda for operational simplicity — a single binary rather than a JVM plus a separate coordination cluster — not for any capability Kafka lacks.

So a negative answer costs us some operational convenience and nothing else. **Please do not feel obliged to stretch to a yes.**

---

## Timing

This does not block design work, which is complete. It blocks committing operational tooling, runbooks and deployment automation to Redpanda specifically. An answer before implementation starts avoids doing that work twice.
