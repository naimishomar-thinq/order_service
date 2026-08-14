# Frontend Low-Level Design — Order, Position and Holding Platform

**Stage:** 5b — Low-Level Design (Frontend)
**Sources:** `.ai/artifacts/hld.md` §13 and §8, `.ai/artifacts/lld-backend.md` §4 and §13b, `docs/specs/001-order-service/`
**Date:** 2026-08-14

---

## 1. Executive Summary

Two React applications sharing one design system and one generated API client: a **customer trading app** and an **internal risk-operations console**. Both are client-rendered single-page apps served as a static shell from a CDN, because every meaningful view is authenticated and per-account — server rendering would cache nothing while adding a tier.

**The design's organising principle is not speed of rendering but honesty of state.** A trading client that shows a stale number confidently is worse than one that shows nothing, and three requirements make that a hard constraint rather than a preference:

- **No optimistic UI for order state** (`hld.md` §13). An order appears only in a state the server has confirmed. An optimistically-rendered order is indistinguishable to a customer from an accepted one, which is the exact failure `REQ-001`'s exactly-once model exists to prevent.
- **Liveness is a claim the client must earn continuously** (`REQ-501`). Live-versus-not-live is conveyed by text and icon, never colour alone, and the client marks itself stale from its own timer rather than waiting to be told.
- **Every derived figure carries its own age.** Positions, holdings and limits each render a `current_as_of`, and withhold the derived value entirely when its input is stale rather than showing the last known one.

**Stack:** React 18, TypeScript strict, Vite, TanStack Query for REST, a purpose-built normalised store for stream state, `openapi-typescript` client generated from the backend's `utoipa` spec, CSS Modules over design tokens, Vitest + Testing Library + Playwright.

### Assumptions

- **A-F1** — Session and second-factor are handled by the external identity service; the client holds no credentials of its own and receives a session cookie. Token storage is therefore not a client concern, which removes the usual `localStorage`-versus-memory debate entirely.
- **A-F2** — `REQ-306` (position charges estimate) is **explicitly out of the design's scope** per `hld.md` §7.6: it depends on brokerage data the platform does not own. No component is designed for it, and it is not traced.
- **A-F3** — Desktop-first for the ops console, mobile-first for the customer app. The customer app's primary device is a phone; the console is a back-office desktop tool used on a multi-monitor desk.

---

## 2. Functional Requirements

| Requirement | Frontend responsibility |
|---|---|
| `REQ-005` (client half) | Order book and trade book views, with honest unavailable and not-live states |
| `REQ-007` | Repeat an earlier order — pre-fill a new ticket, re-run every validation |
| `REQ-107` | Shortfall prompt with the exact amount and a route to add funds |
| `REQ-203` | Linked order presented as one order with per-leg status; unprotected shown without scrolling |
| `REQ-204` | Queued after-market orders grouped separately, with release outcome notification |
| `REQ-406` | Portfolio value over a customer-selected period |
| `REQ-500`–`REQ-503` | Live delivery consumption, staleness labelling, periodic-refresh fallback, gapless resume |
| `REQ-504` | Order outcome notifications, grouped, never authoritative over the order record |
| `REQ-505` | Connection diagnostics — why not live, and when the next attempt is |
| `REQ-606` | Operator-configurable alert rules with acknowledgement |

**Implicit requirements** the input did not state but the domain demands: an order ticket that validates as the customer types; empty states distinguishable from failed loads; a confirmation step before any irreversible action; and Indian number formatting (lakh/crore grouping) from day one, because it is how the customer reads money.

---

## 2a. Phase Mapping

`hld.md` §7.0 phases the platform and the backend LLD splits along the same line. **This document designs all three phases**, and states here which components belong to which — otherwise an implementer reading it alone would build the whole thing for Phase 1.

| Component | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| Design system, formatting, generated API client | ✅ | | |
| `packages/stream` — client, store, liveness machine | ✅ | | |
| `liveness` — banner, diagnostics, fallback (`REQ-501`, `REQ-502`, `REQ-505`) | ✅ | | |
| `order-book` — list, row, detail drawer (`REQ-005`) | ✅ | | |
| `order-entry` — ticket, validation, confirm | ✅ | | |
| Requirement preview (`REQ-106`) | | ✅ | |
| Shortfall route (`REQ-107`) | | | Could-Have, unscheduled |
| Repeat an order (`REQ-007`) | | | Could-Have, unscheduled |
| `notifications` (`REQ-504`) | | ✅ | |
| `positions` — table, P&L cells, exit, convert | | ✅ | |
| `holdings` — table, sellable reason, purchases | | ✅ | |
| Portfolio performance (`REQ-406`) | | | Could-Have, unscheduled |
| Linked-order presentation (`REQ-203`), queued orders (`REQ-204`) | | | ✅ |
| Ops console — flow, block, square-off, breaks, alerts | | | ✅ |

**Phase 1 is the customer trading app with orders only** — no positions, no holdings, no console. The snapshot frame's `positions` and `holdings` arrays are empty until Phase 2, which the stream client must tolerate rather than treat as a load failure.

