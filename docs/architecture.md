# Architecture

How the parts of the platform work together. The diagrams are made from the real
code: the status diagrams are the same transition tables the code checks, and table
names are real ones from the [database](database/README.md).

- [System](#system)
- [Request pipeline](#request-pipeline)
- [Catalog pipeline](#catalog-pipeline)
- [Checkout and payment](#checkout-and-payment)
- [Order lifecycle](#order-lifecycle)
- [Supplier fulfilment](#supplier-fulfilment)
- [Returns](#returns)
- [Background work](#background-work)

## System

The big picture is on the [main page](../README.md#architecture).

- **One API for all shops.** Everything that depends on the shop first finds out
  which shop it is, and every query and write has `store_id`.
- **PostgreSQL is where work is planned.** Imports, search updates and emails are
  first written as rows (`supplier_import_jobs`, `discovery_outbox`,
  `auth_mail_outbox`), and only then some process picks them up. So if something
  restarts, nothing is lost. Redis only has the catalog cache and the job queue.
- **Processes don't keep state.** API copies don't share memory. Repeating jobs take
  rows with a lease and `FOR UPDATE SKIP LOCKED`, so two copies never do the same
  job twice.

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

When a request is refused, the error always has a fixed code (`invalid_origin`,
`guest_access_required`, `admin_permission_denied`, `rate_limited` …). Refused admin
requests are written to the audit log.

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

- Shoppers never wait for a supplier, browsing uses our own copy of the catalog.
  At checkout we check stock and price with the supplier again, if the supplier
  allows it.
- Texts, pictures and translations are stored by EAN. They can exist before the
  product does, and get attached when a product with that EAN shows up.
- When the catalog changes we bump a counter instead of deleting cache keys.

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

- A webhook only says "go check". The order changes only after the API asks the
  provider about the payment itself. A loop running every few minutes does the same
  for payments where the webhook never came.
- Same quote or order request with the same key gives back the first result. Same key
  but different body gives `409 idempotency_conflict`.
- Totals are taken from the saved quote. Prices sent by the browser are ignored.

## Order lifecycle

Which status an order can go to from which. The code checks this on every change
(`assertOrderTransition`):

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

Not every arrow is drawn (for example, any paid status can go straight to
`refunded`). If money comes for an expired or cancelled order, or a payment is
reversed, or the customer paid twice, the order goes to `payment_review_required`.
Then nothing gets shipped until a person looks at it.

## Supplier fulfilment

One customer order turns into one supplier order for each supplier. Staff check and
confirm each one, then the API sends it through the supplier adapter and logs every
call to the provider (`order_fulfillment_provider_log`).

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

- If we don't know whether the supplier got the request, we don't just send it
  again. It becomes `uncertain` until someone checks with the supplier.
- Every draft has a version number (optimistic locking), so two people can't send the
  same order.
- To cancel, we ask the supplier first. Only if the supplier says OK the draft becomes
  cancelled.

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

Guests start a return with the order access token, logged-in customers from their
account. Every step is saved as a row in `return_case_events`. Each order remembers
which version of the return rules was active when it was made
(`orders.return_policy_version`).

## Background work

| Process | Starts when | What it does |
|---|---|---|
| Supplier worker | A row in `supplier_import_jobs`, sent to the BullMQ queue | Imports supplier catalogs (all or only changes), scheduled imports, imports of texts, AI drafts for the catalog |
| Search indexer | A row in `discovery_outbox` | Turns products into search documents. Optional |
| Mail worker | A row in `auth_mail_outbox` (encrypted) | Sends account, security and order emails over SMTP |
| Payment recovery | Every few minutes, inside the API, with leases | Asks the provider about payments that got stuck, queues order confirmation emails |
| Exchange rates | On a timer | Updates `exchange_rates` |
| Price sort keys | On a timer | Rebuilds `catalog_price_sort_keys` so sorting by price is done in SQL |
| Document retention | On a timer, with an advisory lock | Deletes old invoice PDFs and old policy documents in batches when their keep time is over. The records themselves stay |

The supplier and mail workers send a heartbeat, and when they shut down they finish
what they started first.
