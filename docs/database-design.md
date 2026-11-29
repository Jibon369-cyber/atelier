# Database Design

**E-Commerce Platform — MongoDB data model**

> Schema reference for the collections listed in `project-requirements.md` (SRS §7).
> Pairs with `api-documentation.md` — field names and enums match the API contract.

| Item | Detail |
| --- | --- |
| **Database** | MongoDB 7.x (Atlas recommended) |
| **ODM** | Mongoose 8 |
| **Topology** | Replica set — required for multi-document transactions |
| **Collections** | 27 from SRS §7 + 2 internal |
| **Money** | Integer paisa, never floating point |
| **Time zone** | UTC |
| **Status** | Design reference — build in Phase 1, extend each phase |

---

## Contents

1. [Overview](#1-overview)
2. [Conventions](#2-conventions)
3. [Data model overview](#3-data-model-overview)
4. [Collections](#4-collections)
5. [Index strategy](#5-index-strategy)
6. [Transactions and consistency](#6-transactions-and-consistency)
7. [Business rules in the schema](#7-business-rules-in-the-schema)
8. [Data lifecycle](#8-data-lifecycle)
9. [Performance and capacity](#9-performance-and-capacity)
10. [Seed data](#10-seed-data)
11. [Migrations](#11-migrations)
12. [Mongoose conventions](#12-mongoose-conventions)
13. [Requirements traceability](#13-requirements-traceability)

---

## 1. Overview

### 1.1 Purpose

This document defines the persistent data model: collections, fields, relationships, indexes, and the rules the database must enforce. It is the source of truth for Mongoose schemas.

### 1.2 Design goals

| Goal | How it is met |
| --- | --- |
| **Correct money** | Integer paisa; totals computed and stored server-side |
| **Safe stock** | Reservations inside transactions; no overselling |
| **Immutable history** | Order items and addresses are snapshots |
| **Traceability** | Status timelines, inventory movements, audit logs |
| **Fast catalog reads** | Denormalized ratings and sales counts; targeted indexes |
| **Safe deletion** | Soft delete for anything referenced by orders |
| **Privacy** | No card data, hashed tokens, anonymization on deletion |

### 1.3 Five decisions that shape everything

| # | Decision | Why |
| :---: | --- | --- |
| 1 | **Every product has at least one variant** — simple products get a single default variant | One stock model, one cart line shape, one order line shape |
| 2 | **`orderItems` is its own collection** | Line-level reviews, returns, and refunds reference a stable ID |
| 3 | **Orders store snapshots** of item and address data | Editing a product never rewrites history |
| 4 | **`inventory` is separate from `productVariants`** | Stock changes constantly; product documents stay cache-friendly |
| 5 | **No hard deletes for business records** | Audit, refunds, and disputes need the original data |

---

## 2. Conventions

### 2.1 Naming

| Item | Rule | Example |
| --- | --- | --- |
| Collection | camelCase, plural | `productVariants`, `inventoryMovements` |
| Field | camelCase | `sellingPrice`, `createdAt` |
| Reference field | `<entity>Id` | `productId`, `orderId` |
| Enum value | lowercase snake_case | `out_for_delivery` |
| Boolean | `is` / `has` prefix | `isFeatured`, `isVerifiedPurchase` |
| Timestamp | past tense | `createdAt`, `paidAt`, `deletedAt` |

### 2.2 Types

| Type | Use |
| --- | --- |
| `ObjectId` | Primary keys and references |
| `string` | Names, slugs, codes, enums |
| `number` | Quantities, counts, money in paisa |
| `boolean` | Flags |
| `Date` | All timestamps |
| `array<T>` | Embedded lists |
| `object` | Embedded subdocuments and snapshots |
| `Map<string, string>` | Flexible key–value, e.g. specifications |

### 2.3 Money

- Stored as an integer number of **paisa**: `1299000` = ৳12,990.00.
- `currency` is stored alongside totals, currently always `"BDT"`.
- Line totals are stored, not only derived, so historical orders stay stable.
- Rounding happens once, at the line level, using half-up.
- JavaScript safe integers cover every realistic amount; never use `parseFloat` on money.

### 2.4 Timestamps and versions

Every document has:

| Field | Type | Notes |
| --- | --- | --- |
| `createdAt` | Date | Set on insert |
| `updatedAt` | Date | Set on every save |
| `__v` | number | Mongoose version key |

Order items, payments, and audit logs are effectively immutable after creation; updates are limited to status fields and timestamps.

### 2.5 Soft delete

| Collection | Soft-delete field | Notes |
| --- | --- | --- |
| `users` | `deletedAt` | Account deletion request |
| `addresses` | `deletedAt` | Hidden from the address book |
| `products` | `deletedAt` + `status: archived` | Kept for order history |
| `categories`, `brands` | `deletedAt` | Only when unused |
| `reviews` | `deletedAt` | Preserves rating history |
| `banners`, `pages` | `status` | No deletion needed |

Queries on customer-facing endpoints always add `deletedAt: null`.

### 2.6 References

- References are `ObjectId` unless the target is configuration data.
- `users.role` stores the role **slug** (`"customer"`), validated against `roles` on write, so permission checks need no join.
- `roles.permissions` stores permission **keys** (`"orders:write"`), matching the API.
- No database-level foreign keys exist; integrity is enforced in services and verified by a nightly consistency job.

---

## 3. Data model overview

### 3.1 Relationship map

```text
users ──1:N──> addresses
  │
  ├──1:N──> orders ──1:N──> orderItems
  │            │
  │            ├──1:N──> payments ──1:N──> refunds
  │            ├──1:1──> shipments
  │            └──1:N──> returns ──1:1──> refunds
  │
  ├──1:1──> carts
  ├──1:1──> wishlists
  ├──1:N──> reviews
  ├──1:N──> notifications
  ├──1:N──> supportTickets
  └──1:N──> auditLogs (as actor)

categories ──1:N──> products <──N:1── brands
                        │
                        ├──1:N──> productVariants ──1:1──> inventory
                        │              └──1:N──> inventoryMovements
                        ├──1:N──> reviews
                        └──1:N──> wishlist items

coupons ──1:N──> couponUsages <──N:1── orders
```

### 3.2 Relationship table

| From | Relationship | To | Reference field | Cardinality |
| --- | --- | --- | --- | --- |
| users | has | addresses | `addresses.userId` | 1:N |
| users | places | orders | `orders.userId` | 1:N |
| users | owns | carts | `carts.userId` | 1:1 |
| users | owns | wishlists | `wishlists.userId` | 1:1 |
| users | writes | reviews | `reviews.userId` | 1:N |
| users | receives | notifications | `notifications.userId` | 1:N |
| users | opens | supportTickets | `supportTickets.userId` | 1:N |
| users | acts in | auditLogs | `auditLogs.actorId` | 1:N |
| roles | assigned to | users | `users.role` (slug) | 1:N |
| roles | grants | permissions | `roles.permissions[]` | N:M |
| categories | contains | products | `products.categoryId` | 1:N |
| categories | parents | categories | `categories.parentId` | 1:N |
| brands | identifies | products | `products.brandId` | 1:N |
| products | has | productVariants | `productVariants.productId` | 1:N |
| productVariants | tracked in | inventory | `inventory.variantId` | 1:1 |
| productVariants | changes | inventoryMovements | `inventoryMovements.variantId` | 1:N |
| products | receives | reviews | `reviews.productId` | 1:N |
| orders | contains | orderItems | `orderItems.orderId` | 1:N |
| orders | has | payments | `payments.orderId` | 1:N |
| orders | has | shipments | `shipments.orderId` | 1:1 |
| orders | may_have | returns | `returns.orderId` | 1:N |
| orders | uses | coupons | `couponUsages.orderId` | 1:1 |
| payments | may_have | refunds | `refunds.paymentId` | 1:N |
| returns | may_have | refunds | `refunds.returnId` | 1:1 |

### 3.3 Collection summary

| # | Collection | Purpose | Growth |
| :---: | --- | --- | :---: |
| 1 | `users` | Customers and admins | Medium |
| 2 | `roles` | Role definitions | Tiny |
| 3 | `permissions` | Permission catalogue | Tiny |
| 4 | `addresses` | Shipping addresses | Medium |
| 5 | `products` | Catalog entries | Medium |
| 6 | `categories` | Category tree | Tiny |
| 7 | `brands` | Brands | Tiny |
| 8 | `productVariants` | Size, color, and other options | Medium |
| 9 | `inventory` | Current stock per variant | Medium |
| 10 | `inventoryMovements` | Stock change history | High |
| 11 | `carts` | Active carts | Medium |
| 12 | `wishlists` | Saved products | Medium |
| 13 | `orders` | Order headers | High |
| 14 | `orderItems` | Purchased line items | High |
| 15 | `payments` | Payment attempts | High |
| 16 | `refunds` | Refund records | Low |
| 17 | `shipments` | Delivery tracking | High |
| 18 | `coupons` | Discount rules | Low |
| 19 | `couponUsages` | Coupon redemption log | Medium |
| 20 | `reviews` | Product reviews | Medium |
| 21 | `returns` | Return requests | Low |
| 22 | `notifications` | In-app notifications | High |
| 23 | `banners` | Homepage and promo banners | Tiny |
| 24 | `pages` | Static content | Tiny |
| 25 | `settings` | Store configuration | Tiny |
| 26 | `auditLogs` | Admin activity | High |
| 27 | `supportTickets` | Customer support threads | Medium |
| 28 | `sessions` | Login sessions (internal) | High |
| 29 | `sequences` | Atomic counters (internal) | Tiny |

**Embedded data** — no collection of its own: cart items, wishlist items, order timeline, shipment events, return items, ticket messages, product images, and variant attributes.

### 3.4 Embed or reference

| Data | Choice | Reason |
| --- | --- | --- |
| Cart items | Embedded | Bounded, always read with the cart |
| Wishlist items | Embedded | Bounded, one document per customer |
| Product images | Embedded | Small, always read together |
| Variant attributes | Embedded map | Flexible, no query by attribute key needed |
| Order items | **Referenced** | Line-level reviews, returns, refunds |
| Order timeline | Embedded | Append-only, read with the order, capped at 50 entries |
| Shipment events | Embedded | Small and read with the shipment |
| Address on order | Embedded snapshot | Must never change after placement |
| Settings | One document per section | Read-mostly, edited rarely |

---

## 4. Collections

### 4.1 users

Customers and staff. Passwords are hashed; tokens are never stored in plain text.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `name` | string | Yes | 2–80 characters |
| `email` | string | Yes | Lowercased, unique |
| `phone` | string | No | Normalized BD format |
| `passwordHash` | string | No | Argon2id; null for Google-only accounts |
| `googleId` | string | No | Unique when present |
| `role` | string | Yes | Role slug, default `customer` |
| `avatarUrl` | string | No | |
| `emailVerified` | boolean | Yes | Default `false` |
| `emailVerificationTokenHash` | string | No | Hashed, single use |
| `emailVerificationExpiresAt` | Date | No | 24 hours |
| `passwordResetTokenHash` | string | No | Hashed, single use |
| `passwordResetExpiresAt` | Date | No | 30 minutes |
| `status` | string | Yes | `active`, `suspended`, `pending_deletion` |
| `marketingConsent` | boolean | Yes | Default `false` |
| `lastLoginAt` | Date | No | |
| `deletedAt` | Date | No | Soft delete; default `null` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ email: 1 }` unique · `{ googleId: 1 }` unique sparse · `{ role: 1, status: 1 }` · `{ createdAt: -1 }` · `{ deletedAt: 1 }`

**Rules**

- Email is stored lowercase and compared lowercase.
- Changing email clears `emailVerified` and issues a new token.
- Deletion anonymizes `name`, `email`, and `phone`, then sets `deletedAt`.

---

### 4.2 roles

Role definitions used by the permission system.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `slug` | string | Yes | `customer`, `admin`, `super_admin`, `order_manager`, `inventory_manager`, `support_agent` |
| `name` | string | Yes | Display name |
| `description` | string | No | |
| `permissions` | string[] | Yes | Permission keys |
| `isSystem` | boolean | Yes | System roles cannot be deleted |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ slug: 1 }` unique

---

### 4.3 permissions

Catalogue of permission keys, seeded and rarely changed.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `key` | string | Yes | `orders:write`, `payments:refund` |
| `group` | string | Yes | `orders`, `catalog`, `payments`, `system` |
| `description` | string | Yes | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ key: 1 }` unique · `{ group: 1 }`

---

### 4.4 sessions *(internal)*

Server-side sessions and refresh-token rotation. Not in the SRS list, but required by the auth design.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | Reference to `users` |
| `refreshTokenHash` | string | Yes | SHA-256 of the token |
| `familyId` | string | Yes | Rotation family for reuse detection |
| `userAgent` | string | No | |
| `ip` | string | No | |
| `expiresAt` | Date | Yes | 30 days |
| `revokedAt` | Date | No | Set on logout or reuse |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ refreshTokenHash: 1 }` unique · `{ userId: 1, revokedAt: 1 }` · `{ expiresAt: 1 }` TTL with `expireAfterSeconds: 0`

---

### 4.5 addresses

Saved shipping addresses. The order keeps its own snapshot.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | Owner |
| `label` | string | No | "Home", "Office" |
| `recipientName` | string | Yes | |
| `phone` | string | Yes | |
| `division` | string | Yes | |
| `district` | string | Yes | |
| `upazila` | string | Yes | Upazila / Thana |
| `area` | string | No | |
| `street` | string | Yes | |
| `postalCode` | string | No | |
| `deliveryInstructions` | string | No | |
| `isDefault` | boolean | Yes | One per user |
| `deletedAt` | Date | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ userId: 1, deletedAt: 1 }` · partial unique `{ userId: 1, isDefault: 1 }` where `isDefault: true`

---

### 4.6 categories

Nested category tree. Descendants are resolved through `ancestors`.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `name` | string | Yes | |
| `slug` | string | Yes | Unique among live rows |
| `parentId` | ObjectId | No | Null for top level |
| `ancestors` | ObjectId[] | Yes | Root-first path, for descendant queries |
| `depth` | number | Yes | 0 for top level |
| `description` | string | No | |
| `image` | object | No | `{ url, publicId, alt }` |
| `sortOrder` | number | Yes | Default 0 |
| `isActive` | boolean | Yes | Default `true` |
| `deletedAt` | Date | No | Soft delete; default `null` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ slug: 1 }` unique partial where `deletedAt: null` · `{ parentId: 1, sortOrder: 1 }` · `{ ancestors: 1 }` · `{ isActive: 1 }`

---

### 4.7 brands

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `name` | string | Yes | |
| `slug` | string | Yes | Unique among live rows |
| `logo` | object | No | `{ url, publicId, alt }` |
| `description` | string | No | |
| `isActive` | boolean | Yes | Default `true` |
| `deletedAt` | Date | No | Soft delete; default `null` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ slug: 1 }` unique partial where `deletedAt: null` · `{ name: 1 }`

---

### 4.8 products

Catalog entries. Stock and variants are separate collections.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `name` | string | Yes | |
| `slug` | string | Yes | Unique among live rows |
| `sku` | string | Yes | Unique, never reused |
| `description` | string | Yes | Sanitized HTML |
| `shortDescription` | string | No | Max 300 characters |
| `categoryId` | ObjectId | Yes | |
| `brandId` | ObjectId | No | |
| `images` | object[] | Yes | `{ url, publicId, alt, isPrimary, sortOrder }` |
| `videos` | string[] | No | |
| `regularPrice` | number | Yes | Paisa |
| `sellingPrice` | number | Yes | Paisa, ≤ `regularPrice` |
| `discountPercent` | number | Yes | Derived and stored for filtering |
| `currency` | string | Yes | `BDT` |
| `specifications` | Map | No | `{ "Battery": "30 hours" }` |
| `status` | string | Yes | `draft`, `published`, `archived` |
| `isFeatured` | boolean | Yes | Default `false` |
| `isBestSeller` | boolean | Yes | Derived from sales, admin-overridable |
| `lowStockThreshold` | number | Yes | Default 5 |
| `ratingAverage` | number | Yes | Denormalized, 0–5 |
| `ratingCount` | number | Yes | Denormalized |
| `soldCount` | number | Yes | Denormalized, drives best sellers |
| `publishedAt` | Date | No | Set on first publish |
| `deletedAt` | Date | No | Soft delete; default `null` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ slug: 1 }` unique partial where `deletedAt: null` · `{ sku: 1 }` unique · `{ status: 1, publishedAt: -1 }` · `{ categoryId: 1, status: 1 }` · `{ brandId: 1, status: 1 }` · `{ sellingPrice: 1 }` · `{ ratingAverage: -1 }` · `{ soldCount: -1 }` · `{ isFeatured: 1, status: 1 }` · text index on `name`, `shortDescription`, `description`

**Rules**

- `sellingPrice` must not exceed `regularPrice`.
- `discountPercent` is recalculated on every price change.
- `ratingAverage` and `ratingCount` change only through the review moderation service.
- Archived products remain readable by admin and order history, never by the storefront.

---

### 4.9 productVariants

One row per sellable combination. Products without options get a single `default` variant.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `productId` | ObjectId | Yes | |
| `sku` | string | Yes | Unique |
| `attributes` | Map | Yes | `{ "color": "black", "size": "m" }` |
| `price` | number | No | Paisa override; falls back to product price |
| `image` | object | No | Variant-specific image |
| `isDefault` | boolean | Yes | True for single-variant products |
| `isActive` | boolean | Yes | Default `true` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ sku: 1 }` unique · `{ productId: 1, isActive: 1 }` · `{ productId: 1, attributes: 1 }`

**Rules**

- A product must always have at least one active variant.
- The `(productId, attributes)` pair is unique; two variants cannot share the same combination.
- Deleting a variant is only allowed when it has never been ordered.

---

### 4.10 inventory

Current stock per variant. The only collection mutated by stock operations.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `variantId` | ObjectId | Yes | Unique |
| `productId` | ObjectId | Yes | Denormalized for reporting |
| `stock` | number | Yes | Physical units on hand |
| `reserved` | number | Yes | Units held by pending orders |
| `sold` | number | Yes | Lifetime units sold |
| `lowStockThreshold` | number | Yes | Default from product |
| `updatedAt` | Date | Yes | |

**Indexes:** `{ variantId: 1 }` unique · `{ productId: 1 }` · `{ stock: 1 }` · `{ reserved: 1 }`

**Derived values**

```text
available = stock − reserved
stockStatus = available <= 0 ? "out_of_stock"
            : available <= lowStockThreshold ? "low_stock"
            : "in_stock"
```

**Rules**

- `stock` and `reserved` are never below zero.
- `available` is what the storefront displays and what carts validate against.
- Every change also writes an `inventoryMovements` row in the same transaction.

---

### 4.11 inventoryMovements

Append-only stock ledger. Every change has a reason and an actor.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `variantId` | ObjectId | Yes | |
| `productId` | ObjectId | Yes | |
| `type` | string | Yes | `stock_in`, `stock_out`, `adjustment`, `reservation`, `release`, `sale`, `return` |
| `quantity` | number | Yes | Signed delta |
| `previousStock` | number | Yes | |
| `newStock` | number | Yes | |
| `reason` | string | Yes | Human-readable |
| `reference` | string | No | PO number, order number, return ID |
| `orderId` | ObjectId | No | When caused by an order |
| `actorId` | ObjectId | No | Null for system operations |
| `actorType` | string | Yes | `admin`, `system`, `customer` |
| `createdAt` | Date | Yes | |

**Indexes:** `{ variantId: 1, createdAt: -1 }` · `{ orderId: 1 }` · `{ type: 1, createdAt: -1 }` · `{ actorId: 1, createdAt: -1 }` · `{ createdAt: -1 }`

**Rules**

- Insert-only; no updates or deletes through the application.
- `newStock − previousStock` must equal `quantity`.

---

### 4.12 carts

One active cart per customer. Guest carts live in the browser and merge on login.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | Unique |
| `items` | object[] | Yes | See below |
| `couponCode` | string | No | Re-validated on every read |
| `updatedAt` | Date | Yes | |
| `createdAt` | Date | Yes | |

**Cart item**

| Field | Type | Notes |
| --- | --- | --- |
| `variantId` | ObjectId | |
| `productId` | ObjectId | Denormalized |
| `quantity` | number | 1–99 |
| `priceAtAdd` | number | Used to detect price changes |
| `addedAt` | Date | |

**Indexes:** `{ userId: 1 }` unique · `{ updatedAt: 1 }` TTL 90 days

**Rules**

- Items are merged by `variantId`; adding the same variant increases quantity.
- Prices are **not** trusted from the cart; they are recalculated from `products` and `productVariants` on every read and at checkout.
- `priceAtAdd` only drives the "price changed" notice.

---

### 4.13 wishlists

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | Unique |
| `items` | object[] | Yes | `{ productId, variantId, addedAt }` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ userId: 1 }` unique · `{ "items.productId": 1 }`

---

### 4.14 orders

Order header. Line items live in `orderItems`; addresses and totals are snapshots.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `orderNumber` | string | Yes | `ORD-YYYYMMDD-NNNN`, unique |
| `userId` | ObjectId | Yes | |
| `status` | string | Yes | See [§7.6](#76-status-machines) |
| `paymentStatus` | string | Yes | Mirrors the latest payment |
| `itemCount` | number | Yes | Denormalized |
| `subtotal` | number | Yes | Paisa |
| `discount` | number | Yes | |
| `shipping` | number | Yes | |
| `tax` | number | Yes | |
| `total` | number | Yes | |
| `currency` | string | Yes | `BDT` |
| `couponCode` | string | No | |
| `shippingAddress` | object | Yes | Full snapshot |
| `billingAddress` | object | No | Defaults to shipping |
| `deliveryMethod` | string | Yes | `standard`, `express`, `pickup` |
| `customerNote` | string | No | Max 500 characters |
| `timeline` | object[] | Yes | `{ status, note, actorType, actorId, at }`, capped at 50 |
| `idempotencyKey` | string | No | Unique sparse |
| `requestHash` | string | No | Detects key reuse with a different body |
| `reservationExpiresAt` | Date | No | Pending-order stock hold |
| `confirmedAt` | Date | No | |
| `shippedAt` | Date | No | |
| `deliveredAt` | Date | No | |
| `cancelledAt` | Date | No | |
| `cancelReason` | string | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ orderNumber: 1 }` unique · `{ userId: 1, createdAt: -1 }` · `{ status: 1, createdAt: -1 }` · `{ paymentStatus: 1 }` · `{ createdAt: -1 }` · `{ idempotencyKey: 1 }` unique sparse · `{ reservationExpiresAt: 1 }` sparse

**Rules**

- Totals are written once and never recomputed from live prices.
- `shippingAddress` is a copy, not a reference to `addresses`.
- Status only moves forward through allowed transitions; each change appends to `timeline`.

---

### 4.15 orderItems

Purchased lines. Every field that affects money or display is a snapshot.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `orderId` | ObjectId | Yes | |
| `productId` | ObjectId | Yes | |
| `variantId` | ObjectId | Yes | Always set — default variant for simple products |
| `name` | string | Yes | Snapshot |
| `slug` | string | Yes | Snapshot |
| `sku` | string | Yes | Snapshot |
| `image` | object | No | Snapshot |
| `attributes` | Map | No | Snapshot |
| `unitPrice` | number | Yes | Snapshot, paisa |
| `quantity` | number | Yes | |
| `lineTotal` | number | Yes | `unitPrice × quantity` |
| `reviewed` | boolean | Yes | Default `false` |
| `returnedQuantity` | number | Yes | Default 0 |
| `refundedQuantity` | number | Yes | Default 0 |
| `createdAt` | Date | Yes | |

**Indexes:** `{ orderId: 1 }` · `{ productId: 1, createdAt: -1 }` · `{ variantId: 1 }`

**Rules**

- Never updated after creation except `reviewed`, `returnedQuantity`, and `refundedQuantity`.
- `returnedQuantity + refundedQuantity ≤ quantity`.
- A review requires `reviewed: false` and a delivered order.

---

### 4.16 payments

One row per payment attempt. Gateway payloads are trimmed, never stored raw.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `orderId` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | |
| `provider` | string | Yes | `cod`, `sslcommerz`, `bkash`, `nagad`, `rocket` |
| `method` | string | No | `card`, `mobile_wallet`, `cod` |
| `amount` | number | Yes | Paisa |
| `currency` | string | Yes | |
| `status` | string | Yes | `pending`, `processing`, `paid`, `failed`, `cancelled`, `partially_refunded`, `refunded` |
| `transactionId` | string | No | Gateway reference, unique sparse |
| `gatewaySessionId` | string | No | |
| `failureReason` | string | No | |
| `idempotencyKey` | string | No | Unique sparse |
| `paidAt` | Date | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ orderId: 1 }` · `{ transactionId: 1 }` unique sparse · `{ idempotencyKey: 1 }` unique sparse · `{ status: 1, createdAt: -1 }` · `{ userId: 1, createdAt: -1 }`

**Rules**

- At most one `paid` payment per order, enforced by a partial unique index on `{ orderId: 1 }` where `status: "paid"`.
- Card numbers, CVVs, and gateway passwords are never stored.
- A duplicate webhook finds the existing `transactionId` and exits without changes.

---

### 4.17 refunds

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `paymentId` | ObjectId | Yes | |
| `orderId` | ObjectId | Yes | |
| `returnId` | ObjectId | No | When tied to a return |
| `amount` | number | Yes | Paisa |
| `reason` | string | Yes | |
| `status` | string | Yes | `pending`, `processing`, `completed`, `failed` |
| `gatewayRefundId` | string | No | Unique sparse |
| `processedBy` | ObjectId | No | Admin actor |
| `processedAt` | Date | No | |
| `idempotencyKey` | string | No | Unique sparse |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ orderId: 1 }` · `{ paymentId: 1 }` · `{ status: 1, createdAt: -1 }` · `{ gatewayRefundId: 1 }` unique sparse

**Rules**

- Total refunds per payment must never exceed the captured amount.
- A completed refund updates `payments.status` to `partially_refunded` or `refunded`.

---

### 4.18 shipments

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `orderId` | ObjectId | Yes | Unique |
| `courier` | string | No | `pathao`, `steadfast`, `redx`, `paperfly`, `manual` |
| `trackingNumber` | string | No | |
| `status` | string | Yes | `pending`, `picked_up`, `in_transit`, `out_for_delivery`, `delivered`, `failed`, `returned` |
| `events` | object[] | Yes | `{ status, note, location, at }` |
| `estimatedDeliveryAt` | Date | No | |
| `deliveredAt` | Date | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ orderId: 1 }` unique · `{ trackingNumber: 1 }` sparse · `{ status: 1, updatedAt: -1 }`

---

### 4.19 coupons

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `code` | string | Yes | Uppercase, unique |
| `type` | string | Yes | `percentage`, `fixed`, `free_shipping` |
| `value` | number | Yes | Percent (1–100) or paisa |
| `minOrderAmount` | number | Yes | Default 0 |
| `maxDiscount` | number | No | Paisa cap |
| `startsAt` | Date | Yes | |
| `expiresAt` | Date | Yes | |
| `usageLimit` | number | No | Global cap |
| `perCustomerLimit` | number | Yes | Default 1 |
| `usedCount` | number | Yes | Denormalized |
| `applicableProducts` | ObjectId[] | Yes | Empty means all |
| `applicableCategories` | ObjectId[] | Yes | Empty means all |
| `firstOrderOnly` | boolean | Yes | |
| `isActive` | boolean | Yes | |
| `createdBy` | ObjectId | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ code: 1 }` unique · `{ isActive: 1, startsAt: 1, expiresAt: 1 }` · `{ usedCount: 1 }`

**Rules**

- Codes are stored uppercase and compared uppercase.
- `usedCount` is advisory; `couponUsages` is the source of truth and is checked inside the order transaction.
- Coupons are deactivated, never deleted.

---

### 4.20 couponUsages

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `couponId` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | |
| `orderId` | ObjectId | Yes | Unique |
| `code` | string | Yes | Snapshot |
| `discountAmount` | number | Yes | Paisa |
| `usedAt` | Date | Yes | |

**Indexes:** `{ orderId: 1 }` unique · `{ couponId: 1, userId: 1 }` · `{ userId: 1, usedAt: -1 }` · `{ couponId: 1, usedAt: -1 }`

---

### 4.21 reviews

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `productId` | ObjectId | Yes | |
| `orderItemId` | ObjectId | Yes | Unique among live reviews |
| `userId` | ObjectId | Yes | |
| `rating` | number | Yes | 1–5 |
| `title` | string | No | |
| `comment` | string | Yes | 10–2000 characters |
| `images` | string[] | No | Max 5 |
| `isVerifiedPurchase` | boolean | Yes | Always true in v1 |
| `status` | string | Yes | `pending`, `approved`, `hidden`, `reported` |
| `adminReply` | object | No | `{ body, by, at }` |
| `reportedBy` | ObjectId[] | No | |
| `reportReason` | string | No | |
| `moderatedBy` | ObjectId | No | |
| `moderatedAt` | Date | No | |
| `deletedAt` | Date | No | Soft delete; default `null` |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ orderItemId: 1 }` unique partial where `deletedAt: null` · `{ productId: 1, status: 1, createdAt: -1 }` · `{ userId: 1, createdAt: -1 }` · `{ status: 1, createdAt: -1 }`

---

### 4.22 returns

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `orderId` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | |
| `items` | object[] | Yes | `{ orderItemId, quantity, reason }` |
| `reason` | string | Yes | |
| `images` | string[] | No | Evidence |
| `status` | string | Yes | `requested`, `approved`, `rejected`, `picked_up`, `received`, `refunded` |
| `adminNote` | string | No | |
| `refundId` | ObjectId | No | |
| `requestedAt` | Date | Yes | |
| `resolvedAt` | Date | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ orderId: 1 }` · `{ userId: 1, createdAt: -1 }` · `{ status: 1, createdAt: -1 }`

**Rules**

- One open return per order line.
- Approved returns may restore stock, recorded as `inventoryMovements` with the return ID as reference.

---

### 4.23 notifications

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | |
| `type` | string | Yes | `order_placed`, `payment_confirmed`, `order_shipped`, `order_delivered`, `order_cancelled`, `refund_processed`, `price_drop`, `promotion`, `security` |
| `title` | string | Yes | |
| `message` | string | Yes | |
| `link` | string | No | In-app route |
| `channel` | string | Yes | `in_app`, `email`, `sms` |
| `isRead` | boolean | Yes | Default `false` |
| `readAt` | Date | No | |
| `createdAt` | Date | Yes | |

**Indexes:** `{ userId: 1, isRead: 1, createdAt: -1 }` · `{ userId: 1, createdAt: -1 }` · `{ createdAt: 1 }` TTL 180 days

**Note:** `channel` records how the notification was delivered; one logical event may create several rows, one per channel.

---

### 4.24 banners

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `title` | string | Yes | Admin label |
| `placement` | string | Yes | `home_hero`, `home_promo`, `announcement`, `category` |
| `image` | object | Yes | `{ url, publicId, alt }` |
| `mobileImage` | object | No | |
| `link` | string | No | |
| `sortOrder` | number | Yes | |
| `startsAt` | Date | No | |
| `endsAt` | Date | No | |
| `isActive` | boolean | Yes | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ placement: 1, isActive: 1, sortOrder: 1 }` · `{ startsAt: 1, endsAt: 1 }`

---

### 4.25 pages

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `slug` | string | Yes | `about`, `contact`, `faq`, `privacy-policy`, `terms`, `return-policy` |
| `title` | string | Yes | |
| `content` | string | Yes | Sanitized HTML |
| `seo` | object | No | `{ title, description }` |
| `status` | string | Yes | `draft`, `published` |
| `updatedBy` | ObjectId | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ slug: 1 }` unique

---

### 4.26 settings

One document per configuration section. Secrets are write-only at the API layer.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `key` | string | Yes | `store`, `payment`, `shipping`, `tax`, `notifications`, `security` |
| `value` | object | Yes | Section payload |
| `updatedBy` | ObjectId | No | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ key: 1 }` unique

**Example value**

```json
{
  "key": "store",
  "value": {
    "name": "Atelier",
    "supportEmail": "support@example.com",
    "currency": "BDT",
    "freeDeliveryThreshold": 500000,
    "returnWindowDays": 7
  }
}
```

---

### 4.27 auditLogs

Append-only record of administrative actions.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `actorId` | ObjectId | Yes | |
| `actorRole` | string | Yes | |
| `action` | string | Yes | `product.update`, `order.status_change`, `refund.process` |
| `entity` | string | Yes | Collection name |
| `entityId` | ObjectId | No | |
| `before` | object | No | Changed fields only |
| `after` | object | No | Changed fields only |
| `ip` | string | No | |
| `userAgent` | string | No | |
| `createdAt` | Date | Yes | |

**Indexes:** `{ actorId: 1, createdAt: -1 }` · `{ entity: 1, entityId: 1, createdAt: -1 }` · `{ action: 1, createdAt: -1 }` · `{ createdAt: -1 }`

**Rules**

- No update or delete operations are exposed.
- `before` and `after` must never contain passwords, tokens, or full gateway payloads.

---

### 4.28 supportTickets

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | ObjectId | Yes | |
| `userId` | ObjectId | Yes | |
| `orderId` | ObjectId | No | |
| `subject` | string | Yes | |
| `category` | string | Yes | `order`, `payment`, `delivery`, `product`, `other` |
| `status` | string | Yes | `open`, `pending`, `resolved`, `closed` |
| `priority` | string | Yes | `low`, `normal`, `high` |
| `assignedTo` | ObjectId | No | Admin |
| `messages` | object[] | Yes | `{ senderId, senderType, body, attachments, createdAt }` |
| `lastMessageAt` | Date | Yes | |
| `createdAt` / `updatedAt` | Date | Yes | |

**Indexes:** `{ userId: 1, createdAt: -1 }` · `{ status: 1, lastMessageAt: -1 }` · `{ assignedTo: 1, status: 1 }`

---

### 4.29 sequences *(internal)*

Atomic counters for human-readable numbers.

| Field | Type | Req | Notes |
| --- | --- | :---: | --- |
| `_id` | string | Yes | `order:20261129` |
| `value` | number | Yes | Last issued number |
| `updatedAt` | Date | Yes | |

Issued with:

```js
const seq = await Sequence.findOneAndUpdate(
  { _id: `order:${yyyymmdd}` },
  { $inc: { value: 1 } },
  { new: true, upsert: true }
);
```

---

## 5. Index strategy

### 5.1 Unique constraints

| Collection | Index | Notes |
| --- | --- | --- |
| `users` | `{ email: 1 }` | Case-normalized before write |
| `users` | `{ googleId: 1 }` sparse | Google accounts |
| `roles` | `{ slug: 1 }` | |
| `permissions` | `{ key: 1 }` | |
| `sessions` | `{ refreshTokenHash: 1 }` | |
| `categories` | `{ slug: 1 }` partial `deletedAt: null` | |
| `brands` | `{ slug: 1 }` partial `deletedAt: null` | |
| `products` | `{ slug: 1 }` partial `deletedAt: null` | |
| `products` | `{ sku: 1 }` | Never reused |
| `productVariants` | `{ sku: 1 }` | |
| `inventory` | `{ variantId: 1 }` | |
| `carts` | `{ userId: 1 }` | |
| `wishlists` | `{ userId: 1 }` | |
| `orders` | `{ orderNumber: 1 }` | |
| `orders` | `{ idempotencyKey: 1 }` sparse | Duplicate order prevention |
| `payments` | `{ transactionId: 1 }` sparse | Duplicate webhook prevention |
| `payments` | `{ orderId: 1 }` partial `status: "paid"` | One paid payment per order |
| `refunds` | `{ gatewayRefundId: 1 }` sparse | |
| `shipments` | `{ orderId: 1 }` | |
| `coupons` | `{ code: 1 }` | |
| `couponUsages` | `{ orderId: 1 }` | One coupon per order |
| `reviews` | `{ orderItemId: 1 }` partial `deletedAt: null` | One live review per line |
| `pages` | `{ slug: 1 }` | |
| `settings` | `{ key: 1 }` | |

> **Partial index requirement:** any document covered by a partial unique index must store `deletedAt: null` explicitly. A missing field does not match `{ deletedAt: null }`, so uniqueness would silently stop applying to it. Set `default: null` on every soft-delete field.

### 5.2 Query indexes

| Collection | Index | Serves |
| --- | --- | --- |
| `products` | `{ status: 1, publishedAt: -1 }` | New arrivals |
| `products` | `{ categoryId: 1, status: 1 }` | Category pages |
| `products` | `{ brandId: 1, status: 1 }` | Brand pages |
| `products` | `{ sellingPrice: 1 }` | Price filter and sort |
| `products` | `{ ratingAverage: -1 }` | Rating sort |
| `products` | `{ soldCount: -1 }` | Best sellers |
| `orders` | `{ userId: 1, createdAt: -1 }` | Customer order history |
| `orders` | `{ status: 1, createdAt: -1 }` | Admin queue |
| `orderItems` | `{ orderId: 1 }` | Order detail |
| `inventoryMovements` | `{ variantId: 1, createdAt: -1 }` | Stock history |
| `auditLogs` | `{ actorId: 1, createdAt: -1 }` | Admin activity |
| `notifications` | `{ userId: 1, isRead: 1, createdAt: -1 }` | Badge and list |

### 5.3 Text search

```js
ProductSchema.index(
  { name: "text", shortDescription: "text", description: "text" },
  { weights: { name: 10, shortDescription: 5, description: 1 }, name: "product_text" }
);
```

MongoDB text search is adequate for the MVP. If relevance or typo tolerance becomes important, move to Atlas Search and keep this index for fallback.

### 5.4 TTL indexes

| Collection | Field | Expiry | Reason |
| --- | --- | --- | --- |
| `sessions` | `expiresAt` | On expiry | Dead sessions |
| `carts` | `updatedAt` | 90 days | Abandoned carts |
| `notifications` | `createdAt` | 180 days | Old in-app messages |

TTL runs about once per minute and is not a security control — always check expiry in queries too.

---

## 6. Transactions and consistency

MongoDB multi-document transactions require a replica set. Atlas provides one by default.

### 6.1 Order placement

```text
BEGIN
  1. Read cart; validate items, prices, coupon, stock
  2. inventory.updateOne(
       { variantId, $expr: { $gte: [{ $subtract: ["$stock", "$reserved"] }, qty] } },
       { $inc: { reserved: qty } }
     )
  3. Create order (status pending, totals frozen)
  4. Create orderItems (snapshots)
  5. Create payment (pending)
  6. Create couponUsage (if any) and $inc coupon.usedCount
  7. Clear cart
COMMIT
  8. Queue confirmation notification (outside the transaction)
```

If any step fails, the whole transaction aborts and no stock is held.

### 6.2 Payment verification

```text
BEGIN
  1. Lock payment by ID; exit if already paid (idempotent)
  2. Verify amount, currency, and order reference with the gateway
  3. payment.status = paid, paidAt = now
  4. order.paymentStatus = paid, order.status = confirmed
  5. inventory: reserved -= qty, sold += qty
  6. Append order timeline entry
COMMIT
```

A webhook and a browser redirect may race. The partial unique index on paid payments plus the status check makes the second attempt a no-op.

### 6.3 Refund

```text
BEGIN
  1. Validate refundable amount against captured amount
  2. Create refund (processing)
  3. Update order/payment status
COMMIT
  4. Call the gateway
  5. On success: refund.status = completed, gatewayRefundId set
  6. On failure: refund.status = failed, reason stored
```

### 6.4 Stock adjustment

```text
BEGIN
  1. Update inventory with a guard against negative stock
  2. Insert inventoryMovements with previous and new values
COMMIT
```

### 6.5 Where transactions are mandatory

| Operation | Transaction |
| --- | :---: |
| Place order | Yes |
| Confirm payment | Yes |
| Cancel order and restore stock | Yes |
| Refund | Yes |
| Stock adjustment | Yes |
| Coupon redemption | Yes |
| Review approval and rating update | Yes |
| Notification creation | No |
| Audit log write | No (best effort) |

---

## 7. Business rules in the schema

### 7.1 Money

| Rule | Enforcement |
| --- | --- |
| Integer paisa only | Validator rejects non-integers |
| Line totals stored | Written at order creation |
| Totals frozen | Never recomputed after placement |
| No float math | Service layer uses integer arithmetic |

### 7.2 Inventory

| Rule | Enforcement |
| --- | --- |
| No negative stock | Guarded `updateOne` with `$expr` |
| No overselling | `reserved` incremented inside the order transaction |
| Release expired holds | Scheduled job cancels pending orders past `reservationExpiresAt` |
| Restore on cancel | `reserved -= qty` in the cancel transaction |
| Full audit | Every change writes `inventoryMovements` |

### 7.3 Order snapshots

Orders must remain readable even if the product is renamed, repriced, archived, or deleted:

- `orderItems` copies name, slug, SKU, image, attributes, and unit price.
- `orders.shippingAddress` copies the full address.
- `orders.totals` copies every amount.
- Product edits never touch historical orders.

### 7.4 Coupons

| Rule | Enforcement |
| --- | --- |
| One use per order | Unique index on `couponUsages.orderId` |
| Per-customer limit | Count usages in the transaction |
| Global limit | Count usages; `usedCount` is advisory |
| Date window | Checked in the service, indexed for listing |
| Applicability | Product and category arrays compared server-side |

### 7.5 Reviews

| Rule | Enforcement |
| --- | --- |
| Verified purchase only | `orderItemId` must belong to a delivered order of that user |
| One review per line | Partial unique index on `orderItemId` |
| Rating aggregation | `products.ratingAverage` and `ratingCount` updated on approval |
| Moderation | `status` transitions only through admin endpoints |

### 7.6 Status machines

| Entity | States |
| --- | --- |
| Order | `pending → confirmed → processing → packed → shipped → out_for_delivery → delivered`, plus `cancelled`, `failed`, `return_requested`, `returned`, `refunded` |
| Payment | `pending → processing → paid`, plus `failed`, `cancelled`, `partially_refunded`, `refunded` |
| Return | `requested → approved → picked_up → received → refunded`, plus `rejected` |
| Refund | `pending → processing → completed`, plus `failed` |
| Review | `pending → approved`, plus `hidden`, `reported` |

The service layer validates transitions; the schema stores the current value and the timeline.

---

## 8. Data lifecycle

### 8.1 Soft delete versus archive

| Situation | Action |
| --- | --- |
| Product removed from sale | `status: archived`, `deletedAt` set |
| Customer deletes account | Anonymize PII, set `status: pending_deletion`, `deletedAt` |
| Category or brand removed | `deletedAt` set, only when unused |
| Review removed | `deletedAt` set, rating recalculated |
| Coupon retired | `isActive: false` |

### 8.2 Retention

| Data | Retention | Notes |
| --- | --- | --- |
| Orders, payments, refunds | 7 years | Financial records |
| Audit logs | 7 years | Dispute and compliance |
| Support tickets | 3 years | |
| Sessions | 30 days after expiry | TTL |
| Carts | 90 days inactive | TTL |
| Notifications | 180 days | TTL |
| Soft-deleted products | 1 year, then purge | Only if unreferenced |
| Analytics aggregates | Indefinite | No PII |

### 8.3 Privacy

| Rule | Implementation |
| --- | --- |
| No card data | Hosted or tokenized gateway flows only |
| Tokens hashed | SHA-256 for refresh and reset tokens |
| PII minimization | Only name, email, phone, address |
| Deletion requests | Anonymize user fields; keep financial records |
| Access control | Admin reads logged in `auditLogs` |
| Exports | CSV exports logged and time-limited |

**Anonymization on deletion**

```text
name  → "Deleted customer"
email → "deleted+<userId>@invalid.local"
phone → null
avatarUrl → null
addresses.deletedAt → now
```

---

## 9. Performance and capacity

### 9.1 Expected volume (first year)

| Collection | Estimate | Notes |
| --- | ---: | --- |
| Products | 1,000–10,000 | With 1–5 variants each |
| Orders | 50,000–200,000 | Seasonal peaks |
| Order items | 3–5 per order | |
| Inventory movements | 3–10 per order | |
| Users | 50,000–200,000 | |
| Notifications | 3–5 per order | TTL keeps this bounded |
| Audit logs | 100–500 per day | |

### 9.2 Read patterns

| Path | Frequency | Index |
| --- | --- | --- |
| Product listing | Very high | Status + category/brand + sort |
| Product detail | High | Slug |
| Cart read | High | User ID |
| Order history | Medium | User + date |
| Admin order queue | Medium | Status + date |
| Dashboard aggregates | Low, heavy | Date range on `createdAt` |

### 9.3 Practices

- Use `.lean()` for read-only queries.
- Project only required fields on listings.
- Avoid unbounded `find()`; always paginate.
- Cache homepage sections and category trees for 60 seconds.
- Denormalize ratings, sales counts, and item counts instead of aggregating per request.
- Archive old notifications rather than scanning the full collection.
- Watch index size: every extra index slows writes to `products` and `orders`.

---

## 10. Seed data

Run once after migrations, idempotently.

| Data | Contents |
| --- | --- |
| Permissions | All keys from `api-documentation.md` §3.4 |
| Roles | `customer`, `admin`, `super_admin`, `order_manager`, `inventory_manager`, `support_agent` |
| Super admin | One account from environment variables |
| Categories | Electronics, Fashion with subcategories from SRS §4.3 |
| Brands | 5–10 sample brands |
| Products | 30–50 products with images, variants, and stock |
| Settings | `store`, `payment`, `shipping`, `tax`, `notifications` sections |
| Pages | About, contact, FAQ, privacy, terms, return policy |

Seed script rules:

- Upsert by natural key (`slug`, `key`, `code`), never duplicate.
- Refuse to run against production unless `ALLOW_SEED=true`.
- Never seed real customer data.

---

## 11. Migrations

| Rule | Detail |
| --- | --- |
| Tool | `migrate-mongo` or a small custom runner |
| Naming | `YYYYMMDDHHMM-description.js` |
| Direction | Every migration has `up` and `down` |
| Deploy order | Migrate before starting the new app version |
| Backups | Take a snapshot before destructive migrations |
| Reversibility | Prefer additive changes; avoid dropping fields in the same release |
| Testing | Run against a staging copy first |

**Safe change sequence**

1. Add the new field as optional.
2. Deploy code that writes both old and new.
3. Backfill in batches.
4. Switch reads to the new field.
5. Remove the old field in a later release.

---

## 12. Mongoose conventions

```js
import { Schema, model } from "mongoose";

const productSchema = new Schema(
  {
    name: { type: String, required: true, trim: true, maxlength: 200 },
    slug: { type: String, required: true, lowercase: true, trim: true },
    sku: { type: String, required: true, uppercase: true, trim: true },
    regularPrice: { type: Number, required: true, min: 0, validate: Number.isInteger },
    sellingPrice: { type: Number, required: true, min: 0, validate: Number.isInteger },
    status: { type: String, enum: ["draft", "published", "archived"], default: "draft" },
    deletedAt: { type: Date, default: null }
  },
  { timestamps: true, versionKey: "__v" }
);

productSchema.index(
  { slug: 1 },
  { unique: true, partialFilterExpression: { deletedAt: null } }
);
productSchema.index({ sku: 1 }, { unique: true });
productSchema.index({ status: 1, publishedAt: -1 });

productSchema.pre("validate", function (next) {
  if (this.sellingPrice > this.regularPrice) {
    return next(new Error("sellingPrice cannot exceed regularPrice"));
  }
  this.discountPercent = this.regularPrice
    ? Math.round(((this.regularPrice - this.sellingPrice) / this.regularPrice) * 100)
    : 0;
  next();
});

export const Product = model("Product", productSchema);
```

**House rules**

| Rule | Reason |
| --- | --- |
| `timestamps: true` on every schema | Consistent audit fields |
| `strict: "throw"` in services | Reject unknown fields |
| Validate money as integers | Prevent float drift |
| Use `select: false` on `passwordHash` | Never leak by accident |
| Use `lean()` on reads | Lower memory and CPU |
| Name indexes explicitly | Easier to spot in `explain()` |
| Avoid `$where` and unbounded regex | Injection and performance risk |

---

## 13. Requirements traceability

| SRS requirement | Where it is handled |
| --- | --- |
| §7 Collections | §3.3 and §4 (all 27) |
| §7.1 Relationships | §3.2 |
| Unique indexes for email, SKU, slug, transaction IDs | §5.1 |
| Integer money, no floating point | §2.3, §7.1 |
| Order item and pricing snapshots | §4.14, §4.15, §7.3 |
| Transactions for order and stock updates | §6.1–6.4 |
| Pagination for large collections | §9.3 |
| `createdAt` and `updatedAt` | §2.4 |
| Soft deletion and archival | §2.5, §8.1 |
| Data retention and privacy | §8.2, §8.3 |
| Role-based access control | §4.2, §4.3 |
| Inventory reservation and restoration | §4.10, §4.11, §7.2 |
| Coupon limits and usage tracking | §4.19, §4.20, §7.4 |
| Verified-purchase reviews | §4.21, §7.5 |
| Order status timeline | §4.14, §7.6 |
| Audit logging | §4.27 |
| Payment idempotency and webhooks | §4.16 |