## 3. Non-Functional Requirements

| Property | Target | Source |
|---|---|---|
| Order status visible on screen | 1 s p99 from server record | `hld.md` §4 |
| Stale detection | Within the 5 s delivery silence limit | `REQ-501` |
| Heartbeat | 2 s, giving two missed beats of margin | `hld.md` §13 |
| Accessibility | **WCAG 2.2 AA**, hard requirement | Regulated financial services |
| Browser support | Evergreen Chrome, Safari, Firefox, Edge; iOS Safari 16+ | Retail Indian market |
| Initial shell | Under 200 KB gzipped, route-split beyond that | `[PROPOSED: pending eng confirmation]` |
| Order book render | 500 rows without virtualisation jank | Active-trader day volume |

---

## 4. Architecture Decisions

| Axis | Chosen | Rejected | Why |
|---|---|---|---|
| Architecture pattern | **Feature-based modular**, `src/features/<feature>/` | Clean/hexagonal | The domain arithmetic — position averaging, money maths — lives on the server by design. The client has view logic, not domain logic, so a domain layer would be an empty ceremony |
| Rendering | **CSR, static shell on CDN** | SSR, SSG, ISR | Every view is authenticated and per-account, so SSR caches nothing and adds a rendering tier. The shell caches perfectly; the data never does |
| Component pattern | **Container/presentational**, plus compound components for the order ticket | Everything presentational with hooks only | The order ticket has genuinely coupled sub-parts (side, product, type, price) whose validity depends on each other; compound composition with shared context beats prop-drilling six fields |
| Server state | **TanStack Query** for REST | Redux Toolkit Query, hand-rolled | Query's staleness model maps directly onto `current_as_of`; RTK Query would drag a global store in for data that is not global |
| Stream state | **Purpose-built normalised store** | Zustand, Redux, Query cache | This is the one place a library is rejected in favour of custom code, and it earns it: the liveness and gapless-resume contract (`REQ-501`, `REQ-503`) is domain logic, not caching. A generic store would need the same logic bolted on top, with a second source of truth for the same entities |
| Global client state | **React Context**, two providers: session, connection status | Redux, Zustand | Two slices, both read-mostly. A store would be heavier than the problem |
| Form state | **React Hook Form** + Zod | `useState` chain | The order ticket has conditional validity (trigger price required only for stop-loss types) and cross-field rules; a `useState` chain would reimplement resolver logic badly |
| Styling | **CSS Modules + design tokens** | Tailwind, CSS-in-JS | Two apps share a design system; CSS Modules keep component isolation without a runtime, and tokens give the console and customer app a shared vocabulary with different densities |
| API client | **Generated from OpenAPI** | Hand-written types | `hld.md` §8 makes the spec a Stage 8 gate. Generating means a backend contract change **breaks the build** rather than production |

---

## 5. Component Hierarchy

```mermaid
graph TD
    App["App — Container<br/>session · connection providers"]
    App --> Shell["AppShell — Presentational<br/>nav · LivenessBanner"]
    Shell --> LB["LivenessBanner — Container<br/>REQ-501, REQ-505"]
    Shell --> Routes

    Routes --> TradePage["TradePage — Container"]
    TradePage --> Ticket["OrderTicket — Container (compound)"]
    Ticket --> SideSel["SideSelector — Presentational"]
    Ticket --> ProdSel["ProductSelector — Presentational"]
    Ticket --> TypeSel["OrderTypeSelector — Presentational"]
    Ticket --> PriceIn["PriceInput — Presentational<br/>tick-size aware"]
    Ticket --> QtyIn["QuantityInput — Presentational<br/>lot-size aware"]
    Ticket --> Req["RequirementPreview — Container<br/>REQ-106"]
    Ticket --> Confirm["ConfirmDialog — Presentational"]

    Routes --> BookPage["OrderBookPage — Container<br/>REQ-005"]
    BookPage --> OrderList["OrderList — Presentational"]
    OrderList --> OrderRow["OrderRow — Presentational"]
    OrderList --> LinkedRow["LinkedOrderRow — Presentational<br/>REQ-203"]
    LinkedRow --> LegStatus["LegStatusBadge — Presentational"]
    BookPage --> AmoGroup["QueuedOrderGroup — Presentational<br/>REQ-204"]
    BookPage --> OrderDetail["OrderDetailDrawer — Container<br/>history, REQ-004"]

    Routes --> PosPage["PositionsPage — Container"]
    PosPage --> PosTable["PositionTable — Presentational"]
    PosTable --> PnlCell["PnlCell — Presentational<br/>withholds when stale"]

    Routes --> HoldPage["HoldingsPage — Container"]
    HoldPage --> HoldTable["HoldingsTable — Presentational"]
    HoldTable --> SellableCell["SellableCell — Presentational<br/>REQ-401 reason"]
    HoldPage --> PerfChart["PortfolioPerformance — Container<br/>REQ-406"]

    OpsApp["OpsApp — Container"] --> FlowPage["FlowMonitorPage — Container<br/>REQ-600"]
    OpsApp --> BreakQueue["BreakQueuePage — Container<br/>REQ-605"]
    OpsApp --> AlertRules["AlertRulesPage — Container<br/>REQ-606"]
    FlowPage --> BlockDialog["BlockAccountDialog — Container<br/>REQ-601, confirmed flag"]
    FlowPage --> SquareOff["SquareOffDialog — Container<br/>REQ-602"]
```

