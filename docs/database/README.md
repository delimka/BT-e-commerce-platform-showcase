# Database model

Made from the platform's PostgreSQL migrations (admin tables are left out).
111 tables, 164 foreign keys. Every column, default and delete rule is in
[`schema.dbml`](schema.dbml), you can open it in https://dbdiagram.io.

Tables are split into 7 groups. Each group has a short list of what every table is
for, and a diagram. In the diagram, tables of the group have their columns, and
tables from other groups show up without columns if a foreign key points to them.
`||--o{` means one-to-many (required), `|o--o{` one-to-many (optional), `--o|` one-to-one.

The diagrams here are small because GitHub decides their size.
**[Open them full screen](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html)**: zoom with the mouse wheel, drag to move, one group per tab.

## Domains

An arrow goes from a group to the group its foreign keys point to. The number is how many keys.

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#domains)

```mermaid
flowchart LR
  stores["Stores and markets (12)"]
  catalog["Catalog and pricing (22)"]
  suppliers["Suppliers (22)"]
  orders["Checkout, orders and payments (19)"]
  returns["Returns (8)"]
  customers["Customers and identity (19)"]
  search["Search indexing (9)"]
  catalog -->|2| customers
  catalog -->|8| stores
  catalog -->|1| suppliers
  customers -->|3| catalog
  customers -->|10| stores
  orders -->|2| catalog
  orders -->|5| customers
  orders -->|1| returns
  orders -->|9| stores
  orders -->|1| suppliers
  returns -->|2| catalog
  returns -->|5| customers
  returns -->|3| orders
  returns -->|6| stores
  stores -->|4| catalog
  stores -->|1| customers
  stores -->|1| returns
  stores -->|1| suppliers
  suppliers -->|2| catalog
  suppliers -->|5| customers
  suppliers -->|2| orders
  suppliers -->|7| stores
```

## Stores and markets

| Table | Purpose |
|---|---|
| `exchange_rates` | Currency rates we download every day. Used to convert prices from euro. |
| `store_categories` | Which categories a store shows, what they are called there and in what order. |
| `store_category_rules` | Rules that decide which category a product goes to in a store, based on words in the product type (and things like tester or gift set). |
| `store_delivery_markets` | Countries a store can ship to. |
| `store_domains` | Website addresses of a store. One of them is the main one. |
| `store_legal_market_readiness` | A checklist before a store can open in a country: legal, translations, payments, taxes, delivery, returns and so on. Someone has to review it. |
| `store_markets` | Countries a store sells in and which currency is used there. |
| `store_media` | Pictures uploaded for a store, like a logo or a banner. |
| `store_products` | Which products a store sells. Store can change the price, the URL or mark a product as featured. |
| `store_promotions` | Discounts in a store. Can be for a category, a brand or one product, and only for some dates. |
| `store_suppliers` | Which suppliers a store buys from and which one is tried first. |
| `stores` | The shops themselves: name, currency, languages, theme and settings. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#stores-and-markets)

```mermaid
erDiagram
  exchange_rates {
    text provider PK
    char_3 base_currency PK
    char_3 currency PK
    date rate_date PK
    numeric_20_10 units_per_eur
    timestamptz fetched_at
  }
  store_categories {
    uuid store_id PK, FK
    uuid category_id PK, FK
    boolean enabled
    text display_name "nullable"
    integer sort_order
    integer management_version
    text_array audiences
  }
  store_category_rules {
    uuid id PK
    uuid store_id FK
    uuid category_id FK
    uuid within_category_id FK "nullable"
    integer priority
    boolean tester "nullable"
    boolean gift_set "nullable"
    text_array type_terms
    boolean enabled
    timestamptz created_at
    timestamptz updated_at
  }
  store_delivery_markets {
    uuid store_id PK, FK
    char_2 country PK
    boolean enabled
  }
  store_domains {
    uuid id PK
    uuid store_id FK
    text hostname UK
    boolean is_primary
    timestamptz created_at
  }
  store_legal_market_readiness {
    uuid store_id PK, FK
    varchar_2 country PK, FK
    text policy_version FK
    boolean enabled
    boolean directs_activity
    boolean legal_ready
    boolean translations_ready
    boolean seller_ready
    boolean returns_ready
    boolean delivery_ready
    boolean payments_ready
    boolean tax_ready
    boolean products_ready
    boolean support_ready
    text evidence
    uuid reviewed_by FK "nullable"
    timestamptz reviewed_at
    integer revision
  }
  store_markets {
    uuid store_id PK, FK
    text country_code PK
    text currency_code
    boolean enabled
    boolean is_default
  }
  store_media {
    uuid id PK
    uuid store_id FK
    text purpose
    text content_type
    bytea bytes
    integer width
    integer height
    text sha256
    uuid created_by "nullable"
    timestamptz created_at
  }
  store_products {
    uuid store_id PK, FK
    uuid product_id PK, FK
    boolean enabled
    text slug_override "nullable"
    bigint price_override_minor "nullable"
    boolean featured
    jsonb metadata
    timestamptz created_at
    timestamptz updated_at
    integer management_version
    boolean has_image
  }
  store_promotions {
    uuid id PK
    uuid store_id FK
    text name
    text scope
    uuid category_id FK "nullable"
    text brand "nullable"
    uuid product_id FK "nullable"
    integer discount_bps
    timestamptz starts_at
    timestamptz ends_at
    boolean enabled
    integer management_version
    uuid created_by "nullable"
    timestamptz created_at
    timestamptz updated_at
  }
  store_suppliers {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    boolean enabled
    integer priority
    jsonb config
    integer management_version
    boolean warehouse_routing_enabled
  }
  stores {
    uuid id PK
    text key UK
    text name
    text status
    char_3 default_currency
    text default_locale
    jsonb theme
    jsonb config
    timestamptz created_at
    timestamptz updated_at
    text_array supported_locales
    integer management_version
  }
  auth_account_consents {
  }
  auth_account_deletion_intents {
  }
  auth_account_deletion_receipts {
  }
  auth_email_codes {
  }
  auth_mail_outbox {
  }
  auth_marketing_preferences {
  }
  auth_rate_limits {
  }
  auth_sessions {
  }
  auth_users {
  }
  catalog_content_import_jobs {
  }
  catalog_price_sort_keys {
  }
  catalog_price_sort_refreshes {
  }
  categories {
  }
  checkout_quotes {
  }
  checkout_rate_limits {
  }
  customer_addresses {
  }
  customer_shopping {
  }
  development_supplier_import_runs {
  }
  idempotency_keys {
  }
  merchandising_ai_runs {
  }
  order_cancellation_requests {
  }
  order_notifications {
  }
  order_payment_work {
  }
  order_shipments {
  }
  order_status_access {
  }
  orders {
  }
  pricing_profiles {
  }
  pricing_rules {
  }
  product_market_prices {
  }
  product_price_periods {
  }
  products {
  }
  return_case_photos {
  }
  return_cases {
  }
  return_policies {
  }
  return_product_facts {
  }
  return_public_declarations {
  }
  supplier_cart_validations {
  }
  supplier_delivery_policies {
  }
  supplier_import_jobs {
  }
  supplier_import_uploads {
  }
  supplier_integration_settings {
  }
  supplier_management_profiles {
  }
  suppliers {
  }
  auth_users |o--o{ store_legal_market_readiness : "reviewed_by"
  categories |o--o{ store_promotions : "category_id"
  categories ||--o{ store_categories : "category_id"
  products |o--o{ store_promotions : "product_id"
  products ||--o{ store_products : "product_id"
  return_policies ||--o{ store_legal_market_readiness : "store_id, policy_version"
  store_categories |o--o{ store_category_rules : "store_id, within_category_id"
  store_categories ||--o{ store_category_rules : "store_id, category_id"
  store_markets ||--o| store_legal_market_readiness : "store_id, country"
  store_products ||--o{ return_product_facts : "store_id, product_id"
  store_suppliers ||--o{ order_shipments : "store_id, supplier_id"
  store_suppliers ||--o{ supplier_delivery_policies : "store_id, supplier_id"
  store_suppliers ||--o{ supplier_import_jobs : "store_id, supplier_id"
  store_suppliers ||--o{ supplier_import_uploads : "store_id, supplier_id"
  store_suppliers ||--o| supplier_integration_settings : "store_id, supplier_id"
  store_suppliers ||--o| supplier_management_profiles : "store_id, supplier_id"
  stores |o--o{ auth_mail_outbox : "store_id"
  stores ||--o{ auth_account_consents : "accepted_store_id"
  stores ||--o{ auth_account_deletion_intents : "store_id"
  stores ||--o{ auth_account_deletion_receipts : "store_id"
  stores ||--o{ auth_email_codes : "store_id"
  stores ||--o{ auth_marketing_preferences : "updated_store_id"
  stores ||--o{ auth_rate_limits : "store_id"
  stores ||--o{ auth_sessions : "store_id"
  stores ||--o{ catalog_content_import_jobs : "store_id"
  stores ||--o{ catalog_price_sort_keys : "store_id"
  stores ||--o{ catalog_price_sort_refreshes : "store_id"
  stores ||--o{ checkout_quotes : "store_id"
  stores ||--o{ checkout_rate_limits : "store_id"
  stores ||--o{ customer_addresses : "store_id"
  stores ||--o{ customer_shopping : "store_id"
  stores ||--o{ development_supplier_import_runs : "store_id"
  stores ||--o{ idempotency_keys : "store_id"
  stores ||--o{ merchandising_ai_runs : "store_id"
  stores ||--o{ order_cancellation_requests : "store_id"
  stores ||--o{ order_notifications : "store_id"
  stores ||--o{ order_payment_work : "store_id"
  stores ||--o{ order_status_access : "store_id"
  stores ||--o{ orders : "store_id"
  stores ||--o{ pricing_profiles : "store_id"
  stores ||--o{ pricing_rules : "store_id"
  stores ||--o{ product_market_prices : "store_id"
  stores ||--o{ product_price_periods : "store_id"
  stores ||--o{ return_case_photos : "store_id"
  stores ||--o{ return_cases : "store_id"
  stores ||--o{ return_policies : "store_id"
  stores ||--o{ return_product_facts : "store_id"
  stores ||--o{ return_public_declarations : "store_id"
  stores ||--o{ store_categories : "store_id"
  stores ||--o{ store_delivery_markets : "store_id"
  stores ||--o{ store_domains : "store_id"
  stores ||--o{ store_markets : "store_id"
  stores ||--o{ store_media : "store_id"
  stores ||--o{ store_products : "store_id"
  stores ||--o{ store_promotions : "store_id"
  stores ||--o{ store_suppliers : "store_id"
  stores ||--o{ supplier_cart_validations : "store_id"
  suppliers ||--o{ store_suppliers : "supplier_id"
```

