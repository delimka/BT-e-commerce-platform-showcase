# Multi-store Commerce Platform

A headless commerce platform that runs several storefronts and several suppliers
from one codebase. A new store is configuration and data (domains, markets,
languages, catalog rules, content), not a fork of the backend.

The source code is private. This repository documents the design: architecture,
the storefront API reference and the database model.

- **API reference** — [`docs/api`](docs/api) ([interactive Swagger UI](https://delimka.github.io/BT-e-commerce-platform-showcase/api/)), storefront routes only
- **Database model** — [`docs/database`](docs/database/README.md): 111 tables and 164 foreign keys in 7 domains, plus [`schema.dbml`](docs/database/schema.dbml) for dbdiagram.io

## Architecture

```mermaid
flowchart LR
  shopper([Shopper]) --> domains[Store domains]
  domains --> web[Storefront<br/>Next.js]
  staff([Staff]) --> admin[Admin app<br/>Next.js]
  web --> api[API<br/>NestJS]
  admin --> api
  api --> pg[(PostgreSQL)]
  api --> redis[(Redis<br/>cache, locks, queues)]
  redis --> worker[Worker<br/>BullMQ]
  worker --> pg
  worker --> adapters[Supplier adapters<br/>REST · JSON · XML · CSV · manual]
  api --> payments[Payment provider]
```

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
- **Durable state in PostgreSQL.** Redis holds cache, locks and queues only. Catalog
  caches are keyed by store, market and catalog generation, so a catalog change
  invalidates them without a scan.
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