---

## 6. Folder Structure

```
apps/
  trading/                     customer app entry, routes, providers
  ops/                         risk-operations console entry
packages/
  design-system/               tokens, primitives, shared to both apps
    tokens/                    colour, spacing, type, density scales
    primitives/                Button, Input, Table, Dialog, Badge
  api-client/                  GENERATED from the backend OpenAPI spec — never hand-edited
  stream/                      WebSocket client, normalised store, liveness machine
  formatting/                  Indian money/number/date formatting, one implementation
src/features/
  order-entry/                 ticket, validation, confirm, repeat (REQ-007)
    components/ hooks/ schema.ts types.ts
  order-book/                  book, trade book, detail drawer, linked rows (REQ-005, REQ-203, REQ-204)
  positions/                   position table, P&L cells, exit and convert
  holdings/                    holdings table, sellable reason, performance (REQ-406)
  liveness/                    banner, diagnostics, fallback controller (REQ-501, REQ-502, REQ-505)
  notifications/               outcome notifications, grouping (REQ-504)
  ops-flow/ ops-breaks/ ops-alerts/   console features
```

**`packages/formatting` exists as a package rather than a util file** because money formatting is a correctness concern here, not a cosmetic one: lakh/crore grouping and paisa-to-rupee conversion must have exactly one implementation, and a second one in the console would eventually disagree with the first.

---

## 7. Component Specifications

### `OrderTicket` — Container, compound

| Aspect | Detail |
|---|---|
| Purpose | Compose a valid order and submit it exactly once |
| Props | `instrumentId: InstrumentId`, `initialValues?: Partial<TicketValues>` (used by `REQ-007` repeat) |
| State owned | Form state via React Hook Form; `clientRef` generated **once on mount**, never per submit |
| Emits | `onAccepted(order: OrderView)` |
| Composition | Context provides instrument reference, session limits and the resolved validation schema to children |

**The `clientRef` lifetime is the single most important detail in this component.** It is generated once when the ticket opens and reused across every submit attempt from that ticket, including retries after a network failure. Regenerating it per attempt would defeat `BR-OL-01` entirely — the server would see two distinct references and place two orders. It resets only when the ticket is cleared or a submission is accepted.

### `LivenessBanner` — Container

| Aspect | Detail |
|---|---|
| Purpose | Render the live / not-live claim, and the diagnostics behind it (`REQ-501`, `REQ-505`) |
| Props | none — reads `ConnectionContext` |
| Behaviour | Three states: `live`, `degraded` (falling back to polling), `disconnected`. Each conveys state by **icon plus text**, never colour alone |
| Announces | `aria-live="polite"` on transition into degraded or disconnected; `assertive` is deliberately not used — it would interrupt a screen-reader user mid-order |

### `LinkedOrderRow` — Presentational (`REQ-203`)

Renders a cover or bracket order as **one row with its legs beneath it**. An unprotected leg is shown on the row itself — no scrolling, no detail drawer — and the row is **pinned above the default most-recent-first ordering**, which is `REQ-203`'s stated exception to `REQ-005` and the only such exception in the product.

### `PnlCell` and `SellableCell` — Presentational

Both encode the same discipline: **render the derived figure only when its input is fresh**. `PnlCell` calls `usePriceStaleness` — the **price** limit, not the delivery-silence one — and shows an em dash with a tooltip naming the age when the traded price is too old. `SellableCell` shows the sellable quantity and, when it differs from the total, the reason from `not_sellable_reason` rather than leaving the customer to infer it.

### `BlockAccountDialog` — Container (`REQ-601`)

Requires a typed reason before the confirm button enables. On response it branches on `confirmed`, not on HTTP status: `confirmed: false` renders a **warning** state saying the block was recorded but is not in force and trading may still be possible — never a success toast.

---

## 8. Type Definitions

