---
title: "Storefront Web Solution Overview"
repo: "demo-web"
status: "draft"
owner: "dev-lead@shoplite.local"
template: "dev/solution-overview@1.0.0"
source_hash: "d25db20"
sources:
  - "package.json:13"
  - "package.json:14"
  - "src/api.ts:1"
  - "src/api.ts:2"
  - "src/api.ts:55"
  - "src/cart.ts:14"
  - "src/cart.ts:16"
  - "src/main.ts:15"
  - "src/main.ts:19"
  - "src/main.ts:29"
---

# Storefront Web Solution Overview

## Purpose & Scope
Storefront Web (`storefront-web`) is the customer-facing single-page application for ShopLite. It displays the active product catalog with stock status badges, manages a browser-persisted shopping cart with client-side limit guardrails, submits checkout requests with optional discount codes, and lets customers view, pay, or cancel their orders. It does not perform authoritative pricing or stock reservation; those responsibilities stay in `demo-api` and `demo-inventory`.

## Architecture
```mermaid
flowchart TD
  Browser[Customer Browser] --> Web[demo-web Storefront SPA]
  Web -->|GET /api/products| Inv[demo-inventory Inventory Service]
  Web -->|GET/POST /api/orders| Api[demo-api Orders API]
  Web --> LS[(browser-local-storage)]
```

## Technology Stack
| Layer | Technology | Purpose | Source |
| --- | --- | --- | --- |
| Language | TypeScript 5.6 | Type-safe DOM rendering and API client contracts | package.json:13 |
| Build Tool | Vite 5.4 | Dev server, environment injection (`VITE_*`), and production bundling | package.json:14 |
| Client Storage | Browser `localStorage` | Persists cart (`shoplite.cart`) and last customer email (`shoplite.email`) | src/cart.ts:14 |

## Module Inventory
| Module | Path | Responsibility |
| --- | --- | --- |
| Main UI | src/main.ts | Renders catalog, cart, and order cards; wires DOM events and user feedback banners |
| Cart | src/cart.ts | Encapsulates shopping cart state, localStorage persistence, and item/quantity limits |
| API Client | src/api.ts | Wraps `fetch` calls to `demo-inventory` and `demo-api` with typed `ApiError` handling |
| Formatters | src/format.ts | Formats VND currency values, timestamps, and HTML-escaped strings |

## External Integrations
| System | Protocol | Direction | Source |
| --- | --- | --- | --- |
| demo-inventory | HTTP/JSON (REST) | Outbound | src/api.ts:1 |
| demo-api | HTTP/JSON (REST) | Outbound | src/api.ts:2 |
| browser-local-storage | Web Storage API | Both | src/cart.ts:14 |

## Security & Cross-Cutting Concerns
All dynamic strings injected into HTML templates (product names, SKUs) are escaped via `escapeHtml` before rendering (`src/main.ts:29`). Backend errors are parsed into structured `ApiError` instances (`src/api.ts:55`) and surfaced in a unified status banner (`src/main.ts:19`). No customer authentication tokens or payment card details are stored in the browser; only the customer email and cart items are persisted locally (`src/main.ts:15`).
