# Multi-store Commerce Platform

A headless commerce platform that runs several storefronts and several suppliers
from one codebase. A new store is configuration and data (domains, markets,
languages, catalog rules, content), not a fork of the backend.

The source code is private. This repository documents the design: architecture,
the storefront API reference (exported from the running API) and the database
model (generated from the SQL migrations). Admin routes and tables, infrastructure
and deployment details are left out.

- **API reference** — [`docs/api`](docs/api) ([interactive Swagger UI](https://delimka.github.io/BT-e-commerce-platform-showcase/api/)), storefront routes only
- **Architecture** — [`docs/architecture.md`](docs/architecture.md): system, request, catalog and checkout flows, state machines
- **Database model** — [`docs/database`](docs/database/README.md): 111 tables and 164 foreign keys in 7 domains, plus [`schema.dbml`](docs/database/schema.dbml) for dbdiagram.io

## Architecture

```mermaid
flowchart TB
  shopper([Shopper]) --> proxy
  staff([Staff]) --> proxy
  agent([AI agent]) --> mcp

  proxy[Reverse proxy<br/>TLS · forwarded host]
  mcp[MCP server<br/>read-only catalog tools]

  subgraph front[Next.js applications]
    direction LR
    web[Storefront<br/>Server Components · TanStack Query]
    admin[Admin app<br/>server-side API calls]
  end

  proxy --> web & admin

  subgraph api[API · NestJS modular monolith]
    ctx[Store context and access guards<br/>host → store_id · sessions · CSRF · rate limits]
    subgraph modules[Use-case modules]
      direction LR
      catalog[Catalog<br/>listing · search · facets]
      checkout[Checkout<br/>quotes · orders · payments · shipping]
      account[Identity · account<br/>returns · order documents]
      adminmods[Admin<br/>fulfilment · suppliers<br/>content · merchandising]
    end
    core[commerce-core<br/>money · VAT · pricing · state transitions]
    ctx --> modules --> core
  end

  web & admin --> ctx

  payment{{Payment provider}}
  carrier{{Carrier<br/>pickup points · labels}}
  checkout <-->|redirect · webhook · read-back| payment
  checkout --> carrier
  adminmods --> carrier

  subgraph data[Data]
    direction LR
    pg[(PostgreSQL<br/>source of truth<br/>outboxes · job rows · leases)]
    redis[(Redis<br/>catalog cache · job queue)]
    search[(OpenSearch<br/>optional)]
  end

  api -->|SQL scoped by store_id| pg
  catalog <-->|cache by store · market · locale| redis
  catalog -.-> search
  mcp -->|catalog reads| pg

  subgraph workers[Background processes]
    direction LR
    supplier[Supplier worker<br/>catalog imports · AI drafts]
    indexer[Search indexer]
    mailer[Mail worker]
    loops[Scheduled loops<br/>exchange rates · sort keys · retention]
  end

  pg <-->|claim jobs and outbox rows · write results| workers
  redis -->|job queue| supplier
  indexer --> search

  feeds{{Supplier APIs and feeds<br/>REST · JSON · XML · CSV · XLSX}}
  llm{{AI model provider}}
  smtp{{SMTP}}
  fx{{Exchange-rate source}}
  supplier -->|catalog pages| feeds
  supplier --> llm
  adminmods -->|supplier orders| feeds
  mailer --> smtp
  loops --> fx

  classDef ext fill:#f4f4f4,stroke:#888,color:#333
  class payment,carrier,feeds,llm,smtp,fx ext
```

Detailed diagrams in [`docs/architecture.md`](docs/architecture.md): request pipeline,
catalog pipeline, checkout and payment sequence, and the order, fulfilment and
return state machines.

| Part | Role |
|---|---|
| `apps/web` | One Next.js App Router storefront for every store; the store is resolved from the hostname |
| `apps/admin` | Staff back office: catalog, pricing, orders, fulfilment, returns, content |
| `apps/api` | NestJS modular monolith and the source of truth |
| `apps/worker` | Background jobs: supplier sync, order submission and status, exchange rates, mail, documents, search indexing |
| `apps/mcp` | Read-only MCP server that lets AI agents search the catalog |
| `packages/commerce-core` | Framework-free domain rules: money, pricing, VAT, stock, checkout policy |
| `packages/database` | SQL migrations and PostgreSQL access |
| `packages/suppliers` | Supplier adapter contract and implementations |
| `packages/search` | Search index projection |
| `packages/identity-mail`, `packages/order-documents` | Transactional email and order PDFs |
| `packages/config`, `packages/types`, `packages/ui` | Typed configuration, shared DTO types, UI primitives |

## Design decisions

- **Store isolation.** Every request resolves its store from a controlled
  `store_domains` table. Every store-sensitive query and write is scoped by
  `store_id` in SQL; cache and idempotency keys include the store.
- **Independent dimensions.** Store, language, market (delivery country) and
  currency are separate. One store can sell to several markets in several languages.
- **Server-side truth.** The API recalculates prices, totals, VAT, delivery and
  stock; values sent by a client are never trusted. Money is integer minor units
  with an explicit currency; rates are basis points.
- **Safe checkout.** Quotes are versioned snapshots. Creating a quote or an order
  needs an idempotency key, runs in a database transaction, and replaying the same
  request returns the first result.
- **Payments by read-back.** A payment webhook only triggers a check; the API reads
  the payment from the provider before changing an order.
- **Normalized catalog.** Suppliers deliver feeds in different formats through
  adapters into one normalized catalog. Browsing and checkout run on local data and
  never wait on a live supplier call.
- **Pricing engine.** Manual override first, otherwise the cheapest eligible
  supplier offer plus the store's markup rules, then market VAT.
- **Split fulfilment.** One customer order can become several supplier orders,
  submitted and tracked by background jobs with retries.
- **Durable state in PostgreSQL.** Redis holds the catalog cache and the job queue
  only. Catalog caches are keyed by store, market, language and a PostgreSQL
  invalidation clock, so a catalog change invalidates them without a scan.
- **Bounded work.** Cursor pagination, batch-sized background jobs and indexed SQL
  filtering keep memory and query count flat as the catalog grows.
- **Sessions.** Customer and staff sessions are separate, HttpOnly cookies with
  `__Host-` prefixes in production. Guest checkout uses a per-store guest token;
  order status links carry a read-only order access token.
- **Localization.** Storefront, email and PDFs in English, Estonian and Russian.
