# Multi-store Commerce Platform

An online shop platform that can run many shops at once, and sell products from
many suppliers. All shops use the same code. To open a new shop you don't copy
the backend, you just add settings and data: domain, countries, languages,
category rules, texts.

The code itself is private. Here you can see how it is built: the architecture,
the API docs (exported straight from the running API) and the database
(generated from the SQL migrations). Admin stuff, servers and deployment
are not included.

- **API docs** — [`docs/api`](docs/api) ([try it in Swagger UI](https://delimka.github.io/BT-e-commerce-platform-showcase/api/)), only the shop routes
- **Architecture** — [`docs/architecture.md`](docs/architecture.md): how requests, catalog, checkout and payments work, plus order and return statuses
- **Database** — [`docs/database`](docs/database/README.md): 111 tables and 164 foreign keys in 7 groups, each table explained in a few words, plus [`schema.dbml`](docs/database/schema.dbml) to open in dbdiagram.io. The diagrams can be opened [full screen](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html)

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

More diagrams are in [`docs/architecture.md`](docs/architecture.md): what happens
with a request, how products get into the catalog, how checkout and payment work,
and what statuses orders, supplier orders and returns go through.

| Part | What it does |
|---|---|
| `apps/web` | The shop website (Next.js App Router). One app for all shops, it looks at the domain to know which shop it is |
| `apps/admin` | Admin panel for staff: catalog, prices, orders, fulfilment, returns, texts |
| `apps/api` | The backend (NestJS modular monolith). It has the final say on everything |
| `apps/worker` | Background jobs: supplier sync, sending orders to suppliers and checking their status, exchange rates, emails, documents, search index |
| `apps/mcp` | MCP server so AI agents can search the catalog. Read-only |
| `packages/commerce-core` | Business rules without any framework: money, prices, VAT, stock, checkout rules |
| `packages/database` | SQL migrations and PostgreSQL access |
| `packages/suppliers` | Supplier adapters, one per supplier, all with the same interface |
| `packages/search` | Turns products into search documents |
| `packages/identity-mail`, `packages/order-documents` | Emails and order PDFs |
| `packages/config`, `packages/types`, `packages/ui` | Config, shared DTO types, UI components |

## Main ideas

- **Shops don't see each other.** The shop is picked by the domain, from the
  `store_domains` table. Every SQL query has `store_id` in it, and cache and
  idempotency keys include the shop too.
- **Shop, language, country and currency are separate things.** One shop can sell to
  several countries in several languages.
- **Server counts everything.** Prices, totals, VAT, delivery and stock are always
  calculated by the API. Whatever the browser sends is not trusted. Money is stored
  as whole cents with a currency, percents as basis points.
- **Checkout can't create double orders.** A quote is a saved snapshot with a
  version. Making a quote or an order needs an idempotency key and runs in one
  transaction. Send the same request again and you get the same result back.
- **Webhook is not enough for payments.** When the payment provider sends a webhook,
  the API asks the provider itself what happened, and only then changes the order.
- **One catalog for all suppliers.** Suppliers send data in different formats,
  adapters turn it into one common format. Browsing and checkout work on our own
  data and never wait for a supplier.
- **How price is chosen.** If someone set the price by hand, that one wins.
  If not, we take the cheapest supplier offer that fits, add the shop markup, then
  add VAT of the country.
- **One order, many suppliers.** One customer order can turn into several supplier
  orders. Background jobs send them and follow them, and retry if something fails.
- **Everything important lives in PostgreSQL.** Redis only has the catalog cache and
  the job queue. Cache keys include shop, country, language and a counter from
  PostgreSQL, so to reset the cache we just bump the counter, no need to search keys.
- **Works the same with a big catalog.** Cursor pagination, jobs in small batches and
  indexed SQL, so memory and number of queries don't grow with the catalog.
- **Sessions.** Customers and staff have separate sessions, HttpOnly cookies with the
  `__Host-` prefix in production. Guests get a guest token per shop. An order status
  link has a token that can only read that one order.
- **Languages.** Website, emails and PDFs are in English, Estonian and Russian.