## Catalog and pricing

| Table | Purpose |
|---|---|
| `catalog_content_import_jobs` | When someone uploads a file with product texts, this keeps the file and how far the import got. A worker takes it with a lease. |
| `catalog_content_import_seen` | Rows already handled in an import, so the same row is not imported twice. |
| `catalog_price_sort_keys` | A ready price for every product, so sorting by price is fast. |
| `catalog_price_sort_refreshes` | When those ready prices were last recalculated. |
| `categories` | All categories and which category is inside which. |
| `category_translations` | Category names and SEO texts in other languages. |
| `merchandising_ai_runs` | Each time AI is asked to help with the catalog: what was asked, what came back and how much it cost. |
| `merchandising_ai_spend` | How much money AI cost each month. |
| `pricing_profiles` | Ready-made price settings (markup, fee, minimum profit) that a store can reuse. |
| `pricing_rules` | How much to add on top of the supplier price for some group of products. If several rules fit, priority decides. |
| `product_content` | Product name, description, brand and attributes for each language. |
| `product_market_prices` | What a product costs elsewhere on the market in a country, and where we saw that price. |
| `product_matching_backfill` | Where the background job that matches old products stopped, so it can continue later. |
| `product_media` | Product pictures. |
| `product_price_periods` | Old prices of a product and from when to when each price was valid. |
| `product_search_documents` | Cleaned up product name and brand, ready for search. |
| `product_translations` | Product names, descriptions and SEO texts in other languages. |
| `product_variant_translations` | Variant details (like size or colour) in other languages. |
| `product_variants` | Versions of a product you can actually buy, like different sizes. Has SKU and barcode. |
| `products` | The products themselves: name, brand, category, description. |
| `public_catalog_cache_buckets` | A counter for each part of the catalog cache. When it goes up, that part of the cache is old and gets rebuilt. |
| `public_catalog_cache_epoch` | One counter for the whole catalog cache. Bump it and all cache is old. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#catalog-and-pricing)

