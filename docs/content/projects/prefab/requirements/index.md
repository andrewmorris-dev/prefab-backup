---
title: Requirements
sidebar_label: Requirements
---

# Requirements for Prefab

This section collects requirement-level BRD pages for the Prefab project.

Each requirement is written in a style similar to the Optibox BRD:

- Description
- Features / Components
- Dependencies
- Acceptance criteria
- Test considerations
- Notes and references

The goal is to retroactively document what already exists in the Prefab
codebase and clearly describe what we plan to build next.

---

## Requirement template (reference)

```markdown
---
title: REQ-PREFAB-<ID> - <Short requirement title>

req_id: REQ-PREFAB-<ID>
project: prefab
area: <area>            # e.g. catalog, checkout, payments
type: functional        # or non-functional

lifecycle: draft        # draft | accepted | retired
tt_task_id: ""          # TrackingTime task id when created
---

## Description

Short narrative of the requirement in business terms.
Who benefits, and what problem this solves.

## Features / Components

- Bullet list of key behaviours or sub-parts.
- Reference UI screens, APIs, background jobs, etc.

## Dependencies

- Other requirements or systems this depends on.
- Links to related BRDs, issues, or external docs.

## Acceptance criteria

- [ ] Clear, testable condition #1
- [ ] Clear, testable condition #2

## Test considerations

- Important edge cases and risk areas.
- Notes for regression testing.

## Notes and references

- Links to designs, diagrams, or external docs.
```

---

## REQ-PREFAB-CATALOG-CORE – Product catalog and listing

**Area:** catalog  \\
**Type:** functional  \\
**Lifecycle:** draft

### Description

This requirement defines the Prefab product catalog and listing experience. It
covers how products are stored, exposed via the catalog API, and presented to
customers through the web client (home page and product listing views).

The goal is to provide a clear, browsable catalog of products (initially
eyewear) with accurate names, descriptions, pricing, and availability.

### Features / Components

- **Catalog domain & storage**
  - Domain model for products (name, description, price, availability, images,
    categories).
  - Backing persistence (database schemas handled via `Prefab.Migrations`).

- **Catalog API (`Prefab.Catalog.Api`)**
  - HTTP endpoints to:
    - List products.
    - Retrieve product details by id/slug.
  - Uses configuration from `appsettings.json` / `appsettings.Development.json`.

- **Web client views (`Prefab.Web.Client`)**
  - Home/landing page shows featured or recent products.
  - Product listing UI for browsing products.
  - Product detail page showing product information and “add to cart” entry
    point.

- **Configuration & hosting**
  - Catalog API and web client wired into the AppHost (`Prefab.AppHost`) and
    environment configs (`appsettings*.json`).

### Dependencies

- Working database and migrations for catalog tables.
- Web client integration with the catalog API.
- Shared settings (connection strings, service URLs) via `Prefab.ServiceDefaults`
  and shared configuration.

### Acceptance criteria

- [ ] The catalog API exposes an endpoint to **list products**, returning at
      least: id, name, short description, price, and availability.
- [ ] The catalog API exposes an endpoint to **get product details** by
      id/slug, including long description and images (or placeholders).
- [ ] The Prefab web client **home page** displays a basic list of products or
      featured products from the catalog.
- [ ] The **product listing** view shows product name, price, and availability.
- [ ] The **product details** view shows product name, description, price, and
      a call‑to‑action to add to cart.

### Test considerations

- Verify catalog endpoints with and without data (empty catalog vs populated).
- Validate correct handling of unavailable/discontinued products.
- Ensure API responses are stable and versioned appropriately for UI
  consumption.

### Notes and references

- Code: `Prefab.Catalog`, `Prefab.Catalog.Api`, `Prefab.Web.Client` (Home,
  Product pages).
- Reference style: Optibox BRD section for **Product Listing**.

---

## REQ-PREFAB-CART-CHECKOUT – Shopping cart and checkout flow

**Area:** cart  \\
**Type:** functional  \\
**Lifecycle:** draft

### Description

This requirement defines the shopping cart and checkout experience. It covers
how customers add products to a cart, review the cart, and proceed toward
checkout in preparation for payment and order creation.

### Features / Components

- **Cart domain (`Prefab.Cart`)**
  - Represent items with product id, name, price at time of adding, quantity.
  - Ability to add item, update quantity, and remove item.

- **Cart persistence**
  - Short‑lived storage of cart state (session, cache, or backing store to be
    finalized), consistent across page refreshes.

- **Cart UI (`Prefab.Web.Client` Cart page)**
  - Cart summary showing items, quantity, unit price, and line totals.
  - Cart total and basic tax/shipping placeholders.
  - Actions: update quantity, remove item, proceed to checkout.

- **Checkout handoff**
  - Prepare an order preview object that can be handed to the payments module
    (Stripe) and, ultimately, to the order system for creation.

### Dependencies

- Catalog must provide accurate product/pricing information.
- Cart logic must integrate with the web client navigation and state.
- Payments (Stripe) requirement must define how cart totals are handed over.

### Acceptance criteria

- [ ] Users can **add a product to the cart** from the product details view.
- [ ] Users can **view the cart**, seeing all items, quantities, and totals.
- [ ] Users can **update quantities** and **remove items** from the cart.
- [ ] Cart changes persist across page reload within a session.
- [ ] A **checkout action** prepares an order summary suitable for passing to
      the payments flow.

