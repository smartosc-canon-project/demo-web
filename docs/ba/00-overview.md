---
title: "ShopLite Platform Overview"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "ba-lead@shoplite.local"
template: "ba/req-overview@1.0.0"
---

# ShopLite Platform Overview

## 1. Document Purpose
This document provides business analysts, engineers, QA reviewers, and stakeholders with a shared functional overview of the ShopLite e-commerce platform. It defines the authoritative business glossary, service boundaries across all four repositories, actor characteristics, functional decomposition, end-to-end customer journey, and order lifecycle states. Detailed business rules, acceptance criteria, and screen specifications live in each feature specification document (`docs/ba/1.1-product-catalog-browsing.md` through `docs/ba/3.4-order-cancellation-and-refunds.md`), while service-level technical architecture and module details live in `docs/dev/`.

## 2. Project Background & Scope
ShopLite is a four-application e-commerce suite operating exclusively in Vietnamese Dong (`VND`) for an apparel and accessories storefront. Customers browse active products and live stock status in `demo-web` (`storefront-web`), assemble a persistent browser shopping cart with mirrored line and quantity limits, optionally enter promotional discount codes (`SAVE10` or `VIP20`), place orders with atomic stock reservation through `demo-api` (`orders-api`) and `demo-inventory` (`inventory-service`), pay within a 30-minute window, or cancel eligible orders with automatic stock release and refund tracking. In the background, `demo-worker` (`notify-worker`) polls `demo-api` every 15 seconds to expire overdue unpaid orders and append customer status emails to a local UTF-8 JSONL outbox.

Scope boundaries and current limitations: ShopLite is strictly VND-only (multi-currency pricing is out of scope). There is no customer login or authentication flow; order history is queried by customer email address. Both `demo-api` and `demo-inventory` currently use volatile in-memory storage (durable relational database persistence, feature `5.2`, is in progress). Customer emails are appended to a local `outbox.jsonl` file rather than sent via SMTP (feature `4.3` is planned), and catalog products are seeded in code without an admin CRUD API (feature `1.4` is planned).

## 3. Glossary
| Term | Definition | Context / Aliases |
| --- | --- | --- |
| ShopLite | The 4-application e-commerce system comprising `inventory-service` (`demo-inventory`), `orders-api` (`demo-api`), `storefront-web` (`demo-web`), and `notify-worker` (`demo-worker`) | ShopLite demo, ShopLite suite |
| SKU | Stock-keeping unit string uniquely identifying a product across the catalog, shopping cart, order lines, and stock reservations | sku, Product ID |
| Product | A sellable catalog item stored in `inventory-service` with `sku`, `name`, unit `price` in VND, unreserved `stock` count, and `active` flag | ProductView, ProductDto |
| Inactive Product | A discontinued catalog product with `active` set to `false`; hidden from default product listings unless `includeInactive=true` and blocked from checkout or stock reservation | discontinued, INACTIVE_PRODUCT |
| Available Stock | Number of unreserved units currently on hand for a SKU; decremented atomically on reservation and incremented on release | stock, shelf |
| Low Stock | Derived product state indicating unreserved stock is at or below `LOW_STOCK_THRESHOLD` (5 units), rendered in `storefront-web` as "Only {stock} left" | lowStock, LOW_STOCK_THRESHOLD |
| Stock Reservation | An order-scoped hold on one or more SKUs in `inventory-service` keyed by `orderId`; created atomically and idempotently on checkout and removed when released | Reservation, ReservationItem, reserve, release |
| Cart | Client-side collection of `CartLine` items (`{ product, quantity }`) stored in browser `localStorage` under `shoplite.cart`, enforcing up to 10 distinct SKUs, 20 units per SKU, and available stock limits | CartLine, shoplite.cart |
| Order | Aggregate root owned by `orders-api` representing a customer purchase with a `Guid` `id`, `customerEmail`, snapshotted `lines`, pricing breakdown, `status`, notification state, and lifecycle timestamps | NewOrder, CreateOrderRequest |
| Order Line | Immutable snapshot of a purchased product on an order containing `sku`, product `name`, `quantity`, authoritative `unitPrice` at checkout, and computed `lineTotal` (`unitPrice * quantity`) | OrderLine, lines, items |
| Order Status | PascalCase lifecycle state of an order: `Pending` (awaiting payment), `Paid` (payment recorded), `Cancelled` (terminal, customer cancelled), or `Expired` (terminal, unpaid past payment window) | OrderStatus, Pending, Paid, Cancelled, Expired |
| Short Order ID | Human-friendly 8-character prefix of an order `Guid` (`id.slice(0, 8)` / `id[:8]`) shown in storefront order cards, checkout status banners, and email subjects | short_id |
| VND | Vietnamese Dong, the sole monetary currency used across catalog unit prices, discounts, shipping fees, order totals, refund amounts, and notification emails | vi-VN, money, format_vnd |
| Discount Code | Optional promotional code applied server-side during order pricing (normalized uppercase): `SAVE10` (10% off subtotal, max 100,000 VND) or `VIP20` (20% off subtotal, max 300,000 VND, requires subtotal >= 1,000,000 VND) | discountCode, SAVE10, VIP20 |
| Shipping Fee | Standard delivery charge of 30,000 VND waived to 0 VND when the post-discount order subtotal (`subtotal - discount`) is at least 500,000 VND; `storefront-web` shows a pre-discount estimate while `orders-api` is authoritative | shippingFee, StandardShippingFee, FreeShippingThreshold, FREE_SHIPPING_THRESHOLD, SHIPPING_FEE |
| Payment Window | The 30-minute time-to-live from order creation within which a `Pending` order can be paid before becoming eligible for automatic expiration | PendingTimeToLive, PENDING_TTL_MINUTES |
| Paid Cancellation Window | The 24-hour window after `paidAt` during which a customer may still cancel a `Paid` order and receive a full refund | PaidCancellationWindow |
| Refund Due | Monetary amount in VND owed back to the customer when a `Paid` order is cancelled within 24 hours (equal to order `total`; `0` for cancelled `Pending` orders), promised within 5 working days in notification emails | refundDue, Refund due |
| Order Line Limits | Business bounds restricting every cart and order to 1-10 distinct SKUs (`MAX_LINES` / `MaxLinesPerOrder`) and 1-20 units per SKU (`MAX_QUANTITY_PER_LINE` / `MaxQuantityPerLine`) with no duplicate SKUs | MaxLinesPerOrder, MAX_LINES, MaxQuantityPerLine, MAX_QUANTITY_PER_LINE |
| Notification Tracking | Mechanism using `Order.NotifiedStatus` (initially `null`) to identify non-`Pending` orders whose current `status` has not yet been communicated to the customer and prevent duplicate notifications once acknowledged | NotifiedStatus, pending-notifications |
| Notification Outbox | Local UTF-8 JSONL file (`OUTBOX_PATH`, default `outbox.jsonl`) where `notify-worker` appends rendered customer status emails (`sentAt`, `orderId`, `status`, `to`, `subject`, `body`) in place of an external email service | OUTBOX_PATH, outbox.jsonl |