```mermaid
erDiagram
  catalog_content_import_jobs {
    uuid id PK
    uuid store_id FK
    uuid actor_id FK
    text name
    text digest
    bytea content "nullable"
    jsonb columns
    jsonb selected_columns
    text mode
    text status
    integer version
    integer cursor_row
    jsonb statistics
    jsonb issues
    text error_code "nullable"
    uuid lease_token "nullable"
    timestamptz lease_expires_at "nullable"
    timestamptz created_at
    timestamptz finished_at "nullable"
  }
  catalog_content_import_seen {
    uuid job_id PK, FK
    text mode PK
    text identifier PK
  }
  catalog_price_sort_keys {
    uuid store_id PK, FK
    text country PK
    uuid product_id PK, FK
    numeric amount
    timestamptz refreshed_at
    numeric compare_at "nullable"
  }
  catalog_price_sort_refreshes {
    uuid store_id PK, FK
    text country PK
    timestamptz completed_at
    integer products
  }
  categories {
    uuid id PK
    uuid parent_id FK "nullable"
    text slug UK
    text name
    timestamptz created_at
    timestamptz updated_at
    text content_locale "nullable"
    text seo_status
  }
  category_translations {
    uuid category_id PK, FK
    text locale PK
    text name "nullable"
    text seo_title "nullable"
    text seo_description "nullable"
    text translation_status
    timestamptz created_at
    timestamptz updated_at
  }
  merchandising_ai_runs {
    uuid id PK
    uuid store_id FK
    uuid actor_id FK
    text provider
    text model
    jsonb request
    text status
    jsonb result "nullable"
    text error_code "nullable"
    bigint cost_micros
    integer attempts
    uuid lease_token "nullable"
    timestamptz lease_expires_at "nullable"
    timestamptz created_at
    timestamptz finished_at "nullable"
    timestamptz published_at "nullable"
  }
  merchandising_ai_spend {
    date month PK
    bigint cost_micros
  }
  pricing_profiles {
    uuid id PK
    uuid store_id FK
    text name
    integer markup_bps
    bigint fixed_fee_minor
    bigint min_margin_minor
    integer market_discount_bps "nullable"
    boolean highlight
    boolean enabled
    integer management_version
    timestamptz created_at
    timestamptz updated_at
  }
  pricing_rules {
    uuid id PK
    uuid store_id FK
    text scope_type
    uuid scope_id "nullable"
    integer markup_bps
    bigint fixed_fee_minor
    bigint min_margin_minor
    integer priority
    boolean enabled
    timestamptz created_at
    timestamptz updated_at
    integer management_version
    uuid profile_id FK "nullable"
  }
  product_content {
    text content_key PK
    text locale PK
    text name "nullable"
    text description "nullable"
    text brand "nullable"
    jsonb attributes
    timestamptz updated_at
  }
  product_market_prices {
    uuid store_id PK, FK
    uuid product_id PK, FK
    text country PK
    bigint amount_minor
    char_3 currency
    jsonb sources
    timestamptz observed_at
    uuid run_id "nullable"
  }
  product_matching_backfill {
    text entity PK
    uuid cursor "nullable"
    boolean complete
  }
  product_media {
    uuid id PK
    uuid product_id FK
    uuid variant_id FK "nullable"
    text source_url
    text cached_url "nullable"
    text alt_text "nullable"
    integer sort_order
    uuid source_supplier_id FK "nullable"
    timestamptz created_at
  }
  product_price_periods {
    uuid store_id PK, FK
    text country PK
    uuid product_id PK, FK
    timestamptz started_at PK
    timestamptz ended_at "nullable"
    numeric amount
  }
  product_search_documents {
    uuid product_id PK, FK
    text locale PK
    text normalized_name
    text normalized_brand
    tsvector document "nullable"
  }
  product_translations {
    uuid product_id PK, FK
    text locale PK
    text name "nullable"
    text description "nullable"
    text seo_title "nullable"
    text seo_description "nullable"
    text translation_status
    timestamptz created_at
    timestamptz updated_at
  }
  product_variant_translations {
    uuid variant_id PK, FK
    text locale PK
    jsonb attributes
    timestamptz updated_at
  }
  product_variants {
    uuid id PK
    uuid product_id FK
    text sku "nullable"
    text ean "nullable"
    text title "nullable"
    jsonb attributes
    timestamptz created_at
    timestamptz updated_at
    text gtin_normalized "nullable"
  }
  products {
    uuid id PK
    uuid category_id FK "nullable"
    text slug UK
    text name
    text brand "nullable"
    text description "nullable"
    text status
    timestamptz created_at
    timestamptz updated_at
    text content_locale "nullable"
    text seo_status
    text audience "nullable"
    boolean has_image
  }
  public_catalog_cache_buckets {
    smallint bucket PK
    bigint revision
    xid8 changed_in "nullable"
  }
  public_catalog_cache_epoch {
    boolean singleton PK
    uuid epoch
    bigint revision
    xid8 changed_in "nullable"
  }
  auth_users {
  }
  customer_cart_items {
  }
  customer_wishlist_items {
  }
  development_supplier_import_runs {
  }
  order_items {
  }
  return_product_facts {
  }
  store_categories {
  }
  store_products {
  }
  store_promotions {
  }
  stores {
  }
  supplier_products {
  }
  suppliers {
  }
  auth_users ||--o{ catalog_content_import_jobs : "actor_id"
  auth_users ||--o{ merchandising_ai_runs : "actor_id"
  catalog_content_import_jobs ||--o{ catalog_content_import_seen : "job_id"
  categories |o--o{ categories : "parent_id"
  categories |o--o{ products : "category_id"
  categories |o--o{ store_promotions : "category_id"
  categories ||--o{ category_translations : "category_id"
  categories ||--o{ development_supplier_import_runs : "category_id"
  categories ||--o{ store_categories : "category_id"
  pricing_profiles |o--o{ pricing_rules : "store_id, profile_id"
  product_variants |o--o{ order_items : "variant_id"
  product_variants |o--o{ product_media : "variant_id"
  product_variants |o--o{ return_product_facts : "variant_id"
  product_variants |o--o{ supplier_products : "variant_id"
  product_variants ||--o{ customer_cart_items : "product_id, variant_id"
  product_variants ||--o{ product_variant_translations : "variant_id"
  products |o--o{ order_items : "product_id"
  products |o--o{ store_promotions : "product_id"
  products ||--o{ catalog_price_sort_keys : "product_id"
  products ||--o{ customer_cart_items : "product_id"
  products ||--o{ customer_wishlist_items : "product_id"
  products ||--o{ product_market_prices : "product_id"
  products ||--o{ product_media : "product_id"
  products ||--o{ product_price_periods : "product_id"
  products ||--o{ product_search_documents : "product_id"
  products ||--o{ product_translations : "product_id"
  products ||--o{ product_variants : "product_id"
  products ||--o{ return_product_facts : "product_id"
  products ||--o{ store_products : "product_id"
  stores ||--o{ catalog_content_import_jobs : "store_id"
  stores ||--o{ catalog_price_sort_keys : "store_id"
  stores ||--o{ catalog_price_sort_refreshes : "store_id"
  stores ||--o{ merchandising_ai_runs : "store_id"
  stores ||--o{ pricing_profiles : "store_id"
  stores ||--o{ pricing_rules : "store_id"
  stores ||--o{ product_market_prices : "store_id"
  stores ||--o{ product_price_periods : "store_id"
  suppliers |o--o{ product_media : "source_supplier_id"
```

## Suppliers

| Table | Purpose |
|---|---|
| `development_supplier_import_runs` | Test imports of supplier products, used only during development. |
| `supplier_cart_validations` | Result of checking a cart with suppliers (is it still in stock, did something change), and if the shopper saw it. |
| `supplier_catalog_checkpoints` | Watermark of the last supplier sync, so next time we only get what changed. |
| `supplier_country_coverage` | Which countries (and which postcodes) a supplier ships to and from which warehouse. |
| `supplier_coverage_exceptions` | Exceptions to the countries above, for example one product that can not go there. |
| `supplier_data_health` | When we last tried to get data from a supplier, and if it worked. |
| `supplier_delivery_policies` | How a supplier ships to a country: price, tax, how many days. |
| `supplier_dispatch_locations` | Supplier warehouses and in which country they are. |
| `supplier_import_errors` | Rows that failed during a supplier import and why. |
| `supplier_import_jobs` | Supplier imports (from API or from a file): settings, status, numbers. |
| `supplier_import_uploads` | Files uploaded for supplier imports. |
| `supplier_integration_history` | Old versions of supplier connection settings, so you can see who changed what. |
| `supplier_integration_settings` | Current supplier connection settings and when the next sync should run. |
| `supplier_management_profiles` | Supplier profile info for a store, with versions. |
| `supplier_offer_observations` | When we last checked a supplier offer, when it last changed and if the check failed. |
| `supplier_offers` | What the supplier charges us for a product and how many they have. |
| `supplier_orders` | Orders we send to a supplier and their status. |
| `supplier_products` | Products as the supplier sees them, and which of our products they match. |
| `supplier_profile_history` | Old versions of supplier profiles and what changed. |
| `supplier_sync_runs` | Each sync with a supplier: what step it is on, how many items it saw and changed, errors. |
| `supplier_warehouse_stock` | How many pieces of a product are in each supplier warehouse. |
| `suppliers` | The suppliers themselves: name, how we connect to them, what they support. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#suppliers)

