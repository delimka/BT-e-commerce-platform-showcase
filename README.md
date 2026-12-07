# Multi-store Commerce Platform

A headless commerce platform that runs several storefronts and several suppliers
from one codebase. A new store is configuration and data (domains, markets,
languages, catalog rules, content), not a fork of the backend.

The source code is private. This repository documents the design: architecture,
the storefront API reference and the database model.

- **API reference** — [`docs/api`](docs/api) ([interactive Swagger UI](https://delimka.github.io/BT-e-commerce-platform-showcase/api/)), storefront routes only
- **Architecture** — [`docs/architecture.md`](docs/architecture.md): system, request, catalog and checkout flows, state machines
- **Database model** — [`docs/database`](docs/database/README.md): 111 tables and 164 foreign keys in 7 domains, plus [`schema.dbml`](docs/database/schema.dbml) for dbdiagram.io

## Architecture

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

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 16 (App Router, Server Components), React 19, TanStack Query 5, Zustand 5, next-intl 4, Tailwind CSS 4 |
| Backend | NestJS 12, TypeScript 5.9, class-validator, zod 4, better-auth |
| Data | PostgreSQL 17, Redis, BullMQ |
| Tooling | pnpm 10 workspaces, Turborepo 2, ESLint, Prettier |
| Testing | Jest, PostgreSQL integration tests, Playwright end-to-end |

## Quality

About 400 test files. CI runs lint, typecheck, unit tests, integration tests
against PostgreSQL, sharded Playwright end-to-end tests and a dependency audit on
every change.

## About this repository

The API reference is exported from the running API's OpenAPI document; the
database model is generated from the SQL migrations. Admin routes and tables,
infrastructure and deployment details are left out.