```ts
// Branded primitives — a Price and a Quantity are both numbers to the compiler otherwise.
type Paisa = number & { readonly __brand: 'Paisa' };
type Qty   = number & { readonly __brand: 'Qty' };
type ClientRef = string & { readonly __brand: 'ClientRef' };

export type OrderState =
  | 'Submitted' | 'PendingAck' | 'Open' | 'TriggerPending'
  | 'PartiallyFilled' | 'Filled' | 'Cancelled' | 'Rejected' | 'Expired';

// Discriminated union rather than boolean flags — a view cannot be both loading and errored.
export type ViewState<T> =
  | { kind: 'loading' }
  | { kind: 'empty' }
  | { kind: 'ready'; data: T; currentAsOf: Date }
  | { kind: 'stale'; data: T; currentAsOf: Date }      // shown, but labelled
  | { kind: 'unavailable'; reason: string };            // NOT the same as empty

export type Liveness =
  | { kind: 'live'; lastBeatAt: Date }
  | { kind: 'degraded'; since: Date; pollIntervalMs: number; nextAttemptAt: Date }
  | { kind: 'disconnected'; since: Date; nextAttemptAt: Date; cause: 'network' | 'platform' | 'session' };

export interface OrderVM {                 // view model, mapped at the API boundary
  orderId: string;
  clientRef: ClientRef;
  state: OrderState;
  quantity: Qty;
  filledQuantity: Qty;
  avgTradedPrice: Paisa | null;
  rejectReason: string | null;             // sanitised server-side; rendered as text, never HTML
  rejectSource: 'ORA' | 'SAF' | 'YEL' | 'RED' | 'PRE-RED' | 'EXCH' | null;
  legs?: LegVM[];                          // present only for linked orders
  currentAsOf: Date;
}

export interface LegVM { kind: 'entry' | 'stopLoss' | 'target'; state: OrderState; working: boolean; }
```

**`ViewState` separates `empty` from `unavailable` deliberately.** "You placed no orders today" and "we could not load your orders" are different facts, and `REQ-005` requires the customer be able to tell them apart. A single `data: T[]` with an implicit empty array cannot express that.

---

## 9. State Management

| Slice | Classification | Owner | Mutated by | Re-renders |
|---|---|---|---|---|
| Session and capabilities | Global client | `SessionContext` | Login, expiry | App shell, route guards |
| Connection liveness | Global client | `ConnectionContext` | Stream events, heartbeat timer | `LivenessBanner`, every stale-aware cell |
| Orders, positions, holdings | **Stream store** | `packages/stream` normalised store | Full snapshot on connect, then deltas | Subscribing views only |
| Instrument reference + version | Server state | TanStack Query, long `staleTime` | Session start, push invalidation | Order ticket |
| Limits | Server state | TanStack Query, short `staleTime` | Poll and push | Requirement preview |
| Order ticket form | Form | React Hook Form | User input | Ticket only |
| Portfolio performance series | Server state | TanStack Query | Range change | `PortfolioPerformance` |
| Alert rules (console) | Server state | TanStack Query | Operator edit | `AlertRulesPage` |

**Server data is never copied into the stream store or into context.** The stream store holds only entities the server pushes; anything fetched stays in Query. Where both exist for one entity — an order fetched on load and then updated by stream — **the stream store is authoritative once connected**, and the Query result seeds it rather than living alongside it.

---

## 10. Custom Hooks

| Hook | Purpose | Returns |
|---|---|---|
| `useLiveOrders()` | Subscribe to the stream store's order slice | `ViewState<OrderVM[]>` |
| `useLiveness()` | Connection state plus diagnostics (`REQ-505`) | `Liveness` |
| `useOrderTicket(instrumentId)` | Form, resolved schema, stable `clientRef`, submit | `{ form, submit, state }` |
| `useInstrumentRef()` | Reference data plus `datasetVersion` for echo | `{ ref, datasetVersion }` |
| `usePriceStaleness(priceAsOf)` | Whether a **price-derived** figure may be rendered — P&L, current value | `boolean` |
| `useDeliverySilence()` | Whether the **connection** has gone silent, driving the liveness banner | `boolean` |
| `useOutcomeNotifications()` | Grouped terminal-state notifications (`REQ-504`) | `Notification[]` |
| `useCapability(cap)` | Operator capability gate | `boolean` |

**There are two staleness limits, not one, and they are deliberately separate hooks.** `hld.md` §11 defines the **price staleness limit** (how old a traded price may be before a derived figure is withheld) and the **delivery silence limit** (how long a connection may be silent before the view stops calling itself live). They currently share a value of 5 seconds, but that is a coincidence of their independent derivations — the HLD states explicitly that they tune independently.

A single `useStaleness(asOf, limitMs)` hook would have been the obvious factoring and would have been wrong: every call site would then choose which constant to pass, and the first one to pass the wrong constant would produce a bug visible only as a figure withheld slightly too eagerly or too late. Two hooks, each closing over its own limit, make that mistake unavailable.

Each hook is the **single implementation** of its own rule; no component re-derives either comparison, which is how two views come to disagree about whether the same number is current.

---

## 11. API Contracts Consumed

Conforms to `lld-backend.md` §4 and §13b; no endpoint is proposed here that the backend has not defined.