```mermaid
erDiagram
  development_supplier_import_runs {
    uuid id PK
    uuid supplier_id FK
    uuid source_run_id FK
    uuid store_id FK
    uuid category_id FK
    text mode
    text config_key
    uuid cursor "nullable"
    integer checkpoint_version
    integer processed
    integer linked
    integer created
    text status
    uuid lease_token "nullable"
    timestamptz lease_expires_at "nullable"
    timestamptz created_at
  }
  supplier_cart_validations {
    uuid store_id PK, FK
    text owner_hash PK
    text fingerprint PK
    text status
    jsonb result "nullable"
    boolean acknowledged
    timestamptz created_at
    timestamptz updated_at
  }
  supplier_catalog_checkpoints {
    uuid supplier_id PK, FK
    text source_key PK
    text watermark
    timestamptz completed_at
  }
  supplier_country_coverage {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    uuid id PK
    char_2 country
    text support
    boolean enabled
    uuid location_id FK "nullable"
    text service
    text policy_reference
    jsonb evidence
    text_array postal_prefixes
    text_array excluded_postal_prefixes
  }
  supplier_coverage_exceptions {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    uuid coverage_id PK, FK
    text kind PK
    uuid resource_id PK
    text effect
  }
  supplier_data_health {
    uuid supplier_id PK, FK
    timestamptz last_attempt "nullable"
    timestamptz last_success "nullable"
    timestamptz last_failure "nullable"
    text outcome "nullable"
  }
  supplier_delivery_policies {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    text country PK
    text currency
    text method
    jsonb labels
    bigint shipping_minor
    integer tax_basis_points
    text tax_semantics
    text reference
    text fulfillment
    boolean enabled
    timestamptz updated_at
    boolean test_only
    integer units_per_parcel "nullable"
    integer minimum_days "nullable"
    integer maximum_days "nullable"
  }
  supplier_dispatch_locations {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    uuid id PK
    text name
    char_2 country "nullable"
    jsonb warehouse "nullable"
  }
  supplier_import_errors {
    uuid job_id PK, FK
    integer record_index PK
    text external_id "nullable"
    text code
  }
  supplier_import_jobs {
    uuid id PK
    uuid store_id FK
    uuid supplier_id FK
    uuid operation_id
    text source
    uuid upload_id FK "nullable"
    boolean preview
    jsonb configuration
    integer config_version
    text status
    uuid provider_run_id FK "nullable"
    jsonb statistics
    text error_code "nullable"
    timestamptz started_at "nullable"
    timestamptz finished_at "nullable"
    timestamptz heartbeat_at "nullable"
    uuid created_by FK "nullable"
    timestamptz created_at
  }
  supplier_import_uploads {
    uuid id PK
    uuid store_id FK
    uuid supplier_id FK
    text name
    text digest
    bytea content
    uuid created_by FK "nullable"
    timestamptz created_at
  }
  supplier_integration_history {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    integer version PK
    uuid actor_id FK "nullable"
    jsonb configuration
    timestamptz created_at
  }
  supplier_integration_settings {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    integer version
    jsonb configuration
    timestamptz next_sync_at "nullable"
    uuid updated_by FK "nullable"
    timestamptz updated_at
    timestamptz last_scheduled_at "nullable"
  }
  supplier_management_profiles {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    integer version
    jsonb document
    timestamptz updated_at
  }
  supplier_offer_observations {
    uuid offer_id PK, FK
    text kind PK
    timestamptz observed_at "nullable"
    timestamptz value_changed_at "nullable"
    timestamptz supplier_timestamp "nullable"
    timestamptz last_attempt_at
    timestamptz last_failed_at "nullable"
    text source
    text verification
  }
  supplier_offers {
    uuid id PK
    uuid supplier_product_id FK, UK
    bigint cost_minor
    char_3 currency
    integer stock_quantity "nullable"
    boolean available
    timestamptz updated_at
  }
  supplier_orders {
    uuid id PK
    uuid order_id FK
    uuid supplier_id FK
    text external_order_id "nullable"
    text status
    timestamptz created_at
    timestamptz updated_at
    uuid shipment_id FK "nullable"
  }
  supplier_products {
    uuid id PK
    uuid supplier_id FK
    uuid variant_id FK "nullable"
    text external_id
    text external_sku "nullable"
    jsonb raw_metadata
    timestamptz last_seen_at
    text ean "nullable"
    text gtin_normalized "nullable"
    text name "nullable"
    text description "nullable"
    text brand "nullable"
    text category_code "nullable"
    text image_url "nullable"
    timestamptz supplier_updated_at "nullable"
    text identifier_issue "nullable"
    text matching_status
    text matching_provenance
    text matching_reason "nullable"
    boolean warehouse_stock_known
  }
  supplier_profile_history {
    uuid store_id PK, FK
    uuid supplier_id PK, FK
    integer version PK
    uuid actor_id FK
    timestamptz created_at
    text_array changed_fields
    jsonb snapshot
  }
  supplier_sync_runs {
    uuid id PK
    uuid supplier_id FK
    text sync_type
    text status
    text cursor "nullable"
    integer items_seen
    integer items_changed
    text error_code "nullable"
    text error_message "nullable"
    timestamptz started_at "nullable"
    timestamptz finished_at "nullable"
    timestamptz created_at
    text catalog_mode
    timestamptz updated_since "nullable"
    integer invalid_items
    timestamptz heartbeat_at "nullable"
    uuid lease_token "nullable"
    timestamptz lease_expires_at "nullable"
    text catalog_phase
    integer checkpoint_version
    integer page_size
    text resume_key "nullable"
    timestamptz resume_expires_at "nullable"
    uuid reconciliation_cursor "nullable"
    integer reconciled_offers
  }
  supplier_warehouse_stock {
    uuid supplier_product_id PK, FK
    text warehouse_code PK
    integer quantity
    timestamptz observed_at
  }
  suppliers {
    uuid id PK
    text key UK
    text name
    boolean enabled
    text integration_kind
    jsonb capabilities
    jsonb config
    text secret_ref "nullable"
    timestamptz created_at
    timestamptz updated_at
    boolean refresh_enabled
  }
  auth_users {
  }
  categories {
  }
  order_items {
  }
  order_shipments {
  }
  orders {
  }
  product_media {
  }
  product_variants {
  }
  store_suppliers {
  }
  stores {
  }
  auth_users |o--o{ supplier_import_jobs : "created_by"
  auth_users |o--o{ supplier_import_uploads : "created_by"
  auth_users |o--o{ supplier_integration_history : "actor_id"
  auth_users |o--o{ supplier_integration_settings : "updated_by"
  auth_users ||--o{ supplier_profile_history : "actor_id"
  categories ||--o{ development_supplier_import_runs : "category_id"
  order_shipments |o--o{ supplier_orders : "shipment_id"
  orders ||--o{ supplier_orders : "order_id"
  product_variants |o--o{ supplier_products : "variant_id"
  store_suppliers ||--o{ supplier_delivery_policies : "store_id, supplier_id"
  store_suppliers ||--o{ supplier_import_jobs : "store_id, supplier_id"
  store_suppliers ||--o{ supplier_import_uploads : "store_id, supplier_id"
  store_suppliers ||--o| supplier_integration_settings : "store_id, supplier_id"
  store_suppliers ||--o| supplier_management_profiles : "store_id, supplier_id"
  stores ||--o{ development_supplier_import_runs : "store_id"
  stores ||--o{ supplier_cart_validations : "store_id"
  supplier_country_coverage ||--o{ supplier_coverage_exceptions : "store_id, supplier_id, coverage_id"
  supplier_dispatch_locations |o--o{ supplier_country_coverage : "store_id, supplier_id, location_id"
  supplier_import_jobs ||--o{ supplier_import_errors : "job_id"
  supplier_import_uploads |o--o{ supplier_import_jobs : "upload_id"
  supplier_integration_settings ||--o{ supplier_integration_history : "store_id, supplier_id"
  supplier_management_profiles ||--o{ supplier_country_coverage : "store_id, supplier_id"
  supplier_management_profiles ||--o{ supplier_dispatch_locations : "store_id, supplier_id"
  supplier_management_profiles ||--o{ supplier_profile_history : "store_id, supplier_id"
  supplier_offers |o--o{ order_items : "supplier_offer_id"
  supplier_offers ||--o{ supplier_offer_observations : "offer_id"
  supplier_products ||--o{ supplier_warehouse_stock : "supplier_product_id"
  supplier_products ||--o| supplier_offers : "supplier_product_id"
  supplier_sync_runs |o--o{ supplier_import_jobs : "provider_run_id"
  supplier_sync_runs ||--o{ development_supplier_import_runs : "source_run_id"
  suppliers |o--o{ product_media : "source_supplier_id"
  suppliers ||--o{ development_supplier_import_runs : "supplier_id"
  suppliers ||--o{ store_suppliers : "supplier_id"
  suppliers ||--o{ supplier_catalog_checkpoints : "supplier_id"
  suppliers ||--o{ supplier_orders : "supplier_id"
  suppliers ||--o{ supplier_products : "supplier_id"
  suppliers ||--o{ supplier_sync_runs : "supplier_id"
  suppliers ||--o| supplier_data_health : "supplier_id"
```

