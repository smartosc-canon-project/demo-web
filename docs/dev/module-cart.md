---
title: "Shopping Cart Module"
module: "Cart"
repo: "demo-web"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "dev-lead@shoplite.local"
template: "dev/module-detail@1.0.0"
source_hash: "sha256:v1:d15cd95ce1c358463b8875cbadde4375c65b271952b076be4cac3cb0f00ea856"
sources:
  - "src/cart.ts:4"
  - "src/cart.ts:5"
  - "src/cart.ts:6"
  - "src/cart.ts:7"
  - "src/cart.ts:9"
  - "src/cart.ts:14"
  - "src/cart.ts:16"
  - "src/cart.ts:19"
  - "src/cart.ts:20"
  - "src/cart.ts:21"
  - "src/cart.ts:28"
  - "src/cart.ts:32"
  - "src/cart.ts:37"
  - "src/cart.ts:38"
  - "src/cart.ts:42"
  - "src/cart.ts:45"
  - "src/cart.ts:46"
  - "src/cart.ts:47"
  - "src/cart.ts:53"
  - "src/cart.ts:61"
  - "src/cart.ts:66"
  - "src/cart.ts:67"
  - "src/cart.ts:68"
  - "src/main.ts:16"
  - "src/main.ts:42"
  - "src/main.ts:101"
  - "src/main.ts:107"
  - "src/main.ts:150"
---

# Shopping Cart Module

## Purpose
The `Cart` module (`src/cart.ts`) owns the client-side shopping cart domain model for `demo-web` (`storefront-web`). It exports the guardrail and pricing constants (`MAX_LINES`, `MAX_QUANTITY_PER_LINE`, `FREE_SHIPPING_THRESHOLD`, `SHIPPING_FEE`), the `CartLine` interface (`{ product: Product, quantity: number }`), and the `Cart` class backed by an internal `Map<string, CartLine>` keyed by product `sku`. `Cart` hydrates saved state from browser `localStorage` under `shoplite.cart`, mirrors the order line and quantity limits enforced by `demo-api` (`orders-api`), checks loaded product stock on additions, computes pre-discount subtotal and estimated VND shipping, and persists every mutation safely inside a `try/catch` boundary.

## Related features
| Feature (features.yaml) | Module's role |
| --- | --- |
| 1.2 Low-Stock & Out-of-Stock Signaling | Enforces `next <= product.stock` in `Cart.add()` and returns `"Only {stock} left of {name}."` when stock would be exceeded |
| 2.1 Persistent Shopping Cart & Guardrails | Persists `CartLine[]` to `shoplite.cart`, restores on construction, enforces `MAX_LINES` (10) and `MAX_QUANTITY_PER_LINE` (20), and supports `add`, `remove`, and `clear` |
| 2.2 Pricing, Discount Codes & Free Shipping | Computes pre-discount `subtotal` and `estimatedShipping` (`0` VND at `>= 500,000` VND, `30,000` VND otherwise) displayed in the cart summary |
| 3.1 End-to-End Order Placement & Checkout | Supplies `cart.items` to `#checkout` validation and `POST /api/orders` payload construction, then resets via `cart.clear()` on success |

## Design
```mermaid
flowchart TD
  Main["src/main.ts (UI Controller)"] -->|"new Cart()"| Init["Cart.constructor()"]
  Init -->|"Read & JSON.parse shoplite.cart (try/catch)"| LS[("browser-local-storage")]
  Main -->|"add(product) / remove(sku) / clear()"| Mutate["Validate limits & mutate Map<sku, CartLine>"]
  Mutate -->|"save() (try/catch)"| LS
  Main -->|"items / subtotal / estimatedShipping"| Read["Computed getters"]
```

## Main functions
| Function | Input | Output | Source |
| --- | --- | --- | --- |
| `Cart.constructor` | none | `Cart` (hydrates `lines` from `shoplite.cart`) | src/cart.ts:19 |
| `Cart.items` (getter) | none | `CartLine[]` | src/cart.ts:28 |
| `Cart.subtotal` (getter) | none | `number` (pre-discount VND sum) | src/cart.ts:32 |
| `Cart.estimatedShipping` (getter) | none | `number` (`0` or `30_000` VND) | src/cart.ts:37 |
| `Cart.add` | `product: Product` | `string \| null` (error message or `null` on success) | src/cart.ts:42 |
| `Cart.remove` | `sku: string` | `void` | src/cart.ts:53 |
| `Cart.clear` | none | `void` | src/cart.ts:61 |
| `Cart.save` (private) | none | `void` | src/cart.ts:66 |

## Integrations
| System | Protocol | Direction | Notes |
| --- | --- | --- | --- |
| browser-local-storage | Web Storage API (localStorage) | Both | Reads JSON array under key `shoplite.cart` in `Cart.constructor` (`src/cart.ts:21`) and writes serialized `this.items` in `Cart.save()` (`src/cart.ts:68`) |

## Configuration
| Variable | Default | Description |
| --- | --- | --- |
| `MAX_LINES` | `10` | Maximum distinct SKUs allowed in a cart; mirrors `demo-api` `MaxLinesPerOrder` (`src/cart.ts:4`) |
| `MAX_QUANTITY_PER_LINE` | `20` | Maximum units per SKU; mirrors `demo-api` `MaxQuantityPerLine` (`src/cart.ts:5`) |
| `FREE_SHIPPING_THRESHOLD` | `500000` | Pre-discount VND subtotal threshold at or above which `estimatedShipping` is `0` VND (`src/cart.ts:6`) |
| `SHIPPING_FEE` | `30000` | Standard pre-discount VND shipping estimate when `subtotal < 500_000` (`src/cart.ts:7`) |
| `STORAGE_KEY` | `shoplite.cart` | Browser `localStorage` key storing serialized `CartLine[]` JSON (`src/cart.ts:14`) |

## Errors & exceptions
- Corrupt or unreadable `shoplite.cart` (`src/cart.ts:20`): Caught in `Cart.constructor` `try/catch`; invalid JSON or inaccessible storage is silently discarded so the cart starts empty without throwing.
- `localStorage.setItem` failure (`src/cart.ts:67`): Caught in `Cart.save()` `try/catch`; quota exceeded or privacy-mode storage exceptions are ignored silently while in-memory `Map` state remains usable for the current page session.
- Cart guardrail rejections (`src/cart.ts:45`, `src/cart.ts:46`, `src/cart.ts:47`): `Cart.add(product)` does not throw; it returns a human-readable validation message (`"A cart can hold at most 10 different products."`, `"At most 20 units per product."`, or `"Only {stock} left of {name}."`) which `src/main.ts:101` renders in `#message` with `.error` styling.