| Method | Path | Client use | Status handling |
|---|---|---|---|
| POST | `/v1/orders` | Submit; body carries `clientRef` and `instrumentRefVersion` | **200 with `deduplicated: true` is success, not a duplicate error**; 409 `REFERENCE_DATA_STALE` triggers a silent refetch and re-prompt; 422 maps to inline field errors |
| PATCH/DELETE | `/v1/orders/{id}` | Amend, withdraw | 409 `ORDER_NOT_YET_ACKNOWLEDGED` disables the control with an explanation rather than showing a failure |
| GET | `/v1/orders`, `/v1/trades` | Initial load and `REQ-502` fallback poll | 5xx → `unavailable`, never an empty list |
| GET | `/v1/orders/{id}/history` | Detail drawer | — |
| GET | `/v1/limits` | Requirement preview; renders `obtainedAt` and `stale` | — |
| GET | `/v1/instruments` | Reference plus `datasetVersion` | — |
| GET | `/v1/positions` | Position table | 5xx → `unavailable` |
| GET | `/v1/positions/{position_id}/trades` | Contributing trades, `REQ-303` | 404 → `unavailable` |
| POST | `/v1/positions/{position_id}/exit` | Confirmed exit | 422 mapped to the dialog; 409 `POSITION_ALREADY_FLAT` closes the dialog with an explanation |
| POST | `/v1/positions/{position_id}/convert` | Product conversion, `REQ-304` | 422 `CONVERSION_WINDOW_CLOSED` states the window; 422 shortfall shows the amount |
| GET | `/v1/holdings` | Holdings table | 5xx → `unavailable` |
| GET | `/v1/holdings/{isin}/purchases` | Cost-basis detail, `REQ-404` | 404 → `unavailable` |
| WS | `/v1/stream` | Snapshot then deltas — conforms to backend §4.1 | See stream handling below |

### Stream frame handling — conforms to `lld-backend.md` §4.1

| Frame | Client behaviour |
|---|---|
| `Snapshot` | Replace store contents wholesale; record `snapshot_id` and `server_time`. Never merged with existing state (`BR-RT-04`) |
| `Delta` | Applied only if its `snapshot_id` matches the current snapshot — a delta from a superseded connection is discarded, not applied to a newer baseline. **`stream_seq` is checked for a gap** (transport loss ⇒ force a resume); the entity's *own* version inside `payload` is checked for staleness. The two are different concerns and the client must not conflate them |
| `Heartbeat` | Resets the silence timer and **updates the client's server-time offset**. All staleness arithmetic uses this, never `Date.now()` |
| `Closing` | Classifies the cause before the socket closes, so the banner can explain rather than infer |

| Close code | `Liveness.cause` | Client action |
|---|---|---|
| 1000 after `Closing{SessionExpired}` | `session` | Stop retrying; prompt re-authentication |
| 1001 after `Closing{ServerShutdown}` | `platform` | Reconnect with backoff |
| 1008 after `Closing{ConnectionLimitExceeded}` | `platform` | **Do not retry in this tab**; explain the per-account limit |
| 1006, no `Closing` frame | `network` | Reconnect with backoff |

### Operator console endpoints

Enumerated rather than wildcarded, so the console's contract is checkable. Every one is gated on an operator capability; a missing capability **hides** the control rather than disabling it, so an operator is not shown an action they cannot take.

| Method | Path | Capability | Client use | Status handling |
|---|---|---|---|---|
| GET | `/v1/ops/flow` | `view` | Live cross-account flow, `REQ-600` | 5xx → `unavailable` |
| POST | `/v1/ops/accounts/{account_id}/block` | `block` | Block, reason mandatory, `REQ-601` | **200 with `confirmed: false` renders a warning, not success** |
| DELETE | `/v1/ops/accounts/{account_id}/block` | `block` | Unblock, reason mandatory | As above |
| POST | `/v1/ops/square-off` | `square_off` | Forced square-off, `REQ-602` | 207 `PARTIAL_SQUARE_OFF` lists per-position outcomes |
| PUT | `/v1/ops/accounts/{account_id}/limits` | `limit_change` | Limit administration, `REQ-603` | 403 `CAPABILITY_REQUIRED` hides the form |
| GET | `/v1/ops/breaks` | `view` | Break queue, `REQ-605` | 5xx → `unavailable` |
| GET | `/v1/ops/audit` | `view` | Operator action audit, `REQ-604` | 5xx → `unavailable` |

---

## 12. Data Flow

```mermaid
sequenceDiagram
    participant U as Customer
    participant T as OrderTicket
    participant Q as TanStack Query
    participant A as API
    participant S as Stream store
    U->>T: fills ticket
    T->>T: validate against cached instrument ref
    U->>T: submit
    T->>A: POST /v1/orders {clientRef, instrumentRefVersion}
    A-->>T: 200 OrderAccepted
    T->>T: show "accepted" — NOT "open"
    Note over T,S: No optimistic write. The order appears in the<br/>book only when the stream delivers it.
    A-->>S: order.created delta
    S->>U: order appears in book, state Submitted
    A-->>S: order.updated delta (Open, then Filled)
    S->>U: row updates in place
```

The **absence** of an arrow from `OrderTicket` into the stream store is the design, not an omission. `hld.md` §13 prohibits optimistic order state, so the ticket never writes an order into the store; it waits for the server's delta like any other observer.

