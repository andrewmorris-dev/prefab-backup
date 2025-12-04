---
title: Prefab project overview
sidebar_label: Overview
---

# Prefab project overview

## 1. Introduction

### 1.1 Purpose

Prefab is an e‑commerce platform for selling products online (initially
focused on eyewear), built as a modular .NET solution with separate services
for catalog, cart, ordering, payments, and shared infrastructure.

This document provides a high‑level view of Prefab and acts as the top‑level
BRD overview for the project. Detailed requirements for specific areas live in
separate requirement entries under the **Requirements** section.

### 1.2 Scope

Prefab aims to provide independent businesses (such as opticians) with a
fully‑functional e‑commerce experience that includes:

- Product catalog and product listing.
- Shopping cart and checkout.
- Online payments via Stripe.
- Order capture and basic fulfillment tracking.
- Future: user account and authentication flows.

The initial scope is to back a single tenant (one brand or business) with a
clear path to later multi‑tenant support if required.

### 1.3 Intended audience

This overview is written for:

- Product owners and stakeholders who need to understand what Prefab offers.
- Developers working on the Prefab codebase.
- Anyone authoring or reviewing requirement‑level BRD entries.

## 2. System overview

### 2.1 High‑level description

Prefab is composed of multiple .NET projects that together form a web
application and supporting services. It is structured around separate domains
for catalog, cart, ordering, payments, and shared infrastructure, with a web
client that surfaces the user experience.

### 2.2 Key features

- **Marketing and storefront**
  - Landing and product listing pages implemented as a Blazor web client.

- **Product catalog**
  - Domain model and API for products (e.g., frames, lenses, or other items).

- **Shopping cart and checkout**
  - Cart domain and UI with add/update/remove behaviour.

- **Payments (Stripe)**
  - Stripe integration for secure card payments.

- **Orders and fulfillment**
  - Order capture and lifecycle states for fulfillment.

- **Shared infrastructure**
  - Shared messaging, configuration, migrations, and test harness projects.

### 2.3 Solution structure (from current codebase)

Based on a read‑only scan of the existing solution at
`C:\Users\mail\Desktop\Prefab`, the main projects/modules are:

- **Prefab.Web**
  - Server‑side web entry point.
  - Contains app settings, hosting configuration, and integrates the Blazor
    client.

- **Prefab.Web.Client**
  - Blazor client with UI components and pages, including:
    - `Pages/Home.razor` – home/landing page styling.
    - `Pages/Product.razor` – product details view styling.
    - `Pages/Cart.razor` – cart UI styling.
  - Layout and shared components (nav, reconnect modal, etc.).

- **Prefab.Catalog** / **Prefab.Catalog.Api**
  - Catalog domain services and API for product data.
  - API host (`Prefab.Catalog.Api`) with `appsettings*.json` and launch
    profiles.

- **Prefab.Cart**
  - Cart domain logic (planned and/or partially implemented, depending on
    current branch).

- **Prefab.Ordering**
  - Order lifecycle domain (capture, status, etc.).

- **Prefab.Payments**
  - Payments domain (Stripe integration and payment processing).
  - `docs/stripe-checkout.md` in the solution describes a Stripe Checkout
    flow, which Prefab will consume or mirror.

- **Prefab.Base**, **Prefab.Shared**, **Prefab.Messaging**, **Prefab.ServiceDefaults**
  - Shared infrastructure and cross‑cutting concerns (configuration,
    messaging, defaults, etc.).

- **Prefab.AppHost**
  - Aspire/AppHost project wiring multiple services together for local
    development or deployment.

- **Prefab.Migrations**
  - Migrations host for database schema changes.

- **Prefab.Tests**
  - Tests project, including Playwright tests and other automated checks.

### 2.4 Security and non‑functional considerations (high‑level)

Prefab inherits the security mindset from the Optibox BRD:

- Use secure authentication and authorization patterns.
- Ensure data is transmitted over HTTPS and stored securely.
- Keep clear separation of concerns and least‑privilege access between
  services and components.

Detailed non‑functional requirements (security, observability, performance)
will be captured in dedicated requirements under the **Requirements** section.

## 3. User personas and roles (initial)

Prefab’s initial personas and roles are similar in spirit to Optibox but kept
more generic:

- **Store operator**
  - Manages products, prices, and promotions.
  - Reviews orders and coordinates fulfillment.

- **Customer**
  - Browses the catalog, adds items to cart, and places orders.
  - Manages their orders and, in future, their account profile.

- **Administrator (internal)**
  - Oversees platform configuration, environment settings, and integrations
    (e.g., Stripe keys, database connections).

Further persona/role details can be refined in requirement‑specific BRDs.

## 4. Current feature coverage vs planned work

High‑level mapping of what exists today vs what we intend to build next,
framed in terms of requirement areas (see **Requirements** page for details):

- **Catalog & product listing**
  - *Exists:* catalog service and API projects; UI components for home/product
    pages in `Prefab.Web.Client`.
  - *Planned/refinement:* clearer catalog domain model, user‑facing filters and
    search, and explicit requirements for pricing and availability rules.

- **Cart & checkout**
  - *Exists:* cart project and Blazor cart page styles; basic scaffolding for
    cart operations.
  - *Planned:* full end‑to‑end requirement for add/update/remove items,
    shipping options, tax handling, and order preview at checkout.

- **Payments (Stripe)**
  - *Exists:* solution‑level `docs/stripe-checkout.md` describing Stripe
    Checkout integration and relevant configuration.
  - *Planned:* formalize Prefab‑specific payment requirements (what data is
    sent to Stripe, success/failure flows, refunds) and align with non‑
    functional security requirements.

- **Orders & fulfillment**
  - *Exists:* ordering project and migrations host; likely initial scaffolding
    for order entities.
  - *Planned:* detailed order lifecycle requirements (created/paid/shipped
    states, cancellation, integration points for suppliers/fulfillment).

- **User accounts & authentication**
  - *Exists:* infrastructure and config patterns that can support auth, but no
    fully fleshed Prefab customer account requirements yet.
  - *Planned:* requirements for registration, login, password reset, MFA (if
    desired), and profile management.

## 5. Where to find detailed requirements

Detailed requirement‑level BRD entries for Prefab live under:

- `projects/prefab/requirements/`

See the **Requirements** page for:

- A template for new Prefab requirements.
- Concrete requirements for:
  - Catalog & product listing.
  - Cart & checkout.
  - Payments (Stripe).
  - Orders & fulfillment.
  - User accounts & authentication.

As we iterate, this project overview should be kept in sync with the
requirement pages and the actual codebase.
