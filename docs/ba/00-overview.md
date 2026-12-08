---
title: "ShopLite Platform Overview"
status: "draft"
owner: "ba-lead@shoplite.local"
template: "ba/req-overview@1.0.0"
---

# ShopLite Platform Overview

## 1. Document Purpose
This document provides business analysts, engineers, and reviewers with a shared functional overview of the ShopLite e-commerce platform. It establishes the shared business glossary, system boundaries across all four services, actor roles, and end-to-end order lifecycle. Detailed rules and acceptance criteria live in each feature specification.

## 2. Project Background & Scope
ShopLite lets customers browse apparel and accessories priced in VND, assemble a persistent shopping cart, apply promotional discount codes, place orders with atomic stock reservation, pay within a 30-minute window, or cancel orders with automatic stock release and refund tracking. A background worker expires overdue unpaid orders and writes customer status notifications to a local outbox.

## 3. Glossary
| Term | Definition | Context / Aliases |
| --- | --- | --- |
| VND | Vietnamese Dong, the sole monetary currency used for prices, discounts, shipping, totals, and refunds | vi-VN, format_vnd |
| Discount Code | Optional promotional code (`SAVE10` or `VIP20`) applied server-side during order pricing | discountCode |
| Shipping Fee | Standard 30,000 VND delivery charge waived when post-discount subtotal is at least 500,000 VND | shippingFee |
| Payment Window | The 30-minute window from order creation within which a Pending order can be paid | PendingTimeToLive |
| Paid Cancellation Window | The 24-hour window after payment during which a Paid order can still be cancelled for a full refund | PaidCancellationWindow |
| Refund Due | Monetary amount in VND owed back to the customer when a Paid order is cancelled within 24 hours | refundDue |

## 4. System Overview
```mermaid
flowchart LR
  Customer[Customer] --> Web[demo-web Storefront]
  Web --> Inv[demo-inventory Inventory Service]
  Web --> Api[demo-api Orders API]
  Api --> Inv
  Worker[demo-worker Notify Worker] --> Api
  Worker --> Outbox[(local-jsonl-outbox)]
```

## 5. User & Domain Characteristics
| Actor / Tier | Code | Characteristics |
| --- | --- | --- |
| Customer | CUST | Browses active products, manages a local cart (max 10 SKUs, 20 units/SKU), places orders, pays within 30 minutes, and cancels eligible orders |
| Background Worker | WORKER | Polls `demo-api` every 15 seconds to expire unpaid orders past 30 minutes and emit status notifications to the JSONL outbox |

## 6. Functional Decomposition
```mermaid
flowchart TD
  ShopLite[ShopLite Platform] --> G1[1. Catalog & Inventory]
  ShopLite --> G2[2. Shopping Cart & Pricing]
  ShopLite --> G3[3. Order Lifecycle]
  ShopLite --> G4[4. Customer Notifications]
```

## 7. High-Level Customer Journey
```mermaid
sequenceDiagram
  Customer->>demo-web: Browse catalog & add items to cart
  demo-web->>demo-inventory: GET /api/products
  Customer->>demo-web: Submit checkout with email & discount code
  demo-web->>demo-api: POST /api/orders
  demo-api->>demo-inventory: POST /api/stock/reserve
  demo-api-->>demo-web: 201 Pending Order
  Customer->>demo-web: Click Pay within 30 minutes
  demo-web->>demo-api: POST /api/orders/{id}/pay
  demo-worker->>demo-api: GET /api/orders/pending-notifications
  demo-worker->>Outbox: Append confirmation email JSONL
```

## 8. State Transition Diagram
```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Paid: Paid within 30m window
  Pending --> Cancelled: Customer cancels (RefundDue = 0)
  Pending --> Expired: Worker expires after 30m TTL
  Paid --> Cancelled: Customer cancels within 24h (RefundDue = Total)
  Cancelled --> [*]
  Expired --> [*]
```
