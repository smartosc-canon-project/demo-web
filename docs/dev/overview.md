---
title: "Storefront Web Solution Overview"
repo: "demo-web"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "dev-lead@shoplite.local"
template: "dev/solution-overview@1.0.0"
source_hash: "sha256:v1:9c7ebb18a35d22ad28c28bbda399a76d75ac7be094b30372b83599582ede6baa"
sources:
  - ".env.example:1"
  - ".env.example:2"
  - "index.html:1"
  - "index.html:11"
  - "index.html:21"
  - "package.json:7"
  - "package.json:13"
  - "package.json:14"
  - "src/api.ts:1"
  - "src/api.ts:2"
  - "src/api.ts:55"
  - "src/api.ts:56"
  - "src/api.ts:59"
  - "src/api.ts:65"
  - "src/api.ts:70"
  - "src/api.ts:72"
  - "src/api.ts:75"
  - "src/api.ts:78"
  - "src/api.ts:81"
  - "src/cart.ts:14"
  - "src/cart.ts:20"
  - "src/cart.ts:67"
  - "src/format.ts:1"
  - "src/format.ts:7"
  - "src/main.ts:15"
  - "src/main.ts:19"
  - "src/main.ts:20"
  - "src/main.ts:24"
  - "src/main.ts:34"
  - "src/main.ts:36"
  - "src/main.ts:50"
  - "src/main.ts:72"
  - "src/main.ts:73"
  - "src/main.ts:76"
  - "src/main.ts:77"
  - "src/main.ts:145"
  - "src/style.css:1"
  - "tsconfig.json:3"
---

# Storefront Web Solution Overview

## Purpose & Scope
Storefront Web (`storefront-web`, repository `demo-web`) is the customer-facing single-page web application for the ShopLite platform. Built with vanilla TypeScript and Vite with zero runtime npm dependencies, it renders the active product catalog with VND prices and stock status badges, manages a `localStorage`-persisted shopping cart with client-side line/quantity/stock guardrails, submits checkout requests with optional discount codes, and lets customers look up, pay, or cancel orders by email. Authoritative product snapshots, discount validation (`SAVE10`, `VIP20`), post-discount shipping calculation, stock reservation/release, and unpaid order expiration remain out of scope for `demo-web` and are owned by `demo-api` (`orders-api`), `demo-inventory` (`inventory-service`), and `demo-worker` (`notify-worker`).

## Architecture
```mermaid
flowchart TD
  Browser["Customer Browser"] --> Web["demo-web (storefront-web SPA)"]
  Web -->|"GET /api/products"| Inv["demo-inventory (inventory-service)"]
  Web -->|"GET/POST /api/orders, /pay, /cancel"| Api["demo-api (orders-api)"]
  Web -->|"Read/Write shoplite.cart & shoplite.email"| LS[("browser-local-storage")]
```

## Technology Stack
| Layer | Technology | Purpose | Source |
| --- | --- | --- | --- |
| Language | TypeScript `^5.6.3` (strict ES2022) | Type-safe DOM manipulation, cart domain logic, and API client contracts | package.json:13 |
| Build Tool | Vite `^5.4.11` | Local dev server (`:5173`), `VITE_*` environment injection, and static ESM production bundling | package.json:14 |
| UI Layer | Vanilla HTML5 / DOM API / CSS | Semantic shell, delegated click/submit listeners, responsive card grid, and zero runtime dependencies | index.html:1 |
| HTTP Client | Browser `fetch` API | Typed JSON wrapper (`request<T>`) with `ApiError` error normalization | src/api.ts:56 |
| Client Storage | Browser `localStorage` | Persists shopping cart (`shoplite.cart`) and last-used customer email (`shoplite.email`) | src/cart.ts:14 |
| Formatting | `Intl.NumberFormat` (`vi-VN`, VND) | Formats Vietnamese Dong currency amounts and localized order timestamps | src/format.ts:1 |