## 4. System Overview
```mermaid
flowchart LR
  Customer["Customer (Browser)"] --> Web["demo-web (storefront-web)"]
  Web --> LS[("browser-local-storage")]
  Web -->|"GET /api/products"| Inv["demo-inventory (inventory-service)"]
  Web -->|"GET/POST /api/orders, /pay, /cancel"| Api["demo-api (orders-api)"]
  Api -->|"GET /products/{sku}, POST /stock/reserve & /release"| Inv
  Inv --> InvStore[("in-memory-inventory-store")]
  Api --> OrderStore[("in-memory-order-store")]
  Worker["demo-worker (notify-worker)"] -->|"Poll Pending, /expire, /pending-notifications, /notified"| Api
  Worker --> Outbox[("local-jsonl-outbox")]
```

## 5. User & Domain Characteristics
| Actor / Tier | Code | Characteristics |
| --- | --- | --- |
| Customer (Shopper) | CUST | Unauthenticated browser shopper; views active products and low-stock/out-of-stock indicators, manages a local cart (max 10 SKUs, 20 units/SKU, capped by stock), submits checkout with email and optional discount code, views order history by email, pays `Pending` orders within 30 minutes, and cancels `Pending` orders anytime or `Paid` orders within 24 hours |
| Customer Support / Operations | OPS | Inspects orders by email or status via `demo-api`, verifies `refundDue` amounts for cancelled `Paid` orders, and audits customer notification records written to `outbox.jsonl` |
| Platform / System Operator | ADMIN | Monitors `/health` readiness endpoints on `demo-inventory` and `demo-api`, configures environment variables (`VITE_*`, `ORDERS_API_URL`, `POLL_SECONDS`, `PENDING_TTL_MINUTES`, `OUTBOX_PATH`), and operates `demo-worker` in `--once` or continuous polling mode |
| Background Worker | WORKER | Automated Python CLI process (`demo-worker`) polling `demo-api` every 15 seconds (default) with 3 retries on 5xx/network errors to expire `Pending` orders at or past 30 minutes and emit deduplicated customer notifications to `outbox.jsonl` |