## Checkout, orders and payments

| Table | Purpose |
|---|---|
| `checkout_quotes` | A saved checkout with final prices. It expires after some time. |
| `checkout_rate_limits` | Counts checkout tries so nobody can spam it. |
| `credit_note_sequences` | Last credit note number for each company and year, so numbers go in order. |
| `idempotency_keys` | Idempotency keys. Remembers answers to requests, so if the same request comes twice (double click) the order is not made twice. |
| `invoice_sequences` | Last invoice number for each company and year, so numbers go in order. |
| `order_cancellation_requests` | When a customer asks to cancel an order. |
| `order_credit_notes` | Credit notes (money back documents) for an order, with PDF. |
| `order_events` | Everything that happened with an order, step by step. Never edited, only added. |
| `order_fulfillment_drafts` | What the operator confirmed to send to the fulfilment provider. Once confirmed, it does not change. |
| `order_fulfillment_provider_log` | Log of what we sent to the fulfilment provider and what it answered, without private data. Only for debugging. |
| `order_invoices` | Invoices for an order, with PDF. |
| `order_items` | What is in the order: product, how many, price. |
| `order_notifications` | Emails about an order that need to be sent. Retries if sending fails, with a lease. |
| `order_payment_work` | Things to do after an order is paid, like sending the email. Retries, with a lease. |
| `order_shipments` | Parcels of an order: from which warehouse, shipping price, delivery days, tracking number. |
| `order_status_access` | Secret links to see order status without logging in. |
| `orders` | The orders: who ordered, status, totals, address and contact. |
| `payment_attempts` | Each try to pay for an order and how it went. |
| `payment_events` | Messages from the payment provider about a payment. Each one is handled only once. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#checkout-orders-and-payments)