## Module Inventory
| Module | Path | Responsibility |
| --- | --- | --- |
| HTML Shell | index.html | Defines page sections (`#products`, `#cart`, `#checkout`, `#orders`), status banner (`#message`), and module entrypoint |
| Main UI Controller | src/main.ts | Initializes state, renders catalog/cart/order views, handles delegated DOM events, and updates `#message` feedback banners |
| Shopping Cart | src/cart.ts | Encapsulates cart `Map` state, `shoplite.cart` persistence, `MAX_LINES` (10) / `MAX_QUANTITY_PER_LINE` (20) / stock guardrails, and pre-discount shipping estimate |
| Backend API Client | src/api.ts | Configures `VITE_INVENTORY_API` and `VITE_ORDERS_API` endpoints, typed DTOs (`Product`, `Order`, `NewOrder`), `ApiError`, and REST helpers |
| Formatters & Escaping | src/format.ts | Provides VND currency formatter (`money`), locale timestamp formatter (`dateTime`), and HTML entity escaping (`escapeHtml`) |
| Stylesheet | src/style.css | Defines responsive product card grid, form/table layout, error text styling (`.error`), and order status colors (`.status.paid`, `.cancelled`, `.expired`) |

## External Integrations
| System | Protocol | Direction | Source |
| --- | --- | --- | --- |
| demo-inventory | HTTP/JSON (REST) | Outbound | src/api.ts:1 |
| demo-api | HTTP/JSON (REST) | Outbound | src/api.ts:2 |
| browser-local-storage | Web Storage API (localStorage) | Both | src/cart.ts:14 |

## Security & Cross-Cutting Concerns
- **Configuration**: Backend base URLs are read from Vite build-time environment variables `VITE_INVENTORY_API` (default `http://localhost:4001`, `src/api.ts:1`) and `VITE_ORDERS_API` (default `http://localhost:5080`, `src/api.ts:2`), documented in `.env.example` (`.env.example:1`, `.env.example:2`).
- **XSS & Encoding**: `escapeHtml` (`src/format.ts:7`) escapes `[&<>"']` to numeric character references and is consistently applied to all dynamic strings interpolated into `innerHTML`: product names and SKUs (`src/main.ts:34`, `src/main.ts:36`), cart item names and SKUs (`src/main.ts:50`), and order card fields including 8-character `short_id`, status class/label, creation timestamp, line item names, and `data-pay`/`data-cancel` attributes (`src/main.ts:72`, `src/main.ts:73`, `src/main.ts:76`, `src/main.ts:77`). `#message` updates safely via `textContent` (`src/main.ts:20`), and `listOrders`, `payOrder`, and `cancelOrder` all encode dynamic query and path parameters via `encodeURIComponent` (`src/api.ts:72`, `src/api.ts:78`, `src/api.ts:81`).
- **Error Handling**: `request<T>` (`src/api.ts:55`) parses non-2xx JSON bodies into `ApiError(message, code, status)`, defaulting `message` to `"Request failed ({status})"` and `code` to `"UNKNOWN"` (`src/api.ts:65`) — notably triggered when `demo-inventory` returns `{ code, skus }` without a `message` field. `describe(err)` (`src/main.ts:24`) surfaces `ApiError` as `"{message} ({code})"` and non-API/network errors as `"Could not reach the server. Are orders-api and inventory-service running?"` via `showMessage(text, true)` (`src/main.ts:19`). Both `Cart` initialization (`src/cart.ts:20`) and `localStorage.setItem` writes in `Cart.save()` (`src/cart.ts:67`) and checkout email persistence (`src/main.ts:145`) are wrapped in `try/catch` guards so corrupt saved carts or storage quota/privacy-mode errors do not break the UI.
- **HTTP & CORS**: `request<T>` only attaches `Content-Type: application/json` when `init?.body !== undefined` (`src/api.ts:59`), avoiding redundant content-type headers on `GET` and bodyless `POST` requests while relying on CORS headers from `demo-inventory` and `demo-api`.
- **Authentication, Privacy & Testing Gaps**: No authentication tokens, user sessions, or payment credentials exist; only the cart snapshot (`shoplite.cart`) and last customer email (`shoplite.email`, `src/main.ts:15`) are stored locally, and order lookup relies solely on email (`src/api.ts:72`). No automated test runner or client-side telemetry is currently configured in `package.json` (`package.json:7`).