---

## 13. User Flow

1. Customer opens the app → shell loads from CDN, session resolves, stream connects, **full snapshot** arrives before any delta is applied (`REQ-500`).
2. Customer picks an instrument → ticket opens, `clientRef` generated once, reference data already cached.
3. Customer types → inline validation against tick and lot size; requirement preview shows the estimate and the limit's age.
4. Customer submits → confirm dialog → `POST` → "accepted" with the order reference.
5. Order appears in the book when the stream delivers it, then transitions in place through `Open` → `Filled`.
6. If the connection drops → banner flips to degraded within the silence limit, polling takes over, placement still works (`REQ-502`).
7. On reconnect → full snapshot re-applied, banner states the period during which the view was not live (`REQ-503`).

---

## 14. Validation Rules

| Field | Rule | Source |
|---|---|---|
| Quantity | Multiple of lot size; ≤ freeze quantity; > 0 | Instrument ref |
| Price | Multiple of tick size; within day band; required unless Market | Instrument ref |
| Trigger price | **Required** for `SL-LMT` / `SL-MKT`, forbidden otherwise | Vendor rule via backend |
| Product | Delivery sell requires sellable ≥ quantity | `/v1/holdings` |
| Dataset version | Echoed on submit; 409 forces refresh | §13 seam |

Client validation is **advisory and duplicated deliberately** — the server re-validates everything. The duplication is justified because the alternative is a round trip per keystroke, and it is bounded: the client validates against the same dataset version the server will check, so the two cannot disagree without the version check catching it.

---

## 15. Error Handling

| Category | Boundary | Behaviour |
|---|---|---|
| Validation (422) | Inline, in the ticket | Field-level message naming the rule and permitted value |
| Reference stale (409) | Ticket | Silent refetch, then re-prompt — never a raw error |
| Insufficient funds | Ticket | Shortfall amount plus a route to add funds (`REQ-107`) |
| Not acknowledged (409) | Order row | Amend/withdraw disabled with an explanation, not an error toast |
| Network / 5xx | Route-level `ErrorBoundary` | `unavailable` state with retry; never an empty list |
| Session expiry | App-level | Redirect to re-authenticate; in-flight orders explicitly stated as unaffected |
| Unexpected render error | Per-route boundary | Full-route fallback; the shell and liveness banner survive so the customer still sees connection state |

Error boundaries are **per route, not per app**, so a crash in the holdings table cannot take down the order book — the view a customer most needs during an incident.

---

## 16. Accessibility — WCAG 2.2 AA

| Concern | Design |
|---|---|
| Landmarks | `header`/`nav`/`main`/`status`; the liveness banner is a `status` region |
| Order ticket keyboard map | `Tab` through fields in visual order; `Enter` submits only from the confirm dialog, never the form — an accidental `Enter` must not place an order |
| Dialogs | Focus trapped, focus returns to the trigger on close, `Escape` cancels |
| Live regions | Order state transitions announced `polite`; a **rejection** announced `assertive`, because it requires action |
| Tables | Real `<table>` semantics with `scope`; sortable headers expose `aria-sort` |
| Colour | Liveness, order state and P&L sign all carry icon or text in addition to colour — **P&L red/green alone fails for the most common form of colour blindness**, and this is money |
| Contrast | 4.5:1 body, 3:1 large text and UI boundaries, verified in CI via axe |
| Motion | Row-update highlights respect `prefers-reduced-motion` |
| **Virtualisation** | Virtualised rows are unmounted, so a screen reader cannot infer list length or position from the DOM. Every rendered row therefore carries `aria-setsize` (the full list length, not the window) and `aria-posinset`; the container carries `aria-rowcount`. **This is the direct tension with §20's virtualisation threshold** and is why the threshold is 500 rather than lower — below it nothing is unmounted and the attributes are unnecessary |
| Assistive-technology fallback | Where the platform detects a screen reader and the list exceeds the threshold, it renders fully rather than virtualising, accepting the performance cost. A correct-but-slow list beats a fast one the user cannot navigate |

---

## 17. Responsive Design

| Breakpoint | Customer app | Ops console |
|---|---|---|
| < 768 | Order book as **cards, not a table** — a nine-column table cannot reflow usefully. Ticket is a full-screen sheet | Not supported; the console states this rather than degrading badly |
| 768–1279 | Two-column: book plus ticket drawer | Single-pane with collapsible filters |
| ≥ 1280 | Three-pane: watchlist, ticket, book | Multi-pane dense layout |

The card-versus-table switch is a **pattern change, not a reflow**, which is the distinction that matters: at phone width the order book must present one order at a time with its most decision-relevant fields promoted, not the same grid squeezed.

---

## 18. Styling Strategy

CSS Modules per component over a shared token layer. Chosen over Tailwind because two apps need **different densities from the same vocabulary** — the console is deliberately denser — and a density switch is a token override rather than a rewrite of utility strings. Chosen over CSS-in-JS to avoid a runtime cost on a view that re-renders on every tick.