```mermaid
erDiagram
  checkout_quotes {
    uuid id PK
    uuid store_id FK
    char_64 guest_hash
    integer version
    jsonb snapshot
    jsonb routing
    timestamptz expires_at
    timestamptz created_at
  }
  checkout_rate_limits {
    uuid store_id PK, FK
    char_64 actor_hash PK
    timestamptz window_start PK
    integer count
  }
  credit_note_sequences {
    text issuer_registration PK
    integer year PK
    bigint last_number
  }
  idempotency_keys {
    uuid store_id PK, FK
    text scope PK
    text key PK
    text request_hash
    integer response_status "nullable"
    jsonb response_body "nullable"
    timestamptz expires_at
    timestamptz created_at
  }
  invoice_sequences {
    text issuer_registration PK
    integer year PK
    bigint last_number
  }
  order_cancellation_requests {
    uuid store_id PK, FK
    uuid order_id PK, FK
    timestamptz requested_at
    text status
  }
  order_credit_notes {
    uuid id PK
    uuid store_id FK
    uuid order_id FK
    uuid invoice_id FK
    text issuer_registration
    text number
    timestamptz issued_at
    uuid issued_by FK "nullable"
    bigint gross_minor
    jsonb snapshot
    bytea pdf
    timestamptz purge_after
  }
  order_events {
    bigint id PK
    uuid store_id FK
    uuid order_id FK
    text kind
    text from_status "nullable"
    text to_status
    text reference "nullable"
    timestamptz created_at
  }
  order_fulfillment_drafts {
    uuid id PK
    uuid store_id FK
    uuid order_id FK
    text kind
    uuid target_id
    integer version
    text status
    jsonb details
    jsonb items
    jsonb quote "nullable"
    text external_order_id "nullable"
    text environment "nullable"
    text credential_fingerprint "nullable"
    text error_code "nullable"
    uuid confirmed_by FK "nullable"
    timestamptz confirmed_at "nullable"
    timestamptz created_at
    timestamptz updated_at
  }
  order_fulfillment_provider_log {
    bigint id PK
    uuid store_id FK
    uuid order_id FK
    uuid draft_id FK
    text action
    text provider
    text method
    text endpoint
    text request_body "nullable"
    integer http_status "nullable"
    integer duration_ms
    text response_body "nullable"
    text error "nullable"
    uuid actor_id FK "nullable"
    timestamptz created_at
  }
  order_invoices {
    uuid id PK
    uuid store_id FK
    uuid order_id FK
    text issuer_registration
    text number
    timestamptz issued_at
    uuid issued_by FK "nullable"
    jsonb snapshot "nullable"
    bytea pdf "nullable"
    timestamptz purge_after
    timestamptz content_erased_at "nullable"
  }
  order_items {
    uuid id PK
    uuid order_id FK
    uuid variant_id FK "nullable"
    uuid supplier_offer_id FK "nullable"
    text product_name
    integer quantity
    bigint unit_price_minor "nullable"
    bigint line_total_minor "nullable"
    uuid product_id FK "nullable"
    text sku_snapshot "nullable"
    char_3 currency "nullable"
    jsonb item_snapshot "nullable"
  }
  order_notifications {
    uuid id PK
    uuid store_id FK
    uuid order_id FK
    text kind
    text event_key
    timestamptz created_at
    timestamptz enqueued_at "nullable"
    timestamptz cancelled_at "nullable"
    integer attempts
    timestamptz available_at
    timestamptz lease_until "nullable"
  }
  order_payment_work {
    uuid store_id FK
    uuid order_id PK, FK
    timestamptz mail_enqueued_at "nullable"
    timestamptz lease_until "nullable"
    integer attempts
    timestamptz next_attempt_at
    timestamptz created_at
  }
  order_shipments {
    uuid id PK
    uuid store_id FK
    uuid order_id FK
    uuid supplier_id FK
    text group_key
    uuid warehouse_id "nullable"
    jsonb warehouse_snapshot "nullable"
    jsonb carrier_snapshot
    jsonb allocations
    bigint shipping_minor
    char_3 currency
    integer minimum_days "nullable"
    integer maximum_days "nullable"
    text status
    text tracking_number "nullable"
    integer version
    timestamptz created_at
    timestamptz updated_at
    text tracking_url "nullable"
  }
  order_status_access {
    uuid store_id PK, FK
    uuid order_id PK, FK
    text token_hash PK
    timestamptz expires_at
  }
  orders {
    uuid id PK
    uuid store_id FK
    uuid customer_id FK "nullable"
    text status
    char_3 currency
    bigint subtotal_minor "nullable"
    bigint shipping_minor "nullable"
    bigint total_minor "nullable"
    timestamptz created_at
    timestamptz updated_at
    text order_reference "nullable"
    char_64 guest_hash "nullable"
    char_2 market_country "nullable"
    jsonb contact_snapshot "nullable"
    jsonb address_snapshot "nullable"
    jsonb quotation_snapshot "nullable"
    uuid quote_id FK "nullable"
    integer quote_version "nullable"
    timestamptz quote_expires_at "nullable"
    bigint tax_minor "nullable"
    bigint amount_paid_minor "nullable"
    text mode
    text return_policy_version FK "nullable"
    jsonb checkout_cart_snapshot
    timestamptz cart_settled_at "nullable"
    jsonb legal_snapshot "nullable"
    timestamptz customer_committed_at "nullable"
    timestamptz document_hold_until "nullable"
    text document_hold_reason "nullable"
  }
  payment_attempts {
    uuid id PK
    uuid store_id FK
    uuid order_id FK
    text provider
    text external_reference "nullable"
    text idempotency_key
    text status
    bigint amount_minor
    char_3 currency
    text redirect_url "nullable"
    text mode
    timestamptz created_at
    timestamptz updated_at
    jsonb method_choice "nullable"
    uuid provider_order_id "nullable"
    timestamptz session_lease_until "nullable"
    timestamptz reconciled_at "nullable"
    jsonb legal_snapshot "nullable"
  }
  payment_events {
    bigint id PK
    uuid store_id FK
    uuid attempt_id FK
    text provider
    text provider_event_id
    text event_type
    char_64 event_hash
    text processing_result
    bigint amount_minor
    char_3 currency
    timestamptz created_at
  }
  auth_users {
  }
  customers {
  }
  product_variants {
  }
  products {
  }
  return_cases {
  }
  return_policies {
  }
  return_public_declarations {
  }
  store_suppliers {
  }
  stores {
  }
  supplier_offers {
  }
  supplier_orders {
  }
  auth_users |o--o{ order_credit_notes : "issued_by"
  auth_users |o--o{ order_fulfillment_drafts : "confirmed_by"
  auth_users |o--o{ order_fulfillment_provider_log : "actor_id"
  auth_users |o--o{ order_invoices : "issued_by"
  checkout_quotes |o--o{ orders : "store_id, quote_id"
  customers |o--o{ orders : "customer_id"
  order_fulfillment_drafts ||--o{ order_fulfillment_provider_log : "draft_id"
  order_invoices ||--o{ order_credit_notes : "invoice_id"
  order_shipments |o--o{ supplier_orders : "shipment_id"
  orders |o--o{ return_public_declarations : "store_id, matched_order_id"
  orders ||--o{ order_credit_notes : "store_id, order_id"
  orders ||--o{ order_events : "store_id, order_id"
  orders ||--o{ order_fulfillment_drafts : "store_id, order_id"
  orders ||--o{ order_fulfillment_provider_log : "store_id, order_id"
  orders ||--o{ order_items : "order_id"
  orders ||--o{ order_notifications : "order_id"
  orders ||--o{ order_notifications : "store_id, order_id"
  orders ||--o{ order_shipments : "store_id, order_id"
  orders ||--o{ order_status_access : "order_id"
  orders ||--o{ payment_attempts : "store_id, order_id"
  orders ||--o{ return_cases : "order_id"
  orders ||--o{ return_cases : "store_id, order_id"
  orders ||--o{ supplier_orders : "order_id"
  orders ||--o| order_cancellation_requests : "store_id, order_id"
  orders ||--o| order_invoices : "store_id, order_id"
  orders ||--o| order_payment_work : "order_id"
  payment_attempts ||--o{ payment_events : "store_id, attempt_id"
  product_variants |o--o{ order_items : "variant_id"
  products |o--o{ order_items : "product_id"
  return_policies |o--o{ orders : "store_id, return_policy_version"
  store_suppliers ||--o{ order_shipments : "store_id, supplier_id"
  stores ||--o{ checkout_quotes : "store_id"
  stores ||--o{ checkout_rate_limits : "store_id"
  stores ||--o{ idempotency_keys : "store_id"
  stores ||--o{ order_cancellation_requests : "store_id"
  stores ||--o{ order_notifications : "store_id"
  stores ||--o{ order_payment_work : "store_id"
  stores ||--o{ order_status_access : "store_id"
  stores ||--o{ orders : "store_id"
  supplier_offers |o--o{ order_items : "supplier_offer_id"
```

## Returns

| Table | Purpose |
|---|---|
| `return_case_events` | Everything that happened in a return, step by step, with notes. |
| `return_case_photos` | Photos the customer added to a return. |
| `return_cases` | Returns: which order, which items, why, status and the deadlines. |
| `return_operations` | Makes sure the same return is not created twice if the customer submits it again. |
| `return_policies` | Return rules of a store, with versions. Need approval before they go live. |
| `return_policy_events` | History of changes to the return rules. |
| `return_product_facts` | Why a product can not be returned by law, like a broken hygiene seal or made to order. |
| `return_public_declarations` | Return requests sent through the public form without login. We try to find the order for them. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#returns)

