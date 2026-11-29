# API Documentation

**E-Commerce Platform — REST API v1**

> Reference for the backend described in `project-requirements.md` (SRS §8).
> SFY Technology Corporation Pvt. Ltd.

| Item | Detail |
| --- | --- |
| **API version** | v1 |
| **Base path** | `/api/v1` |
| **Format** | JSON (`application/json`) |
| **Auth** | Session cookie (default) or Bearer token |
| **Currency** | BDT, stored as integer paisa |
| **Time zone** | UTC (ISO 8601) |
| **Status** | Design reference — implement alongside Phase 1 of the development plan |

---

## Contents

1. [Overview](#1-overview)
2. [Conventions](#2-conventions)
3. [Authentication and authorization](#3-authentication-and-authorization)
4. [Core data models](#4-core-data-models)
5. [Endpoint reference](#5-endpoint-reference)
6. [Status enums and transitions](#6-status-enums-and-transitions)
7. [Error code reference](#7-error-code-reference)
8. [Security notes](#8-security-notes)
9. [Versioning and changelog](#9-versioning-and-changelog)

**Legend**

| Symbol | Meaning |
| :---: | --- |
| ✚ | Supporting endpoint implied by the requirements but not listed by name in SRS §8 |
| 🔒 | Requires authentication |
| 🛡️ | Requires an admin role or a specific permission |

---

## 1. Overview

### 1.1 Base URLs

| Environment | Base URL |
| --- | --- |
| Local | `http://localhost:5000/api/v1` |
| Staging | `https://staging-api.example.com/api/v1` |
| Production | `https://api.example.com/api/v1` |

Health check lives outside the version prefix: `GET /health`.

### 1.2 Quick start

```bash
# 1. Log in and keep the session cookie
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"email":"customer@example.com","password":"Str0ngPassw0rd"}'

# 2. Call a protected endpoint
curl http://localhost:5000/api/v1/cart \
  -b cookies.txt
```

### 1.3 Request requirements

| Requirement | Rule |
| --- | --- |
| `Content-Type` | `application/json` for JSON bodies; `multipart/form-data` for uploads |
| `Accept` | `application/json` |
| `X-Request-Id` | Optional client-supplied ID, echoed back for tracing |
| `Idempotency-Key` | Required on order creation, payment initialization, and refunds |
| `X-CSRF-Token` | Required for cookie-authenticated `POST`, `PATCH`, `DELETE` |
| Max body size | 1 MB JSON; 10 MB per upload request |

---

## 2. Conventions

### 2.1 Response envelope

**Success**

```json
{
  "success": true,
  "data": {},
  "meta": {}
}
```

**Error**

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Not enough stock for this item.",
    "details": [
      { "field": "items[0].quantity", "message": "Only 2 left in stock." }
    ]
  },
  "requestId": "req_01J8X9K2"
}
```

| Field | Notes |
| --- | --- |
| `data` | Object or array; `null` on error |
| `meta` | Pagination or summary data; omitted when empty |
| `error.code` | Stable machine-readable code — see [§7](#7-error-code-reference) |
| `error.details` | Optional array of field-level problems |
| `requestId` | Always present on errors; quote it in support requests |

### 2.2 HTTP status codes

| Code | Used for |
| :---: | --- |
| `200` | Successful read or update |
| `201` | Resource created |
| `202` | Accepted for async processing (email, webhook queue) |
| `204` | Success with no body (delete, logout) |
| `400` | Malformed request |
| `401` | Missing or invalid session |
| `402` | Payment declined by the gateway |
| `403` | Authenticated but not allowed |
| `404` | Resource not found or not owned by the caller |
| `409` | Conflict: duplicate, stock, state, idempotency |
| `422` | Validation failed |
| `429` | Rate limit exceeded |
| `500` | Unhandled server error |
| `503` | Dependency unavailable (database, gateway) |

### 2.3 Data conventions

| Type | Convention | Example |
| --- | --- | --- |
| **IDs** | 24-character hex string | `"65f1c2a9b3d4e5f6a7b8c9d0"` |
| **Money** | Integer in paisa (1 BDT = 100 paisa) | `129900` = ৳1,299.00 |
| **Currency** | ISO 4217 code alongside every amount | `"BDT"` |
| **Dates** | ISO 8601, UTC | `"2026-11-29T10:15:30.000Z"` |
| **Booleans** | `true` / `false` | `"isFeatured": true` |
| **Enums** | lowercase snake_case | `"out_for_delivery"` |
| **Order number** | Human-readable | `"ORD-20261129-0007"` |
| **Nulls** | Explicit `null`, never omitted | `"coupon": null` |

> **Never** send or accept floating-point money. The server recalculates every total.

### 2.4 Pagination

Request:

```text
GET /products?page=2&limit=20
```

| Parameter | Default | Max | Notes |
| --- | :---: | :---: | --- |
| `page` | 1 | — | 1-based |
| `limit` | 20 | 100 | Values above 100 are clamped |

Response `meta`:

```json
{
  "page": 2,
  "limit": 20,
  "total": 137,
  "totalPages": 7,
  "hasNextPage": true,
  "hasPrevPage": true
}
```

### 2.5 Filtering and sorting

| Pattern | Example |
| --- | --- |
| Equality | `?status=confirmed` |
| Multiple values | `?status=confirmed,processing` |
| Range | `?minPrice=10000&maxPrice=500000` |
| Date range | `?from=2026-11-01&to=2026-11-30` |
| Search | `?q=wireless+earbuds` |
| Attributes | `?attributes=color:black,size:m` |
| Sort | `?sort=price_asc` |

**Product sort values:** `newest`, `oldest`, `price_asc`, `price_desc`, `rating`, `popular`, `best_selling`.

**Default sort** for admin lists is `newest`. Unknown sort values return `422`.

### 2.6 Idempotency

Required on `POST /orders`, `POST /payments/initialize`, and `POST /payments/:id/refund`.

```text
Idempotency-Key: 6f1c9a3e-7b2d-4c88-9f10-2a5e6d7c8b90
```

| Situation | Result |
| --- | --- |
| First request | Processed normally |
| Same key, same body, within 24 h | Original response replayed with `Idempotent-Replay: true` |
| Same key, different body | `409 DUPLICATE_REQUEST` |
| Key older than 24 h | Treated as a new request |

### 2.7 Rate limits

| Scope | Limit | Window |
| --- | --- | --- |
| `POST /auth/login`, `/auth/register`, `/auth/forgot-password` | 10 requests per IP | 1 minute |
| Authenticated requests | 300 requests per user | 1 minute |
| `GET /products/search` | 60 requests per IP | 1 minute |
| Payment endpoints | 20 requests per user | 1 minute |
| Uploads | 30 requests per user | 1 hour |
| Webhooks | Not rate-limited — signature verified | — |

Every response includes `RateLimit-Limit`, `RateLimit-Remaining`, and `RateLimit-Reset`. A `429` also includes `Retry-After` in seconds.

### 2.8 Caching

| Endpoint type | Header |
| --- | --- |
| Public catalog reads | `Cache-Control: public, max-age=60, stale-while-revalidate=300` |
| Authenticated reads | `Cache-Control: private, no-store` |
| Mutations | `Cache-Control: no-store` |

Use `ETag` / `If-None-Match` on product and category reads; `304` responses carry no body.

---

## 3. Authentication and authorization

### 3.1 How authentication works

The API supports two client styles:

| Client | Mechanism |
| --- | --- |
| Browser (Next.js) | HttpOnly session cookie `sid`, `Secure`, `SameSite=Lax` |
| Mobile, scripts, integrations | `Authorization: Bearer <accessToken>` |

| Token | Lifetime | Notes |
| --- | --- | --- |
| Session | 7 days rolling | Revoked on logout or password change |
| Access token | 15 minutes | Returned by login and refresh |
| Refresh token | 30 days | Rotated on every use; reuse revokes the family |
| Email verification token | 24 hours | Single use |
| Password reset token | 30 minutes | Single use |

### 3.2 CSRF

Cookie-authenticated state-changing requests must send `X-CSRF-Token`, issued by `GET /auth/me` as `csrfToken` and mirrored in a readable `csrf` cookie. Requests without a matching token return `403 CSRF_INVALID`.

Bearer-token requests are exempt.

### 3.3 Roles

| Role | Scope |
| --- | --- |
| `guest` | Public endpoints only |
| `customer` | Own cart, orders, addresses, reviews |
| `admin` | Business operations |
| `super_admin` | Everything, including admin and role management |

Additional staff roles — `order_manager`, `inventory_manager`, `support_agent` — use the permission system rather than hard-coded role checks.

### 3.4 Permissions

Admin endpoints check a permission string, not just a role:

```text
products:read      products:write
orders:read        orders:write
inventory:read     inventory:write
customers:read     payments:read
payments:refund    coupons:write
content:write      reports:read
admins:manage      settings:manage
```

`GET /auth/me` returns the caller's effective permissions so the UI can hide unavailable actions. The server enforces them regardless of what the UI shows.

### 3.5 Ownership rules

| Resource | Rule |
| --- | --- |
| Cart, wishlist, addresses | Owner only |
| Orders | Owner or admin with `orders:read` |
| Reviews | Author may edit or delete; anyone may report |
| Payment records | Owner may read own; refunds are admin-only |
| Uploaded images | Owner may delete own |

Accessing someone else's resource returns `404`, not `403`, to avoid confirming that it exists.

---

## 4. Core data models

### 4.1 User

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `name` | string | 2–80 characters |
| `email` | string | Unique, lowercased |
| `phone` | string \| null | E.164 or BD local format |
| `role` | enum | `customer`, `admin`, `super_admin`, staff roles |
| `permissions` | string[] | Effective permissions |
| `avatarUrl` | string \| null | |
| `emailVerified` | boolean | |
| `status` | enum | `active`, `suspended`, `pending_deletion` |
| `createdAt` | string | |

Password hashes and reset tokens are never returned.

### 4.2 Address

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `label` | string | e.g. "Home", "Office" |
| `recipientName` | string | |
| `phone` | string | |
| `division` | string | |
| `district` | string | |
| `upazila` | string | Upazila / Thana |
| `area` | string \| null | |
| `street` | string | |
| `postalCode` | string \| null | |
| `deliveryInstructions` | string \| null | |
| `isDefault` | boolean | One default per customer |

### 4.3 Product summary

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `name` | string | |
| `slug` | string | Unique |
| `sku` | string | Unique |
| `image` | object \| null | `{ url, alt }` primary image |
| `regularPrice` | integer | Paisa |
| `sellingPrice` | integer | Paisa |
| `discountPercent` | integer | 0–100, derived |
| `currency` | string | `BDT` |
| `rating` | object | `{ average: 4.6, count: 128 }` |
| `stockStatus` | enum | `in_stock`, `low_stock`, `out_of_stock` |
| `isFeatured` | boolean | |
| `isBestSeller` | boolean | |

### 4.4 Product detail

Extends the summary with:

| Field | Type | Notes |
| --- | --- | --- |
| `description` | string | HTML from rich text editor |
| `shortDescription` | string | |
| `category` | object | `{ id, name, slug }` |
| `brand` | object \| null | `{ id, name, slug }` |
| `images` | object[] | `{ url, alt, isPrimary, sortOrder }` |
| `videos` | string[] | Optional |
| `variants` | Variant[] | Empty when the product has no options |
| `specifications` | object | Key–value map |
| `relatedProducts` | ProductSummary[] | Up to 8 |
| `status` | enum | `draft`, `published`, `archived` |
| `createdAt` | string | |
| `updatedAt` | string | |

### 4.5 Variant

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `sku` | string | Unique |
| `attributes` | object | `{ "color": "black", "size": "m" }` |
| `price` | integer | Overrides product price when set |
| `stock` | integer | Independent per variant |
| `image` | object \| null | |

### 4.6 Cart

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `items` | CartItem[] | |
| `coupon` | object \| null | `{ code, type, discountAmount }` |
| `totals` | object | See below |
| `updatedAt` | string | |

**CartItem**

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Cart line ID |
| `productId` | string | |
| `name` | string | |
| `slug` | string | |
| `image` | object \| null | |
| `variant` | object \| null | `{ id, attributes }` |
| `unitPrice` | integer | Current server price |
| `quantity` | integer | |
| `lineTotal` | integer | `unitPrice × quantity` |
| `stockAvailable` | integer | |
| `priceChanged` | boolean | `true` when the price moved since it was added |
| `isAvailable` | boolean | `false` when delisted or out of stock |

**Totals**

| Field | Notes |
| --- | --- |
| `subtotal` | Sum of line totals |
| `discount` | Coupon plus automatic discounts |
| `shipping` | 0 when free-delivery threshold is met |
| `tax` | 0 unless tax is configured |
| `total` | `subtotal − discount + shipping + tax` |
| `currency` | `BDT` |

### 4.7 Order

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `orderNumber` | string | `ORD-YYYYMMDD-NNNN` |
| `status` | enum | See [§6](#6-status-enums-and-transitions) |
| `paymentStatus` | enum | |
| `items` | OrderItem[] | Frozen snapshots |
| `shippingAddress` | object | Snapshot, not a live reference |
| `deliveryMethod` | enum | `standard`, `express`, `pickup` |
| `subtotal` | integer | |
| `discount` | integer | |
| `shipping` | integer | |
| `tax` | integer | |
| `total` | integer | |
| `currency` | string | |
| `couponCode` | string \| null | |
| `customerNote` | string \| null | |
| `timeline` | object[] | `{ status, note, actorType, at }` |
| `createdAt` | string | |

**OrderItem**

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `productId` | string | |
| `variantId` | string \| null | |
| `name` | string | Snapshot at purchase time |
| `sku` | string | Snapshot |
| `image` | object \| null | Snapshot |
| `attributes` | object \| null | Snapshot |
| `unitPrice` | integer | Snapshot |
| `quantity` | integer | |
| `lineTotal` | integer | |
| `reviewed` | boolean | Whether a review exists for this line |

### 4.8 Payment

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `orderId` | string | |
| `provider` | enum | `cod`, `sslcommerz`, `bkash`, `nagad`, `rocket` |
| `method` | string \| null | Card, mobile wallet, etc. |
| `amount` | integer | |
| `currency` | string | |
| `status` | enum | See [§6](#6-status-enums-and-transitions) |
| `transactionId` | string \| null | Gateway reference |
| `failureReason` | string \| null | |
| `createdAt` | string | |

### 4.9 Review

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `productId` | string | |
| `orderItemId` | string | Proof of purchase |
| `customer` | object | `{ id, name, avatarUrl }` |
| `rating` | integer | 1–5 |
| `title` | string \| null | |
| `comment` | string | |
| `images` | string[] | Optional |
| `isVerifiedPurchase` | boolean | |
| `status` | enum | `pending`, `approved`, `hidden`, `reported` |
| `createdAt` | string | |

### 4.10 Notification

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | |
| `type` | enum | `order_placed`, `payment_confirmed`, `order_shipped`, `order_delivered`, `order_cancelled`, `refund_processed`, `price_drop`, `promotion`, `security` |
| `title` | string | |
| `message` | string | |
| `link` | string \| null | In-app route |
| `isRead` | boolean | |
| `createdAt` | string | |

---

## 5. Endpoint reference

### 5.1 Authentication

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `POST` | `/auth/register` | Public | Create a customer account |
| `POST` | `/auth/login` | Public | Start a session |
| `POST` | `/auth/logout` | 🔒 | End the session |
| `GET` | `/auth/me` | 🔒 | Current user, role, permissions, CSRF token |
| `POST` | `/auth/forgot-password` | Public | Request a reset link |
| `POST` | `/auth/reset-password` | Public | Set a new password |
| `POST` | `/auth/verify-email` | Public | Confirm an email address |
| `POST` | `/auth/refresh` | Public | Rotate the session or access token |
| `GET` | `/auth/google` | Public | Start Google sign-in ✚ |
| `GET` | `/auth/google/callback` | Public | Google redirect handler ✚ |

#### `POST /auth/register`

| Field | Type | Required | Rules |
| --- | --- | :---: | --- |
| `name` | string | Yes | 2–80 characters |
| `email` | string | Yes | Valid, unique |
| `password` | string | Yes | Min 8, one letter, one number |
| `phone` | string | No | Valid BD number |

**201 Created**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "65f1c2a9b3d4e5f6a7b8c9d0",
      "name": "Ayesha Rahman",
      "email": "ayesha@example.com",
      "role": "customer",
      "emailVerified": false,
      "status": "active",
      "createdAt": "2026-11-29T10:15:30.000Z"
    },
    "message": "Verification email sent."
  }
}
```

| Error | When |
| --- | --- |
| `409 EMAIL_ALREADY_EXISTS` | Email already registered |
| `422 VALIDATION_ERROR` | Field rules failed |

#### `POST /auth/login`

```json
{
  "email": "ayesha@example.com",
  "password": "Str0ngPassw0rd",
  "rememberMe": true
}
```

**200 OK** — sets the `sid` cookie and returns:

```json
{
  "success": true,
  "data": {
    "user": { "id": "65f1...", "name": "Ayesha Rahman", "role": "customer" },
    "accessToken": "eyJhbGciOi...",
    "expiresIn": 900,
    "csrfToken": "c1f9a7e2..."
  }
}
```

| Error | When |
| --- | --- |
| `401 INVALID_CREDENTIALS` | Wrong email or password |
| `403 EMAIL_NOT_VERIFIED` | Verification required by configuration |
| `403 ACCOUNT_SUSPENDED` | Account suspended by admin |
| `429 RATE_LIMITED` | More than 10 attempts per minute |

#### `GET /auth/me`

Returns the profile plus `role`, `permissions[]`, and `csrfToken`. Called after page load to hydrate the client session.

#### `POST /auth/forgot-password`

Accepts `{ "email": "..." }` and always returns **202 Accepted**, whether or not the account exists. This prevents account enumeration.

#### `POST /auth/reset-password`

```json
{ "token": "single-use-token", "password": "NewStr0ngPassw0rd" }
```

Invalidates all existing sessions on success.

#### `POST /auth/refresh`

Accepts the refresh cookie or `{ "refreshToken": "..." }`. Returns a new access token and rotates the refresh token. Reuse of an old refresh token returns `401 SESSION_EXPIRED` and revokes the family.

---

### 5.2 Catalog

All catalog reads are public. Admin writes are documented in [§5.10.2](#5102-products).

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/products` | List and filter products |
| `GET` | `/products/search` | Search by keyword |
| `GET` | `/products/featured` | Admin-selected products |
| `GET` | `/products/best-sellers` | Ranked by sales |
| `GET` | `/products/new-arrivals` | Recently published |
| `GET` | `/products/:slug` | Full product detail |
| `GET` | `/categories` | Category tree |
| `GET` | `/categories/:slug` | Category with children |
| `GET` | `/brands` | All brands |
| `POST` | `/newsletter/subscribe` | Newsletter signup ✚ |

#### `GET /products`

| Parameter | Type | Notes |
| --- | --- | --- |
| `page`, `limit` | integer | Pagination |
| `q` | string | Keyword search |
| `category` | string | Category slug |
| `subcategory` | string | Subcategory slug |
| `brand` | string | Brand slug, comma-separated for multiple |
| `minPrice`, `maxPrice` | integer | Paisa |
| `rating` | integer | Minimum average rating (1–5) |
| `inStock` | boolean | `true` excludes out-of-stock items |
| `discount` | boolean | `true` returns discounted products only |
| `attributes` | string | `color:black,size:m` |
| `sort` | enum | See [§2.5](#25-filtering-and-sorting) |

**200 OK**

```json
{
  "success": true,
  "data": [
    {
      "id": "65f1c2a9b3d4e5f6a7b8c9d0",
      "name": "Wireless Noise-Cancelling Headphones",
      "slug": "wireless-noise-cancelling-headphones",
      "sku": "AUD-NC-001",
      "image": { "url": "https://cdn.example.com/p/aud-nc-001.jpg", "alt": "Black over-ear headphones" },
      "regularPrice": 1599000,
      "sellingPrice": 1299000,
      "discountPercent": 19,
      "currency": "BDT",
      "rating": { "average": 4.6, "count": 128 },
      "stockStatus": "in_stock",
      "isFeatured": true,
      "isBestSeller": true
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 137,
    "totalPages": 7,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}
```

#### `GET /products/:slug`

Returns the full [Product detail](#44-product-detail) model, including variants and up to 8 related products. Returns `404 PRODUCT_NOT_FOUND` when the product is not published, unless the caller is an admin.

#### `GET /categories`

Returns a nested tree:

```json
{
  "success": true,
  "data": [
    {
      "id": "65f1...",
      "name": "Electronics",
      "slug": "electronics",
      "image": { "url": "https://cdn.example.com/c/electronics.jpg" },
      "productCount": 84,
      "children": [
        { "id": "65f2...", "name": "Smartphones", "slug": "smartphones", "productCount": 31, "children": [] },
        { "id": "65f3...", "name": "Laptops", "slug": "laptops", "productCount": 22, "children": [] }
      ]
    }
  ]
}
```

#### `POST /newsletter/subscribe`

```json
{ "email": "ayesha@example.com", "consent": true }
```

Returns **202 Accepted** whether or not the address is already subscribed, so the endpoint cannot be used to probe for existing customers. Sends a double opt-in email when that setting is enabled.

#### `/products/featured`, `/products/best-sellers`, `/products/new-arrivals`

Accept the same pagination and filter parameters as `/products`, minus `sort`. Each returns the standard paginated envelope.

---

### 5.3 Cart and wishlist

Cart endpoints require authentication. Guest carts are stored client-side and merged on login.

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `GET` | `/cart` | 🔒 | Current cart with server totals |
| `POST` | `/cart/items` | 🔒 | Add an item |
| `PATCH` | `/cart/items/:id` | 🔒 | Change quantity or variant |
| `DELETE` | `/cart/items/:id` | 🔒 | Remove an item |
| `DELETE` | `/cart` | 🔒 | Clear the cart |
| `POST` | `/cart/coupon` | 🔒 | Apply a coupon ✚ |
| `DELETE` | `/cart/coupon` | 🔒 | Remove the coupon ✚ |
| `GET` | `/wishlist` | 🔒 | Saved products |
| `POST` | `/wishlist/items` | 🔒 | Save a product |
| `DELETE` | `/wishlist/items/:id` | 🔒 | Remove a saved product |
| `POST` | `/wishlist/items/:id/move-to-cart` | 🔒 | Move to cart ✚ |

#### `GET /cart`

```json
{
  "success": true,
  "data": {
    "id": "65f9...",
    "items": [
      {
        "id": "65fa...",
        "productId": "65f1c2a9b3d4e5f6a7b8c9d0",
        "name": "Wireless Noise-Cancelling Headphones",
        "slug": "wireless-noise-cancelling-headphones",
        "image": { "url": "https://cdn.example.com/p/aud-nc-001.jpg", "alt": "Black headphones" },
        "variant": { "id": "65fb...", "attributes": { "color": "black" } },
        "unitPrice": 1299000,
        "quantity": 1,
        "lineTotal": 1299000,
        "stockAvailable": 12,
        "priceChanged": false,
        "isAvailable": true
      }
    ],
    "coupon": { "code": "EID25", "type": "percentage", "discountAmount": 324750 },
    "totals": {
      "subtotal": 1299000,
      "discount": 324750,
      "shipping": 6000,
      "tax": 0,
      "total": 980250,
      "currency": "BDT"
    },
    "updatedAt": "2026-11-29T10:20:00.000Z"
  }
}
```

#### `POST /cart/items`

```json
{ "productId": "65f1c2a9b3d4e5f6a7b8c9d0", "variantId": "65fb...", "quantity": 1 }
```

| Error | When |
| --- | --- |
| `404 PRODUCT_NOT_FOUND` | Product missing or unpublished |
| `409 PRODUCT_UNAVAILABLE` | Delisted or out of stock |
| `422 VARIANT_REQUIRED` | Product has options but no `variantId` sent |
| `409 INSUFFICIENT_STOCK` | Requested quantity exceeds stock |

Adding an item that already exists merges quantities, capped at available stock.

#### `PATCH /cart/items/:id`

```json
{ "quantity": 2 }
```

Returns the full cart. `quantity: 0` removes the line.

#### `POST /cart/coupon`

```json
{ "code": "EID25" }
```

**200 OK** returns the updated cart. Invalid coupons return:

| Error | When |
| --- | --- |
| `422 COUPON_INVALID` | Unknown code |
| `422 COUPON_EXPIRED` | Outside the start/end window |
| `422 COUPON_MIN_ORDER` | Cart below the minimum amount |
| `422 COUPON_LIMIT_REACHED` | Global or per-customer limit reached |
| `422 COUPON_NOT_APPLICABLE` | No eligible items in the cart |

#### Cart rules

- Every response is recalculated on the server; client totals are ignored.
- `priceChanged: true` tells the UI to show a notice before checkout.
- Items that became unavailable stay in the cart with `isAvailable: false` and are excluded from totals.
- The cart persists for logged-in customers until cleared or ordered.

#### Wishlist

`POST /wishlist/items` takes `{ "productId": "...", "variantId": null }`. `GET /wishlist` returns product summaries plus `addedAt` and current `stockStatus`. Duplicate saves return `200` with the existing entry.

---

### 5.4 Orders

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `POST` | `/orders` | 🔒 | Place an order |
| `GET` | `/orders/my-orders` | 🔒 | Customer order history |
| `GET` | `/orders/:id` | 🔒 | Order detail |
| `POST` | `/orders/:id/cancel` | 🔒 | Cancel an eligible order |
| `POST` | `/orders/:id/return` | 🔒 | Request a return |
| `GET` | `/orders/:id/tracking` | 🔒 | Tracking events |
| `GET` | `/orders/:id/invoice` | 🔒 | Invoice PDF ✚ |
| `POST` | `/orders/:id/reorder` | 🔒 | Add past items to cart ✚ |
| `GET` | `/orders` | 🛡️ | All orders (admin) |
| `PATCH` | `/orders/:id/status` | 🛡️ | Update status (admin) |

#### `POST /orders`

Headers: `Idempotency-Key` (required).

```json
{
  "source": "cart",
  "shippingAddressId": "65fc...",
  "billingAddressId": null,
  "deliveryMethod": "standard",
  "paymentMethod": "bkash",
  "customerNote": "Please call before delivery.",
  "couponCode": "EID25"
}
```

For a direct "Buy now" purchase, send `source: "buy_now"` with an `items` array of `{ productId, variantId, quantity }` instead of relying on the cart.

| Field | Type | Required | Notes |
| --- | --- | :---: | --- |
| `source` | enum | Yes | `cart` or `buy_now` |
| `shippingAddressId` | string | Yes* | Existing saved address |
| `shippingAddress` | object | Yes* | Inline address for a new one |
| `deliveryMethod` | enum | Yes | `standard`, `express`, `pickup` |
| `paymentMethod` | enum | Yes | `cod`, `bkash`, `nagad`, `rocket`, `card`, `sslcommerz` |
| `customerNote` | string | No | Max 500 characters |
| `couponCode` | string | No | Re-validated server-side |

\* One of `shippingAddressId` or `shippingAddress` is required.

**201 Created**

```json
{
  "success": true,
  "data": {
    "id": "6600...",
    "orderNumber": "ORD-20261129-0007",
    "status": "pending",
    "paymentStatus": "pending",
    "subtotal": 1299000,
    "discount": 324750,
    "shipping": 6000,
    "tax": 0,
    "total": 980250,
    "currency": "BDT",
    "items": [
      {
        "id": "6601...",
        "productId": "65f1...",
        "variantId": "65fb...",
        "name": "Wireless Noise-Cancelling Headphones",
        "sku": "AUD-NC-001-BLK",
        "unitPrice": 1299000,
        "quantity": 1,
        "lineTotal": 1299000
      }
    ],
    "payment": {
      "id": "6602...",
      "provider": "bkash",
      "status": "pending",
      "amount": 980250
    },
    "createdAt": "2026-11-29T10:25:00.000Z"
  }
}
```

The server performs these steps in one transaction:

1. Re-validate the cart, prices, coupon, and stock.
2. Reserve inventory.
3. Create the order and item snapshots.
4. Create the payment record.
5. Clear the cart.
6. Queue the confirmation notification.

For online payments, the client next calls [`POST /payments/initialize`](#post-paymentsinitialize). COD orders need no further payment step.

| Error | When |
| --- | --- |
| `409 CART_EMPTY` | Nothing to order |
| `409 INSUFFICIENT_STOCK` | Stock changed; `details` lists each line |
| `409 PRODUCT_UNAVAILABLE` | An item was delisted |
| `422 COUPON_INVALID` | Coupon no longer valid |
| `404 ADDRESS_NOT_FOUND` | Address missing or not owned |
| `409 DUPLICATE_REQUEST` | Idempotency key reused with a different body |

#### `GET /orders/my-orders`

| Parameter | Notes |
| --- | --- |
| `status` | Filter by order status |
| `paymentStatus` | Filter by payment status |
| `from`, `to` | Date range |
| `page`, `limit` | Pagination |

Returns order summaries: `id`, `orderNumber`, `status`, `paymentStatus`, `total`, `itemCount`, `createdAt`, and the first item image.

#### `GET /orders/:id`

Returns the full order with items, address snapshot, timeline, payment summary, and shipment summary.

#### `POST /orders/:id/cancel`

```json
{ "reason": "Ordered the wrong size." }
```

Allowed while `status` is `pending`, `confirmed`, or `processing`. On success:

- Status becomes `cancelled`.
- Reserved stock is restored.
- A refund is queued when payment was captured.
- A cancellation notification is sent.

Otherwise returns `409 ORDER_NOT_CANCELLABLE`.

#### `POST /orders/:id/return`

```json
{
  "reason": "Item arrived damaged.",
  "items": [
    { "orderItemId": "6601...", "quantity": 1, "reason": "Damaged on arrival" }
  ],
  "images": ["https://cdn.example.com/r/claim-1.jpg"]
}
```

Eligible only for `delivered` orders inside the return window. Creates a return request with status `requested` and returns `201`.

#### `GET /orders/:id/tracking`

```json
{
  "success": true,
  "data": {
    "orderNumber": "ORD-20261129-0007",
    "currentStatus": "shipped",
    "courier": { "name": "Pathao", "trackingNumber": "PTH-8891234" },
    "events": [
      { "status": "confirmed", "note": "Order accepted", "at": "2026-11-29T10:30:00.000Z" },
      { "status": "packed", "note": "Packed at warehouse", "at": "2026-11-29T15:10:00.000Z" },
      { "status": "shipped", "note": "Handed to Pathao", "at": "2026-11-30T09:00:00.000Z" }
    ]
  }
}
```

#### Invoice and reorder

`GET /orders/:id/invoice` returns `application/pdf` with `Content-Disposition: attachment`.

`POST /orders/:id/reorder` adds every still-available item back to the cart and returns the cart plus a `skipped[]` list of items that are delisted or out of stock.

#### `GET /orders` (admin)

Supports `status`, `paymentStatus`, `q` (order number, customer name, phone), `from`, `to`, `page`, `limit`, and `sort`. Requires `orders:read`.

#### `PATCH /orders/:id/status` (admin)

```json
{
  "status": "shipped",
  "note": "Handed to courier",
  "courier": "pathao",
  "trackingNumber": "PTH-8891234"
}
```

Only transitions in [§6.1](#61-order-status) are accepted. Every change appends to `timeline` with the actor, timestamp, and note.

---

### 5.5 Payments

```text
1. POST /orders                 → order created, payment pending
2. POST /payments/initialize    → redirectUrl returned
3. Customer pays on the gateway
4. Gateway redirects the browser → POST /payments/verify
   Gateway calls the server      → POST /payments/webhook/:provider
5. Server verifies with the gateway
   ├── success → payment paid, order confirmed
   └── failure → payment failed, order stays pending
```

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `POST` | `/payments/initialize` | 🔒 | Create a gateway session |
| `GET` | `/payments/:id` | 🔒 | Payment status |
| `POST` | `/payments/verify` | 🔒 | Verify a returned payment |
| `POST` | `/payments/webhook/:provider` | Signature | Gateway callback |
| `POST` | `/payments/:id/refund` | 🛡️ | Refund a payment |

#### `POST /payments/initialize`

Headers: `Idempotency-Key` (required).

```json
{ "orderId": "6600...", "provider": "bkash", "returnUrl": "https://shop.example.com/order-success" }
```

**200 OK**

```json
{
  "success": true,
  "data": {
    "paymentId": "6602...",
    "provider": "bkash",
    "status": "pending",
    "amount": 980250,
    "currency": "BDT",
    "redirectUrl": "https://sandbox.bkash.com/checkout/..."
  }
}
```

Calling initialize twice for the same order returns the existing pending payment rather than creating a second one.

#### `POST /payments/verify`

```json
{ "paymentId": "6602...", "provider": "bkash", "payload": { "paymentID": "TR0011..." } }
```

The server calls the gateway's verification API and compares the amount, currency, and order reference. Only a server-side success marks the payment `paid`.

| Error | When |
| --- | --- |
| `402 PAYMENT_FAILED` | Gateway reports failure |
| `409 PAYMENT_VERIFICATION_FAILED` | Amount or reference mismatch |
| `409 PAYMENT_ALREADY_COMPLETED` | Payment already settled |

#### `POST /payments/webhook/:provider`

- Reads the **raw** body before JSON parsing.
- Verifies the signature header (`X-Webhook-Signature` and `X-Webhook-Timestamp`, HMAC-SHA256 over the raw body).
- Processes idempotently: a duplicate event returns `200` and changes nothing.
- Responds `200` quickly; heavy work goes to a queue.
- Rejected signatures return `401 WEBHOOK_SIGNATURE_INVALID` and are logged.

Provider-specific payload shapes are added to this document during Phase 4 integration.

#### `POST /payments/:id/refund` (admin)

```json
{ "amount": 490125, "reason": "Partial return approved" }
```

`amount` defaults to the full remaining balance. Returns a refund record with status `processing`. Requires `payments:refund`.

---

### 5.6 Account

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `GET` | `/customers/me` | 🔒 | Profile |
| `PATCH` | `/customers/me` | 🔒 | Update profile |
| `PATCH` | `/customers/me/password` | 🔒 | Change password ✚ |
| `DELETE` | `/customers/me` | 🔒 | Request account deletion ✚ |
| `GET` | `/addresses` | 🔒 | List addresses |
| `POST` | `/addresses` | 🔒 | Add an address |
| `PATCH` | `/addresses/:id` | 🔒 | Update an address |
| `DELETE` | `/addresses/:id` | 🔒 | Delete an address |
| `PATCH` | `/addresses/:id/default` | 🔒 | Set default ✚ |

#### `PATCH /customers/me`

```json
{ "name": "Ayesha Rahman", "phone": "+8801712345678", "avatarUrl": "https://cdn.example.com/u/ayesha.jpg" }
```

Email changes require re-verification and return `202` until confirmed.

#### `PATCH /customers/me/password`

```json
{ "currentPassword": "OldPassw0rd", "newPassword": "NewPassw0rd" }
```

Revokes all other sessions on success.

#### Addresses

```json
{
  "label": "Home",
  "recipientName": "Ayesha Rahman",
  "phone": "+8801712345678",
  "division": "Dhaka",
  "district": "Dhaka",
  "upazila": "Dhanmondi",
  "area": "Road 12",
  "street": "House 45, Flat 3B",
  "postalCode": "1209",
  "deliveryInstructions": "Call on arrival",
  "isDefault": true
}
```

Setting a new default clears the previous one atomically. Deleting the default promotes the most recently updated address.

---

### 5.7 Reviews

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `GET` | `/products/:slug/reviews` | Public | Approved reviews for a product |
| `POST` | `/reviews` | 🔒 | Submit a review |
| `PATCH` | `/reviews/:id` | 🔒 | Edit own review |
| `DELETE` | `/reviews/:id` | 🔒 | Delete own review |
| `POST` | `/reviews/:id/report` | 🔒 | Report a review ✚ |
| `GET` | `/customers/me/reviews` | 🔒 | Own reviews ✚ |

#### `POST /reviews`

```json
{
  "orderItemId": "6601...",
  "rating": 5,
  "title": "Excellent sound quality",
  "comment": "Battery lasts all day and noise cancelling is superb.",
  "images": ["https://cdn.example.com/r/rev-1.jpg"]
}
```

| Error | When |
| --- | --- |
| `403 REVIEW_NOT_ELIGIBLE` | No delivered purchase for that line item |
| `409 REVIEW_ALREADY_EXISTS` | One review per line item |
| `422 VALIDATION_ERROR` | Rating outside 1–5 or comment too short |

New reviews start as `pending` when moderation is enabled; the product's average rating recalculates only after approval.

---

### 5.8 Notifications

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `GET` | `/notifications` | 🔒 | In-app notifications |
| `GET` | `/notifications/unread-count` | 🔒 | Badge count ✚ |
| `PATCH` | `/notifications/:id/read` | 🔒 | Mark one as read |
| `POST` | `/notifications/read-all` | 🔒 | Mark all as read ✚ |
| `PATCH` | `/notifications/preferences` | 🔒 | Channel preferences ✚ |

`GET /notifications` accepts `isRead`, `type`, and pagination. `PATCH /notifications/preferences` takes `{ "email": true, "sms": false, "promotions": false }`. Marketing messages are only sent with explicit consent.

---

### 5.9 Uploads

| Method | Endpoint | Auth | Purpose |
| --- | --- | :---: | --- |
| `POST` | `/uploads/images` | 🔒 | Upload product or review images ✚ |
| `DELETE` | `/uploads/images/:publicId` | 🔒 | Remove an uploaded image ✚ |

`multipart/form-data` with field `files` (1–5 files).

| Rule | Value |
| --- | --- |
| Types | `image/jpeg`, `image/png`, `image/webp` |
| Max size | 5 MB per file |
| Processing | Resize, strip metadata, convert to WebP |
| Storage | Cloudinary; URL returned, never the raw file |

**201 Created**

```json
{
  "success": true,
  "data": [
    {
      "url": "https://res.cloudinary.com/demo/image/upload/v1/products/aud-nc-001.webp",
      "publicId": "products/aud-nc-001",
      "width": 1200,
      "height": 1200,
      "format": "webp"
    }
  ]
}
```

Customers may upload only review images. Product and banner uploads require the matching write permission.

---

### 5.10 Admin API

All admin endpoints require authentication and enforce a permission server-side. They share the same pagination, filtering, and error conventions as public endpoints.

Two path styles apply:

- **Shared resource paths** — product, category, brand, order, and payment writes use the same paths as the public API (SRS §8.2, §8.3, §8.5). The permission check is what makes them admin operations.
- **Admin-only collections** — dashboard, customers, inventory, coupons, reviews, returns, shipping, content, reports, roles, audit logs, and settings live under `/admin` (SRS §8.8).

#### 5.10.1 Dashboard

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/dashboard` | `reports:read` | KPIs and charts |

| Parameter | Values |
| --- | --- |
| `range` | `today`, `yesterday`, `7d`, `30d`, `this_month`, `last_month`, `custom` |
| `from`, `to` | Required when `range=custom` |

```json
{
  "success": true,
  "data": {
    "revenue": 4825000,
    "orders": 132,
    "customers": 89,
    "products": 214,
    "ordersByStatus": { "pending": 12, "processing": 8, "delivered": 96, "cancelled": 4 },
    "lowStock": 7,
    "outOfStock": 3,
    "recentOrders": [],
    "topProducts": [],
    "revenueSeries": [ { "date": "2026-11-23", "revenue": 120000 } ]
  }
}
```

#### 5.10.2 Products

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/products` | `products:read` | All products, including drafts ✚ |
| `GET` | `/admin/products/:id` | `products:read` | Product by ID ✚ |
| `POST` | `/products` | `products:write` | Create (SRS) |
| `PATCH` | `/products/:id` | `products:write` | Update (SRS) |
| `DELETE` | `/products/:id` | `products:write` | Archive (SRS) |
| `POST` | `/admin/products/:id/publish` | `products:write` | Publish ✚ |
| `POST` | `/admin/products/:id/unpublish` | `products:write` | Unpublish ✚ |
| `POST` | `/admin/products/:id/duplicate` | `products:write` | Duplicate ✚ |

**Create/update body**

| Field | Type | Required | Notes |
| --- | --- | :---: | --- |
| `name` | string | Yes | |
| `slug` | string | No | Auto-generated from name if omitted |
| `sku` | string | Yes | Unique |
| `description` | string | Yes | Rich text HTML |
| `shortDescription` | string | No | Max 300 characters |
| `categoryId` | string | Yes | |
| `brandId` | string | No | |
| `images` | object[] | Yes | At least one `{ url, alt, isPrimary }` |
| `regularPrice` | integer | Yes | Paisa |
| `sellingPrice` | integer | Yes | ≤ `regularPrice` |
| `stock` | integer | No | Used when the product has no variants |
| `lowStockThreshold` | integer | No | Default 5 |
| `status` | enum | No | `draft` or `published` |
| `isFeatured` | boolean | No | |
| `isBestSeller` | boolean | No | |
| `variants` | object[] | No | `{ sku, attributes, price, stock }` |
| `specifications` | object | No | Key–value map |

`DELETE` archives rather than removes, so historical orders stay intact.

#### 5.10.3 Categories and brands

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/categories` | `products:read` | Flat list with parent IDs ✚ |
| `POST` | `/categories` | `products:write` | Create (SRS) |
| `PATCH` | `/categories/:id` | `products:write` | Update (SRS) |
| `DELETE` | `/categories/:id` | `products:write` | Delete or archive (SRS) |
| `PATCH` | `/admin/categories/reorder` | `products:write` | Change order ✚ |
| `GET` | `/brands` | Public | List (SRS) |
| `POST` | `/brands` | `products:write` | Create (SRS) |
| `PATCH` | `/brands/:id` | `products:write` | Update (SRS) |
| `DELETE` | `/brands/:id` | `products:write` | Delete ✚ |

A category with products cannot be deleted; it must be archived or emptied first (`409 CATEGORY_IN_USE`).

#### 5.10.4 Inventory

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/inventory` | `inventory:read` | Stock levels by variant |
| `GET` | `/admin/inventory/:variantId` | `inventory:read` | Single variant |
| `POST` | `/admin/inventory/adjust` | `inventory:write` | Stock in, stock out, adjustment |
| `GET` | `/admin/inventory/movements` | `inventory:read` | Movement history |
| `GET` | `/admin/inventory/alerts` | `inventory:read` | Low and out of stock |
| `GET` | `/admin/inventory/report` | `inventory:read` | Inventory report |

```json
{
  "variantId": "65fb...",
  "type": "stock_in",
  "quantity": 50,
  "reason": "Purchase order PO-2291",
  "reference": "PO-2291"
}
```

| `type` | Effect |
| --- | --- |
| `stock_in` | Adds quantity |
| `stock_out` | Subtracts quantity; rejected if it would go below zero |
| `adjustment` | Sets stock to `quantity` |

Every adjustment writes a movement record with `reason`, `quantity`, `previousStock`, `newStock`, `actor`, and `createdAt`.

#### 5.10.5 Orders

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/orders` | `orders:read` | List and filter (SRS) |
| `GET` | `/orders/:id` | `orders:read` | Detail with timeline (SRS) |
| `PATCH` | `/orders/:id/status` | `orders:write` | Change status (SRS) |
| `POST` | `/orders/:id/confirm` | `orders:write` | Confirm ✚ |
| `POST` | `/orders/:id/cancel` | `orders:write` | Cancel (shared with customer) |
| `PATCH` | `/orders/:id/shipment` | `orders:write` | Courier and tracking ✚ |
| `GET` | `/orders/:id/invoice` | `orders:read` | Invoice PDF (shared) |
| `GET` | `/admin/orders/export` | `orders:read` | CSV export ✚ |

`GET /admin/orders/export` accepts the same filters as the list and returns `text/csv` with a `Content-Disposition` filename.

#### 5.10.6 Customers

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/customers` | `customers:read` | List and search |
| `GET` | `/admin/customers/:id` | `customers:read` | Profile |
| `GET` | `/admin/customers/:id/orders` | `customers:read` | Purchase history |
| `GET` | `/admin/customers/:id/addresses` | `customers:read` | Addresses |
| `PATCH` | `/admin/customers/:id/suspend` | `customers:write` | Suspend account |
| `PATCH` | `/admin/customers/:id/reactivate` | `customers:write` | Reactivate |
| `GET` | `/admin/customers/export` | `customers:read` | CSV export ✚ |

Responses never include password hashes, reset tokens, or full payment credentials.

#### 5.10.7 Payments and refunds

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/payments` | `payments:read` | Transactions |
| `GET` | `/admin/payments/:id` | `payments:read` | Transaction detail |
| `PATCH` | `/admin/payments/:id/verify` | `payments:write` | Verify a record ✚ |
| `GET` | `/admin/refunds` | `payments:read` | Refund queue |
| `GET` | `/admin/refunds/:id` | `payments:read` | Refund detail |
| `POST` | `/admin/refunds/:id/process` | `payments:refund` | Execute refund ✚ |
| `GET` | `/admin/payments/reconciliation` | `payments:read` | Compare against gateway report ✚ |

`GET /admin/payments` supports `status`, `provider`, `from`, `to`, and `q` (transaction ID or order number).

#### 5.10.8 Coupons

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/coupons` | `coupons:read` | List |
| `GET` | `/admin/coupons/:id` | `coupons:read` | Detail |
| `POST` | `/admin/coupons` | `coupons:write` | Create |
| `PATCH` | `/admin/coupons/:id` | `coupons:write` | Update |
| `DELETE` | `/admin/coupons/:id` | `coupons:write` | Deactivate |
| `GET` | `/admin/coupons/:id/usages` | `coupons:read` | Usage records ✚ |

**Create body**

| Field | Type | Notes |
| --- | --- | --- |
| `code` | string | Unique, uppercase |
| `type` | enum | `percentage`, `fixed`, `free_shipping` |
| `value` | integer | Percent (1–100) or paisa |
| `minOrderAmount` | integer | Paisa |
| `maxDiscount` | integer \| null | Paisa cap |
| `startsAt`, `expiresAt` | string | ISO 8601 |
| `usageLimit` | integer \| null | Global |
| `perCustomerLimit` | integer \| null | Default 1 |
| `applicableProducts` | string[] | Empty means all |
| `applicableCategories` | string[] | Empty means all |
| `firstOrderOnly` | boolean | |
| `isActive` | boolean | |

Coupons are never deleted once used; deactivation preserves history.

#### 5.10.9 Shipping

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/shipping/zones` | `orders:read` | Delivery zones |
| `POST` | `/admin/shipping/zones` | `orders:write` | Create zone |
| `PATCH` | `/admin/shipping/zones/:id` | `orders:write` | Update zone |
| `DELETE` | `/admin/shipping/zones/:id` | `orders:write` | Delete zone |
| `GET` | `/admin/shipping/methods` | `orders:read` | Delivery methods and charges |
| `POST` | `/admin/shipping/methods` | `orders:write` | Create method |
| `PATCH` | `/admin/shipping/methods/:id` | `orders:write` | Update method |
| `GET` | `/admin/shipping/couriers` | `orders:read` | Courier providers |
| `POST` | `/admin/shipping/couriers` | `orders:write` | Add provider ✚ |
| `PATCH` | `/admin/shipping/shipments/:id` | `orders:write` | Update shipment ✚ |

A zone maps divisions and districts to charges, free-delivery thresholds, and estimated delivery days.

#### 5.10.10 Reviews

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/reviews` | `products:read` | Moderation queue |
| `GET` | `/admin/reviews/reported` | `products:read` | Reported reviews ✚ |
| `PATCH` | `/admin/reviews/:id/approve` | `products:write` | Approve |
| `PATCH` | `/admin/reviews/:id/hide` | `products:write` | Hide |
| `DELETE` | `/admin/reviews/:id` | `products:write` | Delete |
| `POST` | `/admin/reviews/:id/reply` | `products:write` | Public reply ✚ |

Approving or hiding a review recalculates the product's average rating and review count.

#### 5.10.11 Returns

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/returns` | `orders:read` | Return requests |
| `GET` | `/admin/returns/:id` | `orders:read` | Detail and evidence |
| `PATCH` | `/admin/returns/:id/approve` | `orders:write` | Approve |
| `PATCH` | `/admin/returns/:id/reject` | `orders:write` | Reject with reason |
| `PATCH` | `/admin/returns/:id/receive` | `orders:write` | Mark received ✚ |
| `POST` | `/admin/returns/:id/refund` | `payments:refund` | Refund the return ✚ |

Approved returns optionally restore stock. Restocking is recorded as an `inventoryMovements` entry with the return ID as reference.

#### 5.10.12 Content

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/content/banners` | `content:read` | Homepage and promo banners |
| `POST` | `/admin/content/banners` | `content:write` | Create banner |
| `PATCH` | `/admin/content/banners/:id` | `content:write` | Update banner |
| `DELETE` | `/admin/content/banners/:id` | `content:write` | Delete banner |
| `PATCH` | `/admin/content/banners/reorder` | `content:write` | Change order ✚ |
| `GET` | `/admin/content/pages` | `content:read` | Static pages |
| `POST` | `/admin/content/pages` | `content:write` | Create page |
| `PATCH` | `/admin/content/pages/:id` | `content:write` | Update page |
| `GET` | `/admin/content/homepage` | `content:read` | Featured selection |
| `PATCH` | `/admin/content/homepage` | `content:write` | Set featured products ✚ |
| `GET` | `/admin/content/menus` | `content:read` | Navigation menus |
| `PATCH` | `/admin/content/menus` | `content:write` | Update menus ✚ |

Page slugs cover `about`, `contact`, `faq`, `privacy-policy`, `terms`, and `return-policy`.

#### 5.10.13 Reports

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/reports/sales` | `reports:read` | Revenue, orders, AOV |
| `GET` | `/admin/reports/products` | `reports:read` | Product performance |
| `GET` | `/admin/reports/inventory` | `reports:read` | Stock movement summary |
| `GET` | `/admin/reports/customers` | `reports:read` | New vs returning |
| `GET` | `/admin/reports/export` | `reports:read` | CSV export |

Shared parameters: `from`, `to`, `groupBy=day|week|month`. Exports return `text/csv`.

#### 5.10.14 Roles and admin users

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/permissions` | `admins:manage` | Permission catalogue |
| `GET` | `/admin/roles` | `admins:manage` | Roles |
| `POST` | `/admin/roles` | `admins:manage` | Create role |
| `PATCH` | `/admin/roles/:id` | `admins:manage` | Update permissions |
| `DELETE` | `/admin/roles/:id` | `admins:manage` | Delete unused role |
| `GET` | `/admin/admins` | `admins:manage` | Admin accounts |
| `POST` | `/admin/admins` | `admins:manage` | Create admin |
| `PATCH` | `/admin/admins/:id` | `admins:manage` | Update role or details |
| `PATCH` | `/admin/admins/:id/suspend` | `admins:manage` | Suspend |
| `PATCH` | `/admin/admins/:id/reactivate` | `admins:manage` | Reactivate |

Only `super_admin` may grant `admins:manage` or `settings:manage`. Attempting to grant a permission you do not hold returns `403 PERMISSION_ESCALATION`.

#### 5.10.15 Audit logs

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/audit-logs` | `admins:manage` | Administrative activity |

Filters: `actorId`, `action`, `entity`, `from`, `to`, pagination. Each entry records actor, action, entity, before/after summary, IP, and timestamp. Logs are append-only and cannot be edited through the API.

#### 5.10.16 Settings

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/settings` | `settings:manage` | All settings |
| `PATCH` | `/admin/settings` | `settings:manage` | Update settings |
| `GET` | `/admin/settings/:section` | `settings:manage` | One section |

Sections: `store`, `payment`, `shipping`, `tax`, `notifications`, `security`. Secrets such as gateway API keys are write-only: the API returns `"configured": true` instead of the value.

#### 5.10.17 Support tickets

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/support-tickets` | `customers:read` | Queue |
| `GET` | `/admin/support-tickets/:id` | `customers:read` | Thread |
| `PATCH` | `/admin/support-tickets/:id` | `customers:write` | Status and assignment |
| `POST` | `/admin/support-tickets/:id/reply` | `customers:write` | Reply ✚ |

#### 5.10.18 Admin notifications

| Method | Endpoint | Permission | Purpose |
| --- | --- | --- | --- |
| `GET` | `/admin/notifications` | `content:read` | Sent history |
| `POST` | `/admin/notifications/campaign` | `content:write` | Send a campaign ✚ |

Campaigns require a consenting audience and are queued, never sent inline.

---

### 5.11 Webhooks

Inbound webhooks are unauthenticated by session but authenticated by signature.

| Method | Endpoint | Source | Purpose |
| --- | --- | --- | --- |
| `POST` | `/payments/webhook/:provider` | Payment gateway | Payment outcome |
| `POST` | `/webhooks/courier/:provider` | Courier | Delivery status ✚ |

**Rules**

- Verify the signature against the raw request body before parsing.
- Reject timestamps older than 5 minutes to prevent replay.
- Store the event ID; duplicates return `200` and are ignored.
- Respond within 5 seconds; move slow work to a queue.
- Never trust a browser redirect as proof of payment — only a verified server response or webhook confirms payment.

---

## 6. Status enums and transitions

### 6.1 Order status

| Status | Meaning | Allowed next |
| --- | --- | --- |
| `pending` | Placed, awaiting confirmation | `confirmed`, `cancelled`, `failed` |
| `confirmed` | Accepted by the store | `processing`, `cancelled` |
| `processing` | Being prepared | `packed`, `cancelled` |
| `packed` | Ready for shipment | `shipped`, `cancelled` |
| `shipped` | With the courier | `out_for_delivery`, `returned` |
| `out_for_delivery` | On the delivery route | `delivered`, `returned` |
| `delivered` | Received by the customer | `return_requested` |
| `return_requested` | Return under review | `returned`, `delivered` |
| `returned` | Items received back | `refunded` |
| `cancelled` | Terminal | — |
| `failed` | Terminal | — |
| `refunded` | Terminal | — |

Illegal transitions return `409 INVALID_STATUS_TRANSITION`.

### 6.2 Payment status

| Status | Meaning |
| --- | --- |
| `pending` | Created, not started |
| `processing` | Gateway session open |
| `paid` | Verified success |
| `failed` | Gateway or verification failure |
| `cancelled` | Abandoned or order cancelled |
| `partially_refunded` | Some amount returned |
| `refunded` | Fully returned |

`paid` is only reachable through server-side verification or a signed webhook.

### 6.3 Return status

| Status | Meaning |
| --- | --- |
| `requested` | Customer submitted |
| `approved` | Admin accepted |
| `rejected` | Admin declined, with reason |
| `picked_up` | Courier collected the item |
| `received` | Warehouse received and inspected |
| `refunded` | Refund completed |

### 6.4 Refund status

| Status | Meaning |
| --- | --- |
| `pending` | Queued |
| `processing` | Sent to gateway |
| `completed` | Confirmed by gateway |
| `failed` | Gateway rejected; retry allowed |

### 6.5 Review status

| Status | Meaning |
| --- | --- |
| `pending` | Awaiting moderation |
| `approved` | Visible publicly |
| `hidden` | Removed from public view |
| `reported` | Flagged for review |

---

## 7. Error code reference

| Code | HTTP | Meaning | Client action |
| --- | :---: | --- | --- |
| `VALIDATION_ERROR` | 422 | One or more fields invalid | Show field errors from `details` |
| `BAD_REQUEST` | 400 | Malformed JSON or parameters | Fix the request |
| `UNAUTHORIZED` | 401 | No session or token | Redirect to sign-in |
| `SESSION_EXPIRED` | 401 | Session or refresh token expired | Call `/auth/refresh`, then retry |
| `INVALID_CREDENTIALS` | 401 | Wrong email or password | Show generic message |
| `CSRF_INVALID` | 403 | Missing or mismatched CSRF token | Refetch `/auth/me` |
| `EMAIL_NOT_VERIFIED` | 403 | Verification required | Show verification screen |
| `ACCOUNT_SUSPENDED` | 403 | Account disabled | Show support contact |
| `FORBIDDEN` | 403 | Missing permission | Hide the action |
| `PERMISSION_ESCALATION` | 403 | Granting a permission you lack | Notify super admin |
| `NOT_FOUND` | 404 | Resource missing or not owned | Show empty state |
| `PRODUCT_NOT_FOUND` | 404 | Product missing or unpublished | Back to catalog |
| `ADDRESS_NOT_FOUND` | 404 | Address missing or not owned | Choose another address |
| `EMAIL_ALREADY_EXISTS` | 409 | Duplicate registration | Offer sign-in |
| `DUPLICATE_REQUEST` | 409 | Idempotency key reused with new body | Generate a new key |
| `INSUFFICIENT_STOCK` | 409 | Quantity above stock | Show available quantity |
| `PRODUCT_UNAVAILABLE` | 409 | Delisted or out of stock | Remove from cart |
| `VARIANT_REQUIRED` | 422 | Options exist but none selected | Prompt for selection |
| `CART_EMPTY` | 409 | Nothing to order | Return to catalog |
| `COUPON_INVALID` | 422 | Unknown coupon | Clear the code |
| `COUPON_EXPIRED` | 422 | Outside validity window | Clear the code |
| `COUPON_MIN_ORDER` | 422 | Cart below minimum | Show threshold |
| `COUPON_LIMIT_REACHED` | 422 | Usage limit hit | Clear the code |
| `COUPON_NOT_APPLICABLE` | 422 | No eligible items | Explain eligibility |
| `ORDER_NOT_CANCELLABLE` | 409 | Status no longer allows cancel | Show current status |
| `INVALID_STATUS_TRANSITION` | 409 | Illegal status change | Refresh the order |
| `RETURN_NOT_ELIGIBLE` | 409 | Outside window or status | Show policy |
| `REVIEW_NOT_ELIGIBLE` | 403 | No delivered purchase | Explain verified-purchase rule |
| `REVIEW_ALREADY_EXISTS` | 409 | One review per line item | Offer edit |
| `PAYMENT_FAILED` | 402 | Gateway declined | Offer retry or COD |
| `PAYMENT_VERIFICATION_FAILED` | 409 | Amount or reference mismatch | Contact support |
| `PAYMENT_ALREADY_COMPLETED` | 409 | Already settled | Show order |
| `WEBHOOK_SIGNATURE_INVALID` | 401 | Bad or replayed signature | Log and ignore |
| `CATEGORY_IN_USE` | 409 | Category still has products | Reassign products |
| `RATE_LIMITED` | 429 | Too many requests | Back off using `Retry-After` |
| `INTERNAL_ERROR` | 500 | Unhandled failure | Retry once, then report `requestId` |
| `SERVICE_UNAVAILABLE` | 503 | Database or gateway down | Retry with backoff |

---

## 8. Security notes

| Area | Rule |
| --- | --- |
| **Passwords** | Argon2id or bcrypt; never returned; never logged |
| **Sessions** | HttpOnly, Secure, SameSite=Lax; rotated on privilege change |
| **Authorization** | Checked on the server for every admin and owner-scoped route |
| **Input** | Validate with Zod at the edge of every handler; reject unknown fields |
| **Injection** | Parameterized queries only; no raw string interpolation into Mongo |
| **XSS** | Sanitize rich text on write; escape on render |
| **CSRF** | Double-submit token for cookie-authenticated mutations |
| **Uploads** | Type and size checked by content, not just extension; metadata stripped |
| **Payments** | No card numbers, CVVs, or gateway passwords stored; use hosted or tokenized flows |
| **Webhooks** | Signature verified on raw body; replay window enforced |
| **Duplicates** | Idempotency keys plus unique indexes on transaction IDs |
| **Logging** | Redact tokens, passwords, and full addresses; keep audit logs append-only |
| **Secrets** | Environment variables only; write-only settings endpoints |
| **Errors** | No stack traces or internal identifiers in production responses |

**Ownership check pattern:** always scope queries by the authenticated user ID rather than filtering after the fetch. Return `404` for resources the caller does not own.

---

## 9. Versioning and changelog

### 9.1 Versioning policy

- The path carries the major version: `/api/v1`.
- Additive changes (new fields, new endpoints) do not bump the version.
- Removing or renaming a field requires a new major version and a deprecation window of at least 90 days.
- Deprecated fields return the `Deprecation` and `Sunset` response headers.

### 9.2 Changelog

| Version | Date | Changes |
| --- | :---: | --- |
| 1.0 | 2026-11-29 | Initial contract: auth, catalog, cart, orders, payments, account, reviews, notifications, admin, webhooks |

### 9.3 Open items

These are intentionally left for the integration phase and must be resolved before the related endpoint ships:

| Item | Needed by |
| --- | --- |
| Exact SSLCommerz and bKash callback payloads and signature headers | Phase 04 |
| Courier provider payloads (Pathao, Steadfast, RedX, Paperfly) | Phase 06 |
| SMS provider selection and delivery status webhook | Phase 06 |
| Tax rules and whether prices are tax-inclusive | Phase 03 |
| Return window length and restocking policy | Phase 06 |
| Final permission strings for staff roles | Phase 05 |

### 9.4 Deferred features

Product comparison, recently viewed, abandoned-cart recovery, loyalty points, referrals, gift cards, and multi-language have **no v1 endpoints**. They are listed as later-phase features in SRS §5 and §15; adding them requires a scope review and a versioned addition to this contract.
