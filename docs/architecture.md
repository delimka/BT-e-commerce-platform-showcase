# Architecture

How the parts of the platform work together. Every diagram follows the running code:
state machines are the transition tables the services enforce, and table names are
the real ones from the [database model](database/README.md).

- [System](#system)
- [Request pipeline](#request-pipeline)
- [Catalog pipeline](#catalog-pipeline)
- [Checkout and payment](#checkout-and-payment)
- [Order lifecycle](#order-lifecycle)
- [Supplier fulfilment](#supplier-fulfilment)
- [Returns](#returns)
- [Background work](#background-work)

## System

```mermaid
flowchart TB
  subgraph clients[Clients]
    shopper([Shopper browser])
    staff([Staff browser])
    agent([AI agent])
  end

  proxy[Reverse proxy<br/>TLS · forwarded host]

  subgraph front[Next.js applications]
    web[Storefront<br/>Server Components<br/>TanStack Query · Zustand cart intent]
    admin[Admin app<br/>server-side API transport]
  end

  mcp[MCP server<br/>read-only catalog tools]

  subgraph api[API · NestJS modular monolith]
    direction LR
    ctx[Store context<br/>host → store]
    identity[Identity<br/>better-auth sessions]
    catalog[Catalog · Market<br/>public cache]
    pricing[Pricing engine]
    shipping[Shipping<br/>delivery markets · pickup points]
    checkout[Checkout<br/>quotes · orders · payments]
    returns[Returns]
    documents[Order documents<br/>invoices · credit notes]
    adminmods[Admin modules<br/>fulfilment · suppliers · content import<br/>merchandising · customers · exports]
  end

  subgraph background[Background processes]
    direction LR
    worker[Supplier worker<br/>BullMQ consumer]
    loops[Scheduled loops<br/>exchange rates · price sort keys<br/>document retention]
    indexer[Search indexer]
    mailer[Mail worker]
  end

  subgraph data[Data]
    pg[(PostgreSQL<br/>source of truth<br/>outboxes · leases · rate limits)]
    redis[(Redis<br/>catalog cache · job queue)]
    search[(OpenSearch<br/>optional)]
  end

  subgraph external[External services]
    feeds[Supplier APIs and feeds<br/>REST · JSON · XML · CSV · XLSX · ODS]
    payment[Payment provider]
    carrier[Carrier<br/>pickup points · labels]
    smtp[SMTP]
    fx[Exchange-rate source]
    llm[AI model provider]
  end

  shopper --> proxy --> web
  staff --> proxy --> admin
  agent --> mcp
  web --> ctx
  admin --> adminmods
  mcp -->|catalog reads| pg
  ctx --> identity --> catalog & checkout & returns
  catalog --> pricing
  checkout --> pricing & shipping & documents
  api --> pg
  catalog <--> redis
  checkout <-->|redirect · webhook · read-back| payment
  shipping --> carrier
  adminmods -->|create · status · cancel orders| feeds
  adminmods -->|labels| carrier
  pg -->|queued import jobs| worker
  worker <--> redis
  worker -->|catalog pages| feeds
  worker --> pg
  loops --> pg
  loops --> fx
  worker -->|AI drafts| llm
  pg -->|outbox| indexer --> search
  catalog -.->|when enabled| search
  pg -->|encrypted mail outbox| mailer --> smtp
```

- **One API, many stores.** Store-sensitive modules run behind the store context;
  every query and write carries `store_id`.
- **PostgreSQL coordinates the work.** Import jobs, search updates and mail go through
  PostgreSQL tables (`supplier_import_jobs`, `discovery_outbox`, `auth_mail_outbox`)
  before any process acts on them, so a restart loses nothing. Redis holds the
  public catalog cache and the job queue only.
- **Stateless processes.** API replicas share no memory; recurring work claims rows
  with leases and `FOR UPDATE SKIP LOCKED`, so replicas never process the same item twice.

## Request pipeline

```mermaid
flowchart TD
  req[HTTP request] --> host{Host in<br/>store_domains?}
  host -->|no| refuse[404 · unknown store]
  host -->|yes| store[Store context<br/>store · default market · languages]
  store --> guard{Access policy<br/>of the route}
  guard -->|public| pub[No identity needed]
  guard -->|guest checkout| guest[x-checkout-guest token<br/>scoped to this store]
  guard -->|order access| order[x-order-access token<br/>one order, read-only]
  guard -->|customer| session[Session cookie<br/>verified email · consents]
  guard -->|admin| staffp[Admin session · transport key<br/>origin · route permission]
  guest & session --> origin{Write?}
  origin -->|yes| csrf[Origin · Sec-Fetch-Site<br/>JSON content type]
  origin -->|no| pipes
  csrf --> pipes
  pub & order & staffp --> pipes[DTO validation<br/>class-validator · zod]
  pipes --> handler[Handler<br/>market resolution · rate limit]
  handler --> service[Service<br/>use-case orchestration]
  service --> core[commerce-core<br/>pure policy: money · VAT · pricing<br/>transitions · eligibility]
  service --> repo[Repository<br/>parameterized SQL scoped by store_id<br/>transactions · idempotency keys]
  pub -.->|catalog GET| cache{Cached for<br/>store · market · locale<br/>· catalog epoch?}
  cache -->|hit| respond[Response]
  cache -->|miss| pipes
  repo --> respond
```

Refusals use stable codes (`invalid_origin`, `guest_access_required`,
`admin_permission_denied`, `rate_limited` …). Admin refusals are audited.

## Catalog pipeline

```mermaid
flowchart TB
  subgraph sources[Supplier side]
    api_feed[Supplier API]
    file_feed[Feed files<br/>XML · CSV · XLSX · ODS]
  end

  subgraph ingest[Import · worker]
    jobs[supplier_import_jobs<br/>one running job per supplier]
    adapter[Adapter contract<br/>listProducts · capabilities]
    normalize[Normalize<br/>product · offer · stock · issues]
    checkpoint[supplier_catalog_checkpoints<br/>resumable cursor]
  end

  subgraph global[Global catalog]
    sp[supplier_products]
    offers[supplier_offers<br/>supplier_warehouse_stock]
    match[Product matching<br/>by EAN]
    products[products · product_variants]
  end

  subgraph content[Content library · keyed by EAN]
    import[catalog_content_import_jobs]
    pc[product_content · translations<br/>product_media]
  end

  subgraph store[Per store]
    route[Category routing<br/>library category → store]
    sprod[store_products<br/>visibility · override price]
    rules[pricing_rules · pricing_profiles<br/>store_suppliers]
    engine[Pricing engine<br/>override, else cheapest eligible offer<br/>+ markup in basis points]
    vat[Market VAT · currency<br/>product_market_prices]
    sort[catalog_price_sort_keys]
  end

  subgraph serve[Serving]
    epoch[public_catalog_cache_epoch<br/>invalidation clock]
    cache[(Redis catalog cache)]
    idx[(Search index<br/>optional)]
    shop[Storefront listing ·<br/>product page · search]
  end

  api_feed & file_feed --> adapter
  jobs --> adapter --> normalize --> sp & offers
  normalize --> checkpoint
  sp --> match --> products
  import --> pc
  pc --> route --> sprod
  products --> sprod
  offers & rules --> engine
  sprod --> engine --> vat --> sort
  sprod & engine -->|change| epoch
  epoch --> cache --> shop
  sort --> shop
  products -.->|discovery outbox| idx --> shop
```

- Shoppers never wait on a supplier: browsing runs on the normalized local catalog.
  Live stock and price are re-checked at checkout where the supplier supports it.
- Content (descriptions, images, translations) is keyed by EAN and does not depend
  on a product existing; it attaches when a matching product arrives.
- A catalog change advances the invalidation clock instead of deleting cache keys.

## Checkout and payment

```mermaid
sequenceDiagram
  autonumber
  actor S as Shopper
  participant W as Storefront
  participant A as API
  participant DB as PostgreSQL
  participant P as Payment provider
  participant M as Mail worker

  S->>W: Cart (IDs and quantities only)
  W->>A: POST /checkout/cart-validation
  A->>DB: Current offers, stock, prices (store-scoped)
  A-->>W: Changes to acknowledge
  W->>A: POST /checkout/quotes + Idempotency-Key
  A->>A: commerce-core: totals, delivery, VAT
  A->>DB: checkout_quotes snapshot (version, expiry)
  A-->>W: quoteId, version, totals
  W->>A: POST /checkout/orders + Idempotency-Key
  A->>DB: BEGIN · order, items, events · idempotency_keys · COMMIT
  W->>A: POST /checkout/orders/{id}/payments
  A->>DB: payment_attempts (pending)
  A->>P: Create payment
  A-->>W: Redirect URL
  S->>P: Pays
  P->>A: Webhook
  A->>P: Read payment back
  A->>DB: BEGIN · payment_events · order transition · COMMIT
  A->>DB: Order confirmation into mail outbox
  M->>DB: Claim message
  M-->>S: Confirmation email
  loop Recovery, every few minutes
    A->>DB: Claim stale attempts (SKIP LOCKED)
    A->>P: Read payment state
  end
```

- The webhook is a signal, not proof: the order changes only after the API reads
  the payment from the provider. A recovery loop does the same for payments whose
  webhook never arrived.
- Repeating a quote or order request with the same key returns the first result; the
  same key with a different body is `409 idempotency_conflict`.
- Totals come from the stored quote; client-sent prices are ignored.

## Order lifecycle

The transition table enforced on every order change (`assertOrderTransition`):

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> pending_quote
  draft --> ready_for_payment
  ready_for_payment --> payment_pending
  payment_pending --> paid
  payment_pending --> payment_failed
  payment_failed --> payment_pending: retry
  payment_failed --> paid: late success
  paid --> fulfillment_pending
  fulfillment_pending --> fulfilled
  paid --> refund_pending
  fulfillment_pending --> refund_pending
  fulfilled --> refund_pending
  refund_pending --> refunded
  expired --> payment_pending: late payment
  payment_pending --> payment_review_required: reversal · competing attempt
  paid --> payment_review_required
  fulfilled --> payment_review_required
  payment_review_required --> refund_pending
  payment_review_required --> refunded
  draft --> cancelled
  draft --> expired
  ready_for_payment --> cancelled
  ready_for_payment --> expired
  payment_pending --> expired
  cancelled --> refunded
  refunded --> [*]
```

Not every edge is drawn (for example, any paid state can move straight to
`refunded`). A late payment on an expired or cancelled order, a reversal or two
successful attempts move the order to `payment_review_required`, which holds
fulfilment until someone reviews it.

## Supplier fulfilment

One customer order becomes one supplier order per supplier. Staff review and confirm
each one; the API then submits it through the supplier adapter and logs every
provider call (`order_fulfillment_provider_log`).

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> quoted: supplier shipping quote
  quoted --> quoted: re-quote
  quoted --> confirmed: staff confirms
  confirmed --> submitting
  submitting --> succeeded: supplier order created
  submitting --> failed: rejected before sending
  submitting --> uncertain: sent, outcome unknown
  failed --> quoted: fix and re-quote
  uncertain --> succeeded: confirmed with supplier
  succeeded --> cancelled: cancelled at supplier first
  uncertain --> cancelled
  succeeded --> [*]
  cancelled --> [*]
```

- A request that may have reached the supplier is never retried blindly: it becomes
  `uncertain` until it is checked against the supplier's records.
- Optimistic versions on every draft stop two staff members from submitting the same order.
- Cancellation goes to the supplier first; only a supplier success marks the draft cancelled.

## Returns

```mermaid
stateDiagram-v2
  [*] --> received
  received --> under_review
  received --> instructions_provided
  under_review --> instructions_provided
  under_review --> resolved
  instructions_provided --> awaiting_goods
  instructions_provided --> goods_received
  instructions_provided --> under_review
  instructions_provided --> resolved
  awaiting_goods --> goods_received
  awaiting_goods --> under_review
  goods_received --> under_review
  goods_received --> resolved
  resolved --> closed
  closed --> [*]
```

Guests open a return with the order access token; signed-in customers from their
account. Each step is a `return_case_events` row. Every order keeps the version of
the return policy in force when it was placed (`orders.return_policy_version`).

## Background work

| Process | Trigger | Work |
|---|---|---|
| Supplier worker | `supplier_import_jobs` rows, dispatched to the BullMQ queue | Full or incremental catalog import per supplier, scheduled imports, content library imports, AI merchandising drafts |
| Search indexer | `discovery_outbox` | Projects products into search documents; optional |
| Mail worker | `auth_mail_outbox` (encrypted) | Account, security and order emails over SMTP |
| Payment recovery | Interval with leases, inside the API | Reads back stale payment attempts; queues order confirmations |
| Exchange rates | Interval | Refreshes `exchange_rates` |
| Price sort keys | Interval | Rebuilds `catalog_price_sort_keys` so listings sort by price in SQL |
| Document retention | Interval with an advisory lock | Purges invoice PDFs and superseded policy documents past retention, in batches; ledger rows stay |

The supplier and mail workers report a heartbeat and drain their work on shutdown.