```mermaid
erDiagram
  return_case_events {
    bigint id PK
    uuid case_id FK
    uuid actor_id FK "nullable"
    timestamptz created_at
    text status
    text note
    boolean internal
    uuid operation_id
  }
  return_case_photos {
    uuid id PK
    uuid store_id FK
    uuid case_id FK
    text content_type
    bytea bytes
    integer width
    integer height
    text sha256
    timestamptz created_at
  }
  return_cases {
    uuid id PK
    text reference UK
    uuid store_id FK
    uuid order_id FK
    uuid user_id FK "nullable"
    text kind
    text status
    timestamptz submitted_at
    timestamptz response_due_at
    text policy_version FK "nullable"
    text policy_state
    jsonb declaration
    text description
    jsonb items
    uuid operation_id
    char_64 digest
    integer version
    text instructions
    text outcome "nullable"
    timestamptz goods_received_at "nullable"
    text acknowledgement
    text reason_code "nullable"
    jsonb legal_assessment "nullable"
  }
  return_operations {
    uuid store_id PK, FK
    uuid order_id PK, FK
    uuid operation_id PK
    uuid case_id FK
  }
  return_policies {
    uuid store_id PK, FK
    text version PK
    text state
    text profile
    text return_shipping
    text contact_email "nullable"
    text instructions
    boolean legal_approved
    boolean operations_approved
    uuid created_by FK "nullable"
    timestamptz created_at
    varchar_2 jurisdiction "nullable"
    text rule_version "nullable"
    text terms_version "nullable"
    timestamptz effective_from "nullable"
    timestamptz effective_until "nullable"
    jsonb documents "nullable"
    jsonb seller_snapshot "nullable"
    text approval_evidence
    integer workflow_revision
    boolean preview_only
    timestamptz published_at "nullable"
    jsonb public_change_summary "nullable"
    timestamptz document_retired_at "nullable"
    timestamptz documents_erased_at "nullable"
  }
  return_policy_events {
    bigint id PK
    uuid store_id FK
    text policy_version FK
    text state
    uuid actor_id FK "nullable"
    text evidence
    timestamptz created_at
    uuid operation_id
  }
  return_product_facts {
    uuid store_id PK, FK
    uuid product_id PK, FK
    boolean seal_present
    boolean unsuitable_for_hygiene
    text provenance
    uuid reviewed_by FK "nullable"
    timestamptz reviewed_at
    uuid variant_id FK "nullable"
    text variant_key PK
    text exception_category
    text seal_type "nullable"
    timestamptz source_recorded_at "nullable"
    boolean individual_specification
    jsonb disclosures "nullable"
  }
  return_public_declarations {
    uuid id PK
    text reference UK
    uuid store_id FK
    uuid matched_order_id FK "nullable"
    uuid operation_id
    char_64 digest
    text name
    text email
    text order_reference
    text goods
    text declaration
    text locale
    timestamptz submitted_at
    text acknowledgement
  }
  auth_users {
  }
  orders {
  }
  product_variants {
  }
  products {
  }
  store_legal_market_readiness {
  }
  store_products {
  }
  stores {
  }
  auth_users |o--o{ return_case_events : "actor_id"
  auth_users |o--o{ return_cases : "user_id"
  auth_users |o--o{ return_policies : "created_by"
  auth_users |o--o{ return_policy_events : "actor_id"
  auth_users |o--o{ return_product_facts : "reviewed_by"
  orders |o--o{ return_public_declarations : "store_id, matched_order_id"
  orders ||--o{ return_cases : "order_id"
  orders ||--o{ return_cases : "store_id, order_id"
  product_variants |o--o{ return_product_facts : "variant_id"
  products ||--o{ return_product_facts : "product_id"
  return_cases ||--o{ return_case_events : "case_id"
  return_cases ||--o{ return_case_photos : "case_id"
  return_cases ||--o{ return_operations : "store_id, order_id, case_id"
  return_policies |o--o{ orders : "store_id, return_policy_version"
  return_policies |o--o{ return_cases : "store_id, policy_version"
  return_policies ||--o{ return_policy_events : "store_id, policy_version"
  return_policies ||--o{ store_legal_market_readiness : "store_id, policy_version"
  store_products ||--o{ return_product_facts : "store_id, product_id"
  stores ||--o{ return_case_photos : "store_id"
  stores ||--o{ return_cases : "store_id"
  stores ||--o{ return_policies : "store_id"
  stores ||--o{ return_product_facts : "store_id"
  stores ||--o{ return_public_declarations : "store_id"
```

## Customers and identity

| Table | Purpose |
|---|---|
| `auth_account_consents` | Which version of terms and privacy policy a user agreed to, and when. |
| `auth_account_deletion_intents` | When a user asks to delete their account. They need to confirm it first. |
| `auth_account_deletion_receipts` | Proof that an account was deleted. Kept for a short time. |
| `auth_accounts` | How a user logs in: with Google (or other) or with a password. |
| `auth_email_codes` | Codes sent by email to log in or confirm email. They expire. |
| `auth_email_consumption` | Email links that were already used, so they can not be used again. |
| `auth_mail_outbox` | Outbox of login emails waiting to be sent. Content is encrypted, the mail worker takes them with a lease. |
| `auth_marketing_preferences` | If the user wants marketing emails or not. |
| `auth_rate_limits` | Counts login tries so nobody can guess passwords or spam codes. |
| `auth_sessions` | Who is logged in right now, on which device and until when. |
| `auth_test_mail` | In tests, login emails are saved here instead of being sent. |
| `auth_users` | User accounts: name, email and if the email is confirmed. |
| `auth_verifications` | Temporary confirmation values, like for email check. They expire. |
| `customer_addresses` | Addresses the customer saved. |
| `customer_cart_items` | What is in the customer's cart. |
| `customer_shopping` | Holds the customer's cart and wishlist in one store, with a version number. |
| `customer_shopping_receipts` | Idempotency receipts for cart and wishlist changes, so a double click does not add things twice. |
| `customer_wishlist_items` | Products the customer saved for later. |
| `customers` | Customer profile: email, phone, language. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#customers-and-identity)