## 6. Functional Decomposition
```mermaid
flowchart TD
  ShopLite["ShopLite Platform"] --> G1["1. Catalog & Inventory"]
  ShopLite --> G2["2. Shopping Cart & Pricing"]
  ShopLite --> G3["3. Order Lifecycle"]
  ShopLite --> G4["4. Customer Notifications"]
  ShopLite --> G5["5. Platform & Operations"]

  G1 --> F11["1.1 Product Catalog Browsing (done)"]
  G1 --> F12["1.2 Low-Stock & Out-of-Stock Signaling (done)"]
  G1 --> F13["1.3 Atomic & Idempotent Stock Reservation (done)"]
  G1 --> F14["1.4 Admin Catalog Management API (planned)"]

  G2 --> F21["2.1 Persistent Shopping Cart & Guardrails (done)"]
  G2 --> F22["2.2 Pricing, Discount Codes & Free Shipping (done)"]
  G2 --> F23["2.3 Authoritative Catalog Snapshot on Checkout (done)"]

  G3 --> F31["3.1 End-to-End Order Placement & Checkout (done)"]
  G3 --> F32["3.2 Customer Order History & Filtering (done)"]
  G3 --> F33["3.3 Order Payment Within 30-Minute Window (done)"]
  G3 --> F34["3.4 Order Cancellation, Stock Release & Refund Tracking (done)"]
  G3 --> F35["3.5 Automated Unpaid Order Expiration (done)"]

  G4 --> F41["4.1 Customer Status Email Templates & JSONL Outbox (done)"]
  G4 --> F42["4.2 Notification Delivery Tracking & Idempotency (done)"]
  G4 --> F43["4.3 Transactional Email Provider Integration (planned)"]

  G5 --> F51["5.1 Health Probes & Fault-Tolerant Worker Retries (done)"]
  G5 --> F52["5.2 Persistent Relational Database Storage (in-progress)"]
```

## 7. High-Level Customer Journey
```mermaid
sequenceDiagram
  actor Customer
  participant Web as demo-web (storefront-web)
  participant Inv as demo-inventory (inventory-service)
  participant Api as demo-api (orders-api)
  participant Worker as demo-worker (notify-worker)
  participant Outbox as local-jsonl-outbox

  Customer->>Web: Open storefront & browse catalog
  Web->>Inv: GET /api/products
  Inv-->>Web: Active ProductView[] (with lowStock)
  Customer->>Web: Add items to localStorage cart & submit checkout
  Web->>Api: POST /api/orders (customerEmail, lines, discountCode)
  Api->>Inv: GET /api/products/{sku} (snapshot name & unitPrice)
  Api->>Inv: POST /api/stock/reserve (orderId, items)
  Inv-->>Api: 200 Reservation (atomic & idempotent)
  Api-->>Web: 201 Pending Order
  Web-->>Customer: Save email, clear cart, show 30m payment notice

  alt Customer pays within 30 minutes
    Customer->>Web: Click Pay on Pending order card
    Web->>Api: POST /api/orders/{id}/pay
    Api-->>Web: 200 Paid Order (paidAt set)
  else Customer cancels Pending or Paid (within 24h) order
    Customer->>Web: Click Cancel & confirm dialog
    Web->>Api: POST /api/orders/{id}/cancel
    Api->>Inv: POST /api/stock/release (orderId)
    Api-->>Web: 200 Cancelled Order (refundDue = 0 or total)
  else Unpaid order reaches 30-minute TTL
    Worker->>Api: GET /api/orders?status=Pending
    Worker->>Api: POST /api/orders/{id}/expire
    Api->>Inv: POST /api/stock/release (orderId)
    Api-->>Worker: 200 Expired Order
  end

  Worker->>Api: GET /api/orders/pending-notifications
  Api-->>Worker: Unnotified non-Pending orders
  Worker->>Outbox: Append rendered VND email JSONL record
  Worker->>Api: POST /api/orders/{id}/notified
```

## 8. State Transition Diagram
```mermaid
stateDiagram-v2
  [*] --> Pending: "POST /api/orders (reserve stock)"
  Pending --> Paid: "POST /api/orders/{id}/pay within 30m (paidAt set)"
  Pending --> Cancelled: "POST /api/orders/{id}/cancel (release stock, refundDue = 0)"
  Pending --> Expired: "POST /api/orders/{id}/expire at >= 30m TTL (release stock)"
  Paid --> Cancelled: "POST /api/orders/{id}/cancel within 24h of paidAt (release stock, refundDue = total)"
  Cancelled --> [*]
  Expired --> [*]
```