## 19. Design Tokens

`color` (semantic: `--surface`, `--text`, `--state-positive`, `--state-negative`, `--state-warning`, `--liveness-degraded`), `space` (4 px base scale), `type` (size, weight, line height, plus a **tabular-numeral** face for all money and quantity columns so digits align vertically), `radius`, `shadow`, `density` (`comfortable` for the customer app, `compact` for the console).

## 20. Performance Optimisations

Only what this feature's profile actually stresses:

| Optimisation | Bottleneck it addresses |
|---|---|
| **Row-level memoisation** keyed on `orderId` + `currentAsOf` | A tick updating one position must not re-render 500 rows |
| **Batched stream application** — coalesce deltas within an animation frame | At 20,000 events/sec platform-wide, a burst for one account could otherwise cause a render per message |
| **Route-based code splitting** | Console code never ships to the customer app and vice versa |
| **Virtualisation only beyond 500 rows** | Below that the cost of virtualisation exceeds its benefit; this is a threshold, not a default. **See §16 for the accessibility obligation it creates** — an order book that is accessible at 400 rows must not silently stop being accessible at 600 |

Deliberately **not** applied: blanket `React.memo`, `useMemo` on cheap computations, or prefetching every route.

## 21. Security Considerations

- **`rejectReason` is rendered as text, never HTML.** It originates from the routing partner and is untrusted third-party input (`hld.md` §16). The server sanitises for display; the client additionally never passes it to `dangerouslySetInnerHTML`, so neither layer alone is the only defence.
- **CSP** with no inline script, no `eval`, and `frame-ancestors 'none'` on both apps — clickjacking on an order-confirm button is the highest-value attack available here.
- **No tokens in `localStorage`.** Session is an HttpOnly cookie (A-F1); the client cannot read it, so XSS cannot exfiltrate it.
- **Route guards check capability, not just authentication** — the console hides controls the operator lacks, and the server enforces regardless (`hld.md` §16).
- **No PII in client logs or error telemetry**; order identifiers are pseudonymous.

## 21a. Observability & Telemetry

**Added at Stage 6.** The review found this dimension absent, and it was not merely an omission of good practice: `hld.md` §17 specifies `REQ-501`'s false-liveness metric as *"client-reported liveness reconciled against server-side delivery records, which requires both sides to be recorded and joined."* The server side was designed and the client side was not, so the join did not exist and the platform's central trust guarantee was **unverifiable in production**.

### The liveness event — the one this design exists for

```ts
type LivenessEvent = {
  event: 'client_liveness_changed';
  from: Liveness['kind'];                 // live | degraded | disconnected
  to: Liveness['kind'];
  cause?: 'network' | 'platform' | 'session';
  durationInPreviousMs: number;
  connectionId: string;                   // joins to the server's delivery record
  lastFrameServerTime: string;            // server clock, never the device's
  emittedAtServerTime: string;
};
```

`connectionId` is what makes the join possible: the server records what it delivered on that connection, the client records what it believed about it, and `REQ-501`'s metric is the disagreement between them. Without a shared identifier the two records cannot be reconciled at all.

**Emitted on every transition, not sampled.** A false-liveness occurrence is rare by design and absolute by target — sampling would discard exactly the events the metric exists to count.

### Everything else

| Category | Events | Purpose |
|---|---|---|
| Error tracking | Unhandled render errors, error-boundary catches, failed mutations — with route, component and the last user action, **never with order values or account identifiers** | Production defect visibility |
| Performance | Core Web Vitals; plus two domain metrics: **time from submit to accepted response**, and **time from server record to visible on screen** (the client half of the 1 s `REQ-501` target) | Regression detection against stated NFRs |
| Product | `order_ticket_opened`, `order_submitted`, `order_rejected_shown`, `degraded_mode_entered`, `stale_figure_withheld` | Kept distinct from error logging |

`stale_figure_withheld` is worth naming explicitly: it counts how often the platform declines to show a number. A rise means either the price feed or the connection is degrading, and it is otherwise invisible because withholding is *correct* behaviour that produces no error.

**PII discipline** per `hld.md` §16 — no personal data, no order values, no monetary amounts in any event. Order identifiers are pseudonymous.

## 21b. Request Cancellation and Response Ordering

**Added at Stage 6.** The review found no handling of out-of-order responses, and the exposure is concrete: `RequirementPreview` refetches as the customer changes quantity and price, so rapid typing produces multiple in-flight requests. An earlier response landing after a later one would display a margin requirement for a quantity the customer has already changed — on the screen they use to decide whether they can afford the trade.

