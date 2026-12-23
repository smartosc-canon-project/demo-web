---
title: "Backend API Client Module"
module: "api"
repo: "demo-web"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "dev-lead@shoplite.local"
template: "dev/module-detail@1.0.0"
source_hash: "sha256:v1:103180a82ce09a688e63cd1803b5606c155aa96969715433c691375727916949"
sources:
  - ".env.example:1"
  - ".env.example:2"
  - "src/api.ts:1"
  - "src/api.ts:2"
  - "src/api.ts:4"
  - "src/api.ts:13"
  - "src/api.ts:15"
  - "src/api.ts:23"
  - "src/api.ts:38"
  - "src/api.ts:45"
  - "src/api.ts:46"
  - "src/api.ts:55"
  - "src/api.ts:56"
  - "src/api.ts:59"
  - "src/api.ts:65"
  - "src/api.ts:70"
  - "src/api.ts:72"
  - "src/api.ts:75"
  - "src/api.ts:78"
  - "src/api.ts:81"
  - "src/main.ts:24"
  - "src/main.ts:25"
---

# Backend API Client Module

## Purpose
The `api` module (`src/api.ts`) encapsulates all HTTP/JSON communication from `demo-web` (`storefront-web`) to `demo-inventory` (`inventory-service`) and `demo-api` (`orders-api`). It resolves backend base URLs from Vite environment variables (`VITE_INVENTORY_API`, `VITE_ORDERS_API`), defines the shared TypeScript wire contracts (`Product`, `OrderStatus`, `OrderLine`, `Order`, `NewOrder`), normalizes non-2xx backend responses into typed `ApiError` instances via the internal `request<T>` `fetch` wrapper (attaching `Content-Type: application/json` only when a request body is present), and exposes five endpoint helpers (`listProducts`, `listOrders`, `createOrder`, `payOrder`, `cancelOrder`) with URL-encoded dynamic parameters.

## Related features
| Feature (features.yaml) | Module's role |
| --- | --- |
| 1.1 Product Catalog Browsing | Calls `GET /api/products` on `demo-inventory` via `listProducts()` and types each `Product` record |
| 1.2 Low-Stock & Out-of-Stock Signaling | Carries `Product.stock` and `Product.lowStock` fields from `demo-inventory` to the UI renderer |
| 2.2 Pricing, Discount Codes & Free Shipping | Transmits `NewOrder.discountCode` on checkout and returns authoritative `Order` pricing totals (`subtotal`, `discount`, `shippingFee`, `total`) |
| 3.1 End-to-End Order Placement & Checkout | Submits checkout payloads via `createOrder()` (`POST /api/orders`) and surfaces backend validation or reservation errors via `ApiError` |
| 3.2 Customer Order History & Filtering | Fetches customer orders via `listOrders(email)` (`GET /api/orders?email=...`) with URL-encoded email query parameter |
| 3.3 Order Payment Within 30-Minute Window | Executes `payOrder(id)` (`POST /api/orders/{id}/pay`) with URL-encoded order ID |
| 3.4 Order Cancellation, Stock Release & Refund Tracking | Executes `cancelOrder(id)` (`POST /api/orders/{id}/cancel`) with URL-encoded order ID and exposes `Order.refundDue` |

## Design
```mermaid
flowchart TD
  Main["src/main.ts (UI Controller)"] -->|"listProducts()"| Req["request<T>(url, init)"]
  Main -->|"listOrders() / createOrder() / payOrder() / cancelOrder()"| Req
  Req -->|"Add Content-Type JSON only when init.body !== undefined"| Fetch["Browser fetch()"]
  Fetch -->|"GET /api/products"| Inv["demo-inventory (inventory-service)"]
  Fetch -->|"GET/POST /api/orders, /pay, /cancel"| Api["demo-api (orders-api)"]
  Fetch -->|"2xx OK"| Parse["Return response.json() as T"]
  Fetch -->|"Non-2xx"| Err["Throw ApiError(message, code, status)"]
```

## Main functions
| Function | Input | Output | Source |
| --- | --- | --- | --- |
| `ApiError.constructor` | `message: string, code: string, status: number` | `ApiError` | src/api.ts:46 |
| `request<T>` (internal) | `url: string, init?: RequestInit` | `Promise<T>` | src/api.ts:55 |
| `listProducts` | none | `Promise<Product[]>` | src/api.ts:70 |
| `listOrders` | `email: string` | `Promise<Order[]>` | src/api.ts:72 |
| `createOrder` | `order: NewOrder` | `Promise<Order>` | src/api.ts:75 |
| `payOrder` | `id: string` | `Promise<Order>` | src/api.ts:78 |
| `cancelOrder` | `id: string` | `Promise<Order>` | src/api.ts:81 |

## Integrations
| System | Protocol | Direction | Notes |
| --- | --- | --- | --- |
| demo-inventory | HTTP/JSON (REST) | Outbound | Calls `GET /api/products` via `listProducts()` (`src/api.ts:70`) using `VITE_INVENTORY_API` |
| demo-api | HTTP/JSON (REST) | Outbound | Calls `GET /api/orders?email=`, `POST /api/orders`, `POST /api/orders/{id}/pay`, and `POST /api/orders/{id}/cancel` using `VITE_ORDERS_API` with `encodeURIComponent` on email and order IDs (`src/api.ts:72`, `src/api.ts:75`, `src/api.ts:78`, `src/api.ts:81`) |

## Configuration
| Variable | Default | Description |
| --- | --- | --- |
| `VITE_INVENTORY_API` | `http://localhost:4001` | Base URL for `demo-inventory` (`inventory-service`), read via `import.meta.env.VITE_INVENTORY_API` (`src/api.ts:1`) and documented in `.env.example:1` |
| `VITE_ORDERS_API` | `http://localhost:5080` | Base URL for `demo-api` (`orders-api`), read via `import.meta.env.VITE_ORDERS_API` (`src/api.ts:2`) and documented in `.env.example:2` |

## Errors & exceptions
- `ApiError` (`src/api.ts:45`, `src/api.ts:65`): Thrown by `request<T>` on any non-2xx HTTP response. Parses the JSON body with fallback `{}` and constructs `ApiError(body.message ?? "Request failed ({status})", body.code ?? "UNKNOWN", response.status)` — ensuring `demo-inventory` `{ code, skus }` responses without a `message` field still produce a clear error string. Callers in `src/main.ts:25` format it as `"{err.message} ({err.code})"`.
- Network / CORS `TypeError` (`src/api.ts:56`): Thrown directly by `fetch()` when a backend is unreachable or rejects CORS; caught by `describe(err)` in `src/main.ts:24` and surfaced as `"Could not reach the server. Are orders-api and inventory-service running?"`.