### Test considerations

- Edge cases: adding the same product multiple times, removing last item,
  empty cart behavior.
- Cart totals when prices or availability change between adding and checkout.

### Notes and references

- Code: `Prefab.Cart`, `Prefab.Web.Client` Cart page.
- Reference style: Optibox BRD sections for **Home page** and **Cart/Checkout**
  equivalents.

---

## REQ-PREFAB-PAYMENTS-STRIPE – Online payments via Stripe

**Area:** payments  \\
**Type:** functional  \\
**Lifecycle:** draft

### Description

This requirement defines how Prefab processes online payments using Stripe.
It is based on the existing `docs/stripe-checkout.md` in the solution, adapted
into a BRD style.

### Features / Components

- **Stripe integration**
  - Use Stripe Checkout or Payment Intents to handle card payments.
  - Handle success, failure, and cancellation flows.

- **Payment request construction**
  - Build a Stripe payment request from the cart/order summary:
    - Line items (product name, price, quantity).
    - Currency.
    - Total amount.

- **Callbacks and webhooks**
  - Receive confirmation from Stripe when payment is completed.
  - Handle failed or cancelled payments.

- **Security and compliance**
  - No card data stored in Prefab systems.
  - Use HTTPS and secure configuration for Stripe keys.

### Dependencies

- Cart & checkout requirement to provide a reliable order/cart summary.
- Stripe account and API keys configured via appsettings and secure secrets
  storage.

### Acceptance criteria

- [ ] Users can be redirected to a Stripe‑hosted payment page from checkout.
- [ ] Successful payment results in a payment confirmation and a state that can
      be used to create/mark an order as paid.
- [ ] Failed or cancelled payments are surfaced back to the user and do not
      create paid orders.
- [ ] No card data is stored or logged by Prefab.

### Test considerations

- Test with Stripe test keys and various outcomes (success, decline, cancel).
- Confirm webhook security (signatures, secrets) if webhooks are used.

### Notes and references

- Code/docs: solution‑level `docs/stripe-checkout.md`.
- Reference style: Optibox BRD sections for **Services – Emailer / Analytics**
  and non‑functional security requirements.

---

## REQ-PREFAB-ORDERS-FULFILLMENT – Order capture and lifecycle

**Area:** ordering  \\
**Type:** functional  \\
**Lifecycle:** draft

### Description

This requirement defines how Prefab captures orders and tracks their lifecycle
from creation through fulfillment. It is analogous to order handling in the
Optibox BRD but adapted for Prefab’s current domain.

### Features / Components

- **Order creation**
  - Create an order record when a payment is confirmed (or just before
    redirecting to Stripe, depending on design).
  - Store customer details, items, totals, and payment reference.

- **Order states**
  - States such as: `Created`, `Paid`, `In Fulfillment`, `Shipped`,
    `Cancelled`.

- **Order queries**
  - Basic APIs or internal services to query an order by id/status.

- **Future: supplier/fulfillment integration**
  - Hooks or events for downstream fulfillment systems (e.g., sending order
    details to suppliers).

### Dependencies

- Payments requirement must define when an order is considered paid.
- Database and migrations for order tables (`Prefab.Migrations`).

### Acceptance criteria

- [ ] An order record is created whenever a successful payment occurs.
- [ ] Order state reflects the correct lifecycle (created → paid → shipped,
      etc.).
- [ ] It is possible to retrieve an order and see its current state and items.

### Test considerations

- Edge cases: payment succeeds but fulfillment fails; retries and idempotency.
- Data consistency between cart, payment, and order records.

### Notes and references

- Code: `Prefab.Ordering`, `Prefab.Migrations`, `Prefab.AppHost` wiring.
- Reference style: Optibox BRD’s order/fulfillment and non‑functional
  requirements.

---

## REQ-PREFAB-USER-ACCOUNTS – Registration and authentication (future)

**Area:** authentication  \\
**Type:** functional  \\
**Lifecycle:** draft (future work)

### Description

This requirement captures the planned user registration and authentication
features for Prefab, modeled after the Optibox BRD’s user registration and
security sections.

### Features / Components

- **User registration**
  - Customers can register with email and password.
  - Capture basic profile information (name, contact details).

- **Login and logout**
  - Secure login using email + password.
  - Log out from the web client.

- **Password reset**
  - Initiate reset via email.
  - Complete reset using a secure token.

- **Account profile**
  - View and update account details.

- **Optional MFA**
  - Multi‑factor authentication for higher security, if desired.

### Dependencies

- Secure identity storage and password hashing.
- Integration with any chosen identity provider (e.g., ASP.NET Identity,
  external identity service).

### Acceptance criteria

- [ ] Users can register with a valid email and password.
- [ ] Registered users can log in and log out securely.
- [ ] Users can reset their passwords via email‑based flows.
- [ ] Account profile updates are persisted.

### Test considerations

- Security: brute force protection, lockouts, password strength.
- MFA enrollment and removal flows (if implemented).

### Notes and references

- Planned feature; implementation details will be refined in future design
  sessions.
- Reference style: Optibox BRD sections for **User Registration and
  Authentication** and **Security**.