| Mechanism | Where |
|---|---|
| **`AbortController` on query-key change** | Every TanStack Query hook whose key varies with user input. Query cancels the previous request when the key changes; this design states it explicitly rather than relying on the reader knowing that behaviour |
| **Monotonic request token** | `RequirementPreview` additionally carries a request ordinal and **discards any response whose ordinal is not the highest seen**. This is belt-and-braces over Query's own handling, and it is justified here specifically: the displayed figure is a money figure the customer acts on |
| **Unmount cancellation** | All in-flight requests aborted on unmount, so a closed ticket cannot write into a dead component |
| **Mutations are never cancelled** | An order submission in flight is *not* aborted on navigation or unmount. Aborting the request does not un-submit the order; it only destroys our knowledge of the outcome. The submission completes and its result reaches the store via the stream |

The last row is the important one. Cancelling a read is free; cancelling a write that has already reached the server discards the only record of what happened.

## 22. Testing Strategy

| Level | Scope |
|---|---|
| Unit | `usePriceStaleness` and `useDeliverySilence` boundary conditions **tested separately**, including a test asserting they do not share a constant; money formatting including lakh/crore; the liveness state machine's transitions; `stream_seq` gap detection forcing a resume |
| Component | Ticket validation per order type; `PnlCell` withholds when stale; `LinkedOrderRow` shows unprotected without scrolling; `BlockAccountDialog` renders a warning on `confirmed: false` |
| Integration | Submit → accepted → order appears **only after** the stream delta (asserting no optimistic write); 409 reference-stale triggers refresh and re-prompt; connection drop → degraded banner → polling → resume re-applies snapshot |
| E2E (Playwright) | Place, amend, withdraw; the degradation journey; an operator block showing unconfirmed |
| Accessibility | axe on every route in CI; keyboard-only traversal of the ticket |

**Not worth testing:** presentational primitives with no logic, token values, and generated API client types — which the compiler already checks.

## 23. Edge Cases

- Two tabs open, both submitting the same ticket → same `clientRef`, so the server deduplicates and both tabs show one order.
- **Session ends in one tab while another is open** → session termination is broadcast over `BroadcastChannel`; every tab tears down its stream connection and shows the re-authenticate state. Without this, a stale tab would keep rendering a `live` liveness banner against a connection the server has already closed — the platform asserting freshness on a session that no longer exists, which is the exact failure `REQ-501` forbids. **Session state is the one slice that must be consistent across tabs**; order state need not be, because each tab holds its own connection and receives the same deltas independently.
- Reconnect delivers a snapshot **older** than a delta already applied → snapshot wins; the store applies it wholesale, per `BR-RT-04`.
- Rejection text arrives empty → generic message plus the `rejectSource` code; never a fabricated reason.
- Device clock wrong by hours → all staleness arithmetic uses the heartbeat's server time, never `Date.now()`.
- Instrument reference updates mid-ticket → version echo catches it at submit and prompts a refresh.
- Screen reader active while 200 rows update per second → live-region announcements are throttled and summarised, not per row.
- Session expires with an order in flight → the customer is told the order is unaffected, because it is.

## 24. Risks

| Risk | Mitigation |
|---|---|
| The custom stream store is the one component where a library was rejected; a bug there is a correctness bug, not a caching bug | It is the most heavily unit-tested package; the liveness machine is tested as a state machine with exhaustive transitions |
| Client-side validation drifting from the server's | The dataset-version echo makes drift detectable at submit rather than silent |
| Console has no mobile support | Stated explicitly rather than degrading badly; revisit if operators need on-call access |
| `REQ-606` alert rules could grow into a query language | Scoped to threshold-over-monitored-figure only; anything richer needs its own design |

## 25. Implementation Checklist

1. `packages/design-system` tokens and primitives; `packages/formatting` with lakh/crore tests.
2. `packages/api-client` generated from the backend spec, wired into CI so a contract change fails the build.
3. `packages/stream`: WebSocket client, normalised store, **liveness state machine first** — everything else depends on its correctness.
4. `liveness` feature: banner, diagnostics, fallback controller (`REQ-501`, `REQ-502`, `REQ-505`).
5. `order-book`: list, row, detail drawer, `ViewState` handling (`REQ-005`).
6. `order-entry`: ticket, schema, `clientRef` lifetime, confirm, requirement preview, shortfall route (`REQ-107`), repeat (`REQ-007`).
7. `notifications` (`REQ-504`).
8. `positions` and `holdings` tables with staleness-aware cells; portfolio performance (`REQ-406`).
9. Linked-order presentation and queued-order grouping (`REQ-203`, `REQ-204`).
10. Ops console: flow monitor, block dialog, square-off, break queue, alert rules (`REQ-600`–`REQ-606`).

## 26. Acceptance Criteria

- No order ever renders in a state the server has not confirmed — verified by an integration test asserting the book is unchanged until the stream delta arrives.
- The liveness indicator is never `live` while no message has been received within the silence limit.
- Every derived figure either renders with its `currentAsOf` or is withheld; none renders a stale value unlabelled.
- Submitting the same ticket twice produces one order and one confirmation.
- A `confirmed: false` block renders as a warning, never as success.
- axe reports zero violations on every route; the ticket is fully operable by keyboard.
- Order book renders 500 rows and applies a burst of 100 deltas without dropping a frame.
