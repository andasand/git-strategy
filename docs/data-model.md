# Conceptual data model

These entities describe the planned PostgreSQL model. M2 will translate them into versioned migrations.

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : classifies
    USERS ||--o{ CARTS : owns
    CARTS ||--o{ CART_ITEMS : contains
    PRODUCTS ||--o{ CART_ITEMS : appears_in
    USERS ||--o{ ORDERS : places
    CARTS ||--o| ORDERS : produces
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in

    CATEGORIES {
        bigint id PK
        text slug UK
        text name
        timestamptz created_at
    }
    PRODUCTS {
        bigint id PK
        text source_id UK
        bigint category_id FK
        text name
        text description
        numeric unit_price
        numeric rating
        integer available_quantity
        timestamptz created_at
        timestamptz updated_at
    }
    USERS {
        bigint id PK
        text synthetic_handle UK
        timestamptz created_at
    }
    CARTS {
        bigint id PK
        bigint user_id FK
        text status
        timestamptz created_at
        timestamptz updated_at
    }
    CART_ITEMS {
        bigint cart_id PK, FK
        bigint product_id PK, FK
        integer quantity
        timestamptz created_at
        timestamptz updated_at
    }
    ORDERS {
        bigint id PK
        bigint user_id FK
        bigint cart_id FK, UK
        text idempotency_key
        numeric total_amount
        timestamptz created_at
    }
    ORDER_ITEMS {
        bigint order_id PK, FK
        bigint product_id PK, FK
        text product_name
        integer quantity
        numeric unit_price
        timestamptz created_at
    }
```

## Integrity rules

| Entity | Constraints and semantics |
| --- | --- |
| Categories | Unique normalized slug and a nonempty name. |
| Products | Stable unique source ID, required category, nonempty name, rating `numeric(3,2)` from 0 to 5, and integer inventory at least zero. Price is `numeric(12,2)` and nonnegative. |
| Users | Unique synthetic handle. No real names, customer records, or payment details. |
| Carts | Required owner, limited statuses of open or checked out, and at most one open cart per user. Enforce ownership consistency for orders using a composite cart-owner reference. |
| Cart items | Composite cart/product key, positive integer quantity, and required references. Cart changes do not reserve stock. |
| Orders | Unique cart and unique user/idempotency-key pair. Total is `numeric(18,2)` and nonnegative, using one simulated currency (USD). |
| Order items | Composite order/product key, positive integer quantity, nonnegative `numeric(12,2)` snapshot price, and snapshot product name. Each completed order has at least one line. The service validates totals, bounds quantities, and guarantees order completeness inside the transaction. |

Timestamps are timezone-aware. Keep historical references valid by restricting deletion of referenced users, carts, and products. A product deactivation policy can be added if needed. Baseline integrity enforcement includes indexes backing primary keys and uniqueness constraints. Performance-specific indexes are experimental variants.

## Checkout transaction boundary

1. Accept an idempotency key and target cart ID. Begin a PostgreSQL transaction at the planned Read Committed baseline. Lock the user-owned cart row and recheck for an order with the same user/key. Return the prior order for a matching cart and reject reuse with a different cart.
2. Verify the cart is open and nonempty. Cart mutations take the same cart lock before modifying items. Read cart lines, then lock referenced product rows in ascending product ID order. Import batches that update existing products use that ordering too.
3. Confirm stock and capture current prices and names. Decrement stock, insert the order and price snapshots, and mark the cart checked out in the same transaction. Keep external calls outside this boundary.
4. Commit before returning success. Roll back every write on failure. A concurrent request using the same key on another cart is resolved by the unique user/key constraint. After rollback, inspect the committed order and return a conflict for a different cart. A retry after an uncertain response uses the original key.

Use integration tests for concurrent last-unit purchases, duplicate checkout, cart mutation races, and mid-transaction failure. Capture lock waits and pool waits separately during E5.
