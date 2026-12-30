# Continuous Improvements Todo

Ongoing backlog for evolving Zeyn Commerce-OS from a working MVP into a
production-ready commerce backend. This is a living list: check items off as
they are completed and add new follow-ups as they are discovered.

## Current baseline

The core flow works end to end:

`catalog -> cart -> checkout/order -> inventory reservation -> hosted payment session -> signed webhook -> payment/order state update -> fulfillment/cancellation`

Current strengths:

- Auth and role guards: registration, login, JWT, `/me`, customer/admin split.
- Catalog: public reads, search, filters, sorting, availability; admin CRUD,
  publish, and archive.
- Cart: persistent per-user cart, catalog binding, live pricing, advisory
  stock checks.
- Orders: checkout snapshots, lifecycle state machine, customer cancel, admin
  transitions.
- Inventory: `on_hand`/`reserved`, admin controls, checkout reserve, cancel
  release, fulfillment consume.
- Payments: Stripe + fake providers, hosted sessions, signed webhooks,
  idempotent event handling, paid-before-fulfillment gate.
- Engineering: FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, Postgres, Ruff,
  mypy, CI, and 256 passing integration-heavy tests.

Baseline verdict: **functioning MVP for controlled environments; not yet
production-ready**.

## P0 — before exposing to real customers

### Auth and security hardening

- [ ] Add rate limiting and brute-force protection for auth and payment routes.
- [ ] Add refresh tokens, logout/revocation, and token invalidation strategy.
- [ ] Add password policy, email verification, and password reset.
- [ ] Add uniqueness for `username` and normalize email handling/case rules.
- [ ] Handle registration `IntegrityError` and map races to `409`.
- [ ] Include `WWW-Authenticate` consistently on `401` responses.
- [ ] Add CORS configuration, security headers, and trusted-host settings.
- [ ] Enforce strong production secrets and fail fast on unsafe config.
- [ ] Use Redis for something real (rate limits, sessions, caching) or remove it.

### Payment reliability

- [ ] Implement refunds and the paid-order refund path.
- [ ] Automatically recover/reconcile stale `creating` payments.
- [ ] Add retry/replay/dead-letter handling for failed webhook applications.
- [ ] Add payment reconciliation jobs and an outbox/event replay mechanism.
- [ ] Add `Idempotency-Key` support for checkout, cart, and order mutations.
- [ ] Add provider-side and local payment audit trails.

### Observability and operations

- [ ] Add structured logging, metrics, and tracing.
- [ ] Add health/readiness/liveness endpoints.
- [ ] Add background workers for reservation expiry, reconciliation, and retries.
- [ ] Extend CI with mypy, `alembic check`, coverage thresholds, and security scanning.
- [ ] Add application container/image and deployment documentation/configuration.
- [ ] Define backup, restore, migration, and rollback procedures.

## P1 — baseline commerce completeness

### Orders and inventory lifecycle

- [ ] Add automatic expiry for abandoned pending orders/reservations.
- [ ] Add per-order reservation ledger and inventory movement history.
- [ ] Add returns, damage/shrinkage, and stock adjustment workflows.
- [ ] Add order numbers, status/audit history, notifications, and retention policy.
- [ ] Consider soft delete and order archival/cleanup.
- [ ] Evaluate multi-warehouse stock, transfers, and allocation.

### Commerce features

- [ ] Add tax, shipping, and discounts/promotions.
- [ ] Decide and implement multi-currency pricing/conversion, or formally lock
      the single-currency-per-catalog constraint.
- [ ] Add guest checkout and cart merge-on-login.
- [ ] Add product images/media, categories/collections, and attribute filters.
- [ ] Consider normalizing brands into a managed entity.
- [ ] Add stock valuation/COGS if accounting integration is needed.

### Cart and catalog edge cases

- [ ] Add whole-cart clear endpoint (`DELETE /api/v1/cart`).
- [ ] Add price-change notices between cart add and checkout.
- [ ] Require/create a default variant when creating products and enforce
      "product must have at least one variant".
- [ ] Replace cart insert/retry flow with atomic upsert.
- [ ] Update `Cart.updated_at` when cart items change.
- [ ] Review whether public `ProductResponse` should expose `status` when it is
      always `active`.
- [ ] Add product context to `VariantResponse` if storefront/cart rendering
      needs it.

## P2 — scale and quality

- [ ] Add true concurrent race tests for checkout, inventory, cart increments,
      and payment creation.
- [ ] Add full-text/relevance search and `pg_trgm`/GIN indexes as catalog size grows.
- [ ] Add database indexes based on real query patterns and query-plan reviews.
- [ ] Reduce service coupling to HTTP by separating domain errors from
      `HTTPException` translation.
- [ ] Add coverage enforcement, load/performance tests, and end-to-end tests.
- [ ] Add structured domain events/outbox and background processing.
- [ ] Add cache invalidation/caching strategy for public catalog reads.
- [ ] Add pagination/filter review for growing admin and customer lists.
- [ ] Add operational runbooks for failed payments, stuck orders, and stock
      reconciliation.