```mermaid
erDiagram
  auth_account_consents {
    uuid user_id PK, FK
    text terms_version PK
    text privacy_version PK
    timestamptz accepted_at
    uuid accepted_store_id FK
  }
  auth_account_deletion_intents {
    char_64 intent_hash PK
    uuid user_id FK, UK
    uuid store_id FK
    text origin
    uuid session_id
    text method
    text google_account_id "nullable"
    char_64 oauth_state_hash "nullable"
    uuid verified_session_id "nullable"
    timestamptz verified_at "nullable"
    timestamptz expires_at
    timestamptz created_at
    text provider_id
  }
  auth_account_deletion_receipts {
    char_64 intent_hash PK
    uuid store_id FK
    text origin
    timestamptz completed_at
    timestamptz expires_at
  }
  auth_accounts {
    uuid id PK
    uuid user_id FK
    text provider_id
    text account_id
    text access_token "nullable"
    text refresh_token "nullable"
    text id_token "nullable"
    timestamptz access_token_expires_at "nullable"
    timestamptz refresh_token_expires_at "nullable"
    text scope "nullable"
    text password "nullable"
    timestamptz created_at
    timestamptz updated_at
  }
  auth_email_codes {
    uuid store_id PK, FK
    char_64 email_hash PK
    char_64 code_hash
    text token_ciphertext "nullable"
    timestamptz expires_at
    integer attempts
    timestamptz consumed_at "nullable"
  }
  auth_email_consumption {
    char_64 token_hash PK
    timestamptz expires_at
    timestamptz consumed_at "nullable"
  }
  auth_mail_outbox {
    uuid id PK
    text payload_ciphertext "nullable"
    text state
    integer attempts
    timestamptz available_at
    timestamptz lease_until "nullable"
    uuid claim_id "nullable"
    timestamptz created_at
    timestamptz updated_at
    char_64 recipient_hash "nullable"
    timestamptz expires_at "nullable"
    uuid store_id FK "nullable"
  }
  auth_marketing_preferences {
    uuid user_id PK, FK
    boolean opted_in
    timestamptz updated_at
    uuid updated_store_id FK
  }
  auth_rate_limits {
    uuid store_id PK, FK
    char_64 actor_hash PK
    text operation PK
    timestamptz window_start PK
    integer count
  }
  auth_sessions {
    uuid id PK
    text token UK
    uuid user_id FK
    uuid store_id FK
    timestamptz expires_at
    text ip_address "nullable"
    text user_agent "nullable"
    timestamptz created_at
    timestamptz updated_at
  }
  auth_test_mail {
    bigint id PK
    text recipient
    text kind
    text code
    timestamptz created_at
    text verification_token "nullable"
  }
  auth_users {
    uuid id PK
    text name
    text email UK
    boolean email_verified
    text image "nullable"
    timestamptz created_at
    timestamptz updated_at
  }
  auth_verifications {
    text id PK
    text identifier
    text value
    timestamptz expires_at
    timestamptz created_at
    timestamptz updated_at
  }
  customer_addresses {
    uuid id PK
    uuid store_id FK
    uuid customer_id FK
    text label
    text first_name
    text last_name
    text phone "nullable"
    jsonb address
    text region "nullable"
    boolean is_default
    integer version
    timestamptz created_at
    timestamptz updated_at
  }
  customer_cart_items {
    uuid store_id PK, FK
    uuid customer_id PK, FK
    uuid product_id PK, FK
    uuid variant_id PK, FK
    integer quantity
    uuid generation_id
    uuid preferred_offer_id "nullable"
  }
  customer_shopping {
    uuid store_id PK, FK
    uuid customer_id PK, FK
    integer version
    timestamptz updated_at
  }
  customer_shopping_receipts {
    uuid store_id PK, FK
    uuid customer_id PK, FK
    text operation PK
    text key PK
    char_64 request_hash
    jsonb receipt "nullable"
    timestamptz created_at
  }
  customer_wishlist_items {
    uuid store_id PK, FK
    uuid customer_id PK, FK
    uuid product_id PK, FK
  }
  customers {
    uuid id PK
    text email
    timestamptz created_at
    timestamptz updated_at
    uuid auth_user_id FK, UK "nullable"
    text phone "nullable"
    text preferred_locale "nullable"
  }
  catalog_content_import_jobs {
  }
  merchandising_ai_runs {
  }
  order_credit_notes {
  }
  order_fulfillment_drafts {
  }
  order_fulfillment_provider_log {
  }
  order_invoices {
  }
  orders {
  }
  product_variants {
  }
  products {
  }
  return_case_events {
  }
  return_cases {
  }
  return_policies {
  }
  return_policy_events {
  }
  return_product_facts {
  }
  store_legal_market_readiness {
  }
  stores {
  }
  supplier_import_jobs {
  }
  supplier_import_uploads {
  }
  supplier_integration_history {
  }
  supplier_integration_settings {
  }
  supplier_profile_history {
  }
  auth_users |o--o{ order_credit_notes : "issued_by"
  auth_users |o--o{ order_fulfillment_drafts : "confirmed_by"
  auth_users |o--o{ order_fulfillment_provider_log : "actor_id"
  auth_users |o--o{ order_invoices : "issued_by"
  auth_users |o--o{ return_case_events : "actor_id"
  auth_users |o--o{ return_cases : "user_id"
  auth_users |o--o{ return_policies : "created_by"
  auth_users |o--o{ return_policy_events : "actor_id"
  auth_users |o--o{ return_product_facts : "reviewed_by"
  auth_users |o--o{ store_legal_market_readiness : "reviewed_by"
  auth_users |o--o{ supplier_import_jobs : "created_by"
  auth_users |o--o{ supplier_import_uploads : "created_by"
  auth_users |o--o{ supplier_integration_history : "actor_id"
  auth_users |o--o{ supplier_integration_settings : "updated_by"
  auth_users |o--o| customers : "auth_user_id"
  auth_users ||--o{ auth_account_consents : "user_id"
  auth_users ||--o{ auth_accounts : "user_id"
  auth_users ||--o{ auth_sessions : "user_id"
  auth_users ||--o{ catalog_content_import_jobs : "actor_id"
  auth_users ||--o{ merchandising_ai_runs : "actor_id"
  auth_users ||--o{ supplier_profile_history : "actor_id"
  auth_users ||--o| auth_account_deletion_intents : "user_id"
  auth_users ||--o| auth_marketing_preferences : "user_id"
  customer_shopping ||--o{ customer_cart_items : "store_id, customer_id"
  customer_shopping ||--o{ customer_shopping_receipts : "store_id, customer_id"
  customer_shopping ||--o{ customer_wishlist_items : "store_id, customer_id"
  customers |o--o{ orders : "customer_id"
  customers ||--o{ customer_addresses : "customer_id"
  customers ||--o{ customer_shopping : "customer_id"
  product_variants ||--o{ customer_cart_items : "product_id, variant_id"
  products ||--o{ customer_cart_items : "product_id"
  products ||--o{ customer_wishlist_items : "product_id"
  stores |o--o{ auth_mail_outbox : "store_id"
  stores ||--o{ auth_account_consents : "accepted_store_id"
  stores ||--o{ auth_account_deletion_intents : "store_id"
  stores ||--o{ auth_account_deletion_receipts : "store_id"
  stores ||--o{ auth_email_codes : "store_id"
  stores ||--o{ auth_marketing_preferences : "updated_store_id"
  stores ||--o{ auth_rate_limits : "store_id"
  stores ||--o{ auth_sessions : "store_id"
  stores ||--o{ customer_addresses : "store_id"
  stores ||--o{ customer_shopping : "store_id"
```

## Search indexing

| Table | Purpose |
|---|---|
| `discovery_applied` | Which product changes are already in the search index. |
| `discovery_control` | One switch to turn on or off watching for product changes. |
| `discovery_dependencies` | When something shared changes (like a category), the products that need updating in search because of it. |
| `discovery_generations` | Each new version of the search index: building it, checking it and making it live. |
| `discovery_index_failures` | Products that could not be added to the search index. Tried again later. |
| `discovery_outbox` | Outbox of products waiting to be updated in search. Retries, and goes to dead letter if it keeps failing. |
| `discovery_repair_requests` | Requests to fix one product in the search index. |
| `discovery_sessions` | Keeps search results the same while a user pages through them (point-in-time snapshot of the index). |
| `discovery_sources` | The latest change of each product. Search uses it to know what to update. |

[Open full screen ↗](https://delimka.github.io/BT-e-commerce-platform-showcase/database/diagrams.html#search-indexing)

```mermaid
erDiagram
  discovery_applied {
    uuid generation_id PK, FK
    uuid product_id PK
    bigint revision
    timestamptz applied_at
  }
  discovery_control {
    boolean singleton PK
    boolean capture_enabled
  }
  discovery_dependencies {
    text dependency_key PK
    text kind
    uuid scope_id
    uuid detail_id "nullable"
    bigint revision
    text cursor "nullable"
    boolean completed
    integer attempts
    timestamptz next_attempt_at
    text error_code "nullable"
  }
  discovery_generations {
    uuid id PK
    text index_name UK
    text policy
    text_array locales
    text state
    uuid upper_id "nullable"
    uuid backfill_cursor "nullable"
    boolean backfill_complete
    bigint document_products
    bigint checkpoint
    bigint source_boundary
    bigint reconciled_event
    text reconcile_phase
    uuid reconcile_cursor "nullable"
    bigint reconcile_checkpoint
    bigint source_watermark "nullable"
    uuid promotion_nonce "nullable"
    uuid previous_generation FK "nullable"
    timestamptz health_verified_at "nullable"
    text error_code "nullable"
    timestamptz created_at
    timestamptz activated_at "nullable"
  }
  discovery_index_failures {
    uuid generation_id PK, FK
    uuid product_id PK
    bigint revision
    integer attempts
    boolean permanent
    timestamptz next_attempt_at
    text error_code
  }
  discovery_outbox {
    uuid product_id PK, FK
    bigint revision
    integer attempts
    timestamptz next_attempt_at
    timestamptz dead_lettered_at "nullable"
    text error_code "nullable"
  }
  discovery_repair_requests {
    uuid generation_id PK, FK
    uuid product_id PK
    timestamptz requested_at
    timestamptz processed_at "nullable"
  }
  discovery_sessions {
    uuid id PK
    uuid generation_id FK
    uuid store_id
    text scope_hash
    text pit_id "nullable"
    timestamptz expires_at
    timestamptz created_at
    integer active_readers
    boolean closing
  }
  discovery_sources {
    uuid product_id PK
    bigint revision
    bigint event_id
    xid8 changed_in
    timestamptz changed_at
  }
  discovery_generations |o--o{ discovery_generations : "previous_generation"
  discovery_generations ||--o{ discovery_applied : "generation_id"
  discovery_generations ||--o{ discovery_index_failures : "generation_id"
  discovery_generations ||--o{ discovery_repair_requests : "generation_id"
  discovery_generations ||--o{ discovery_sessions : "generation_id"
  discovery_sources ||--o| discovery_outbox : "product_id"
```
