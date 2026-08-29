# Matsagar V1 — Database Design

## 1. Database Strategy

Matsagar V1 will use **PostgreSQL** as the primary relational database.

### Why PostgreSQL?

* Strong relational data integrity
* Transactions for sales and inventory
* Foreign-key relationships
* Reliable reporting and analytics
* Suitable for customers, suppliers, products, purchases and sales
* Easy integration with Node.js

### V1 Decision

```text
Primary Database: PostgreSQL

Optional Future Database:
MongoDB — only if flexible product specifications/catalog data
becomes necessary.
```

For V1, we will **not introduce MongoDB unless required**.

---

# 2. High-Level Entity Relationship

```text
                    ┌──────────────┐
                    │    users     │
                    └──────┬───────┘
                           │
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   customers          suppliers          audit_logs


                    ┌──────────────┐
                    │  categories  │
                    └──────┬───────┘
                           │
                           ▼
                       products
                           │
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
        purchase_items               sale_items
             │                           │
             ▼                           ▼
        purchases                      sales
                                         │
                                         ▼
                                     customers


                    products
                       │
                       ▼
                inventory_transactions
```

---

# 3. Core Tables

## 3.1 users

Stores application users/admin/staff.

| Column        | Type         | Constraints      |
| ------------- | ------------ | ---------------- |
| id            | UUID         | PK               |
| name          | VARCHAR(100) | NOT NULL         |
| email         | VARCHAR(255) | UNIQUE, NOT NULL |
| password_hash | TEXT         | NOT NULL         |
| role          | VARCHAR(30)  | NOT NULL         |
| is_active     | BOOLEAN      | DEFAULT true     |
| created_at    | TIMESTAMP    | NOT NULL         |
| updated_at    | TIMESTAMP    | NOT NULL         |

### Roles

```text
ADMIN
MANAGER
STAFF
```

---

# 4. customers

Stores customer information.

| Column     | Type         | Constraints |
| ---------- | ------------ | ----------- |
| id         | UUID         | PK          |
| name       | VARCHAR(150) | NOT NULL    |
| phone      | VARCHAR(20)  | NOT NULL    |
| email      | VARCHAR(255) | NULL        |
| address    | TEXT         | NULL        |
| city       | VARCHAR(100) | NULL        |
| state      | VARCHAR(100) | NULL        |
| pincode    | VARCHAR(10)  | NULL        |
| created_at | TIMESTAMP    | NOT NULL    |
| updated_at | TIMESTAMP    | NOT NULL    |

### Indexes

```text
INDEX customers_phone_idx ON customers(phone)
INDEX customers_name_idx ON customers(name)
```

Phone number will be frequently used for customer search.

---

# 5. suppliers

Stores supplier/vendor information.

| Column       | Type         | Constraints |
| ------------ | ------------ | ----------- |
| id           | UUID         | PK          |
| name         | VARCHAR(150) | NOT NULL    |
| company_name | VARCHAR(200) | NULL        |
| phone        | VARCHAR(20)  | NULL        |
| email        | VARCHAR(255) | NULL        |
| address      | TEXT         | NULL        |
| gst_number   | VARCHAR(30)  | NULL        |
| created_at   | TIMESTAMP    | NOT NULL    |
| updated_at   | TIMESTAMP    | NOT NULL    |

---

# 6. categories

Product categories.

| Column      | Type         | Constraints  |
| ----------- | ------------ | ------------ |
| id          | UUID         | PK           |
| name        | VARCHAR(100) | UNIQUE       |
| description | TEXT         | NULL         |
| is_active   | BOOLEAN      | DEFAULT true |
| created_at  | TIMESTAMP    | NOT NULL     |

Example:

```text
Mobile
Laptop
Tablet
Accessories
Charger
Earphones
Smart Watch
Other
```

---

# 7. products

Main product master table.

| Column         | Type          | Constraints        |
| -------------- | ------------- | ------------------ |
| id             | UUID          | PK                 |
| category_id    | UUID          | FK → categories.id |
| name           | VARCHAR(200)  | NOT NULL           |
| brand          | VARCHAR(100)  | NULL               |
| model          | VARCHAR(150)  | NULL               |
| sku            | VARCHAR(100)  | UNIQUE             |
| barcode        | VARCHAR(100)  | UNIQUE, NULL       |
| purchase_price | DECIMAL(12,2) | NOT NULL           |
| selling_price  | DECIMAL(12,2) | NOT NULL           |
| tax_rate       | DECIMAL(5,2)  | DEFAULT 0          |
| reorder_level  | INTEGER       | DEFAULT 0          |
| is_serialized  | BOOLEAN       | DEFAULT false      |
| is_active      | BOOLEAN       | DEFAULT true       |
| created_at     | TIMESTAMP     | NOT NULL           |
| updated_at     | TIMESTAMP     | NOT NULL           |

### Important

`purchase_price` and `selling_price` represent the current/default price.

Historical purchase and sale prices must always be stored separately in:

```text
purchase_items
sale_items
```

This prevents historical invoices from changing when product prices change later.

---

# 8. Product Serial Numbers

For serialized products such as mobile phones and laptops.

## product_serials

| Column           | Type         | Constraints      |
| ---------------- | ------------ | ---------------- |
| id               | UUID         | PK               |
| product_id       | UUID         | FK → products.id |
| serial_number    | VARCHAR(150) | UNIQUE           |
| status           | VARCHAR(30)  | NOT NULL         |
| purchase_item_id | UUID         | FK               |
| sale_item_id     | UUID         | FK, NULL         |
| created_at       | TIMESTAMP    | NOT NULL         |

### Status

```text
IN_STOCK
SOLD
DAMAGED
RETURNED
```

Example:

```text
Product:
Samsung Galaxy S25

Serial:
SN123456789

Status:
SOLD
```

---

# 9. purchases

Purchase invoice/header.

| Column          | Type          | Constraints       |
| --------------- | ------------- | ----------------- |
| id              | UUID          | PK                |
| supplier_id     | UUID          | FK → suppliers.id |
| invoice_number  | VARCHAR(100)  | NOT NULL          |
| invoice_date    | DATE          | NOT NULL          |
| subtotal        | DECIMAL(12,2) | NOT NULL          |
| tax_amount      | DECIMAL(12,2) | DEFAULT 0         |
| discount_amount | DECIMAL(12,2) | DEFAULT 0         |
| total_amount    | DECIMAL(12,2) | NOT NULL          |
| payment_status  | VARCHAR(30)   | NOT NULL          |
| notes           | TEXT          | NULL              |
| created_by      | UUID          | FK → users.id     |
| created_at      | TIMESTAMP     | NOT NULL          |

---

# 10. purchase_items

Individual products in a purchase.

| Column          | Type          | Constraints       |
| --------------- | ------------- | ----------------- |
| id              | UUID          | PK                |
| purchase_id     | UUID          | FK → purchases.id |
| product_id      | UUID          | FK → products.id  |
| quantity        | INTEGER       | NOT NULL          |
| unit_price      | DECIMAL(12,2) | NOT NULL          |
| tax_rate        | DECIMAL(5,2)  | DEFAULT 0         |
| discount_amount | DECIMAL(12,2) | DEFAULT 0         |
| total_amount    | DECIMAL(12,2) | NOT NULL          |

### Relationship

```text
purchase
   │
   ├── purchase_item
   ├── purchase_item
   └── purchase_item
```

---

# 11. sales

Sales invoice/header.

| Column          | Type          | Constraints             |
| --------------- | ------------- | ----------------------- |
| id              | UUID          | PK                      |
| invoice_number  | VARCHAR(100)  | UNIQUE                  |
| customer_id     | UUID          | FK → customers.id, NULL |
| invoice_date    | DATE          | NOT NULL                |
| subtotal        | DECIMAL(12,2) | NOT NULL                |
| tax_amount      | DECIMAL(12,2) | DEFAULT 0               |
| discount_amount | DECIMAL(12,2) | DEFAULT 0               |
| total_amount    | DECIMAL(12,2) | NOT NULL                |
| payment_status  | VARCHAR(30)   | NOT NULL                |
| payment_method  | VARCHAR(30)   | NULL                    |
| notes           | TEXT          | NULL                    |
| created_by      | UUID          | FK → users.id           |
| created_at      | TIMESTAMP     | NOT NULL                |

---

# 12. sale_items

Products sold in an invoice.

| Column          | Type          | Constraints      |
| --------------- | ------------- | ---------------- |
| id              | UUID          | PK               |
| sale_id         | UUID          | FK → sales.id    |
| product_id      | UUID          | FK → products.id |
| quantity        | INTEGER       | NOT NULL         |
| unit_price      | DECIMAL(12,2) | NOT NULL         |
| cost_price      | DECIMAL(12,2) | NOT NULL         |
| tax_rate        | DECIMAL(5,2)  | DEFAULT 0        |
| discount_amount | DECIMAL(12,2) | DEFAULT 0        |
| total_amount    | DECIMAL(12,2) | NOT NULL         |

### Important

`cost_price` must be stored at the time of sale.

This allows us to calculate historical profit correctly.

```text
Profit =
Selling Price - Cost Price
```

Example:

```text
Purchase price = ₹20,000
Selling price  = ₹22,000

Profit = ₹2,000
```

---

# 13. Inventory Transactions

Inventory changes should be auditable.

## inventory_transactions

| Column           | Type        | Constraints      |
| ---------------- | ----------- | ---------------- |
| id               | UUID        | PK               |
| product_id       | UUID        | FK → products.id |
| transaction_type | VARCHAR(30) | NOT NULL         |
| quantity         | INTEGER     | NOT NULL         |
| reference_type   | VARCHAR(30) | NULL             |
| reference_id     | UUID        | NULL             |
| created_by       | UUID        | FK → users.id    |
| created_at       | TIMESTAMP   | NOT NULL         |

### Transaction Types

```text
PURCHASE
SALE
RETURN
ADJUSTMENT
DAMAGE
```

Example:

```text
Purchase:
+10

Sale:
-2

Damage:
-1

Current stock:
7
```

---

# 14. Inventory Calculation

For V1, inventory can be calculated from transactions.

```text
Current Stock
=
SUM(inventory_transactions.quantity)
```

Positive quantities:

```text
PURCHASE
RETURN
```

Negative quantities:

```text
SALE
DAMAGE
```

Manual adjustments can be either positive or negative.

---

# 15. Payments

For V1, payment information is stored against sales/purchases.

## payments

| Column           | Type          | Constraints             |
| ---------------- | ------------- | ----------------------- |
| id               | UUID          | PK                      |
| sale_id          | UUID          | FK → sales.id, NULL     |
| purchase_id      | UUID          | FK → purchases.id, NULL |
| amount           | DECIMAL(12,2) | NOT NULL                |
| payment_method   | VARCHAR(30)   | NOT NULL                |
| payment_date     | TIMESTAMP     | NOT NULL                |
| reference_number | VARCHAR(100)  | NULL                    |
| notes            | TEXT          | NULL                    |
| created_by       | UUID          | FK → users.id           |
| created_at       | TIMESTAMP     | NOT NULL                |

### Payment methods

```text
CASH
UPI
CARD
BANK_TRANSFER
CREDIT
OTHER
```

---

# 16. Warranty

For products that have warranty information.

## warranties

| Column              | Type         | Constraints                   |
| ------------------- | ------------ | ----------------------------- |
| id                  | UUID         | PK                            |
| sale_item_id        | UUID         | FK → sale_items.id            |
| serial_id           | UUID         | FK → product_serials.id, NULL |
| warranty_start_date | DATE         | NOT NULL                      |
| warranty_end_date   | DATE         | NOT NULL                      |
| warranty_provider   | VARCHAR(150) | NULL                          |
| warranty_number     | VARCHAR(100) | NULL                          |
| created_at          | TIMESTAMP    | NOT NULL                      |

---

# 17. Audit Logs

Important actions should be traceable.

## audit_logs

| Column      | Type         | Constraints   |
| ----------- | ------------ | ------------- |
| id          | UUID         | PK            |
| user_id     | UUID         | FK → users.id |
| action      | VARCHAR(100) | NOT NULL      |
| entity_type | VARCHAR(100) | NOT NULL      |
| entity_id   | UUID         | NULL          |
| old_data    | JSONB        | NULL          |
| new_data    | JSONB        | NULL          |
| created_at  | TIMESTAMP    | NOT NULL      |

Example:

```text
User:
Admin

Action:
UPDATE_PRODUCT

Entity:
Product

Entity ID:
abc-123
```

---

# 18. Relationships

```text
users
 ├── sales
 ├── purchases
 ├── payments
 ├── inventory_transactions
 └── audit_logs


categories
 └── products


products
 ├── purchase_items
 ├── sale_items
 ├── product_serials
 └── inventory_transactions


suppliers
 └── purchases


purchases
 └── purchase_items


customers
 └── sales


sales
 ├── sale_items
 └── payments


sale_items
 └── warranties
```

---

# 19. Database Constraints

The following constraints are required.

### Product

```text
sku UNIQUE
barcode UNIQUE when provided
```

### Customer

```text
phone indexed
```

### Serial Number

```text
serial_number UNIQUE
```

### Invoice

```text
sales.invoice_number UNIQUE
```

### Quantity

```text
quantity > 0
```

### Prices

```text
purchase_price >= 0
selling_price >= 0
```

### Tax

```text
tax_rate >= 0
tax_rate <= 100
```

---

# 20. Indexing Strategy

Important indexes:

```text
products(sku)
products(barcode)
products(name)
products(category_id)

customers(phone)
customers(name)

suppliers(phone)
suppliers(name)

sales(invoice_number)
sales(customer_id)
sales(invoice_date)

purchases(invoice_number)
purchases(supplier_id)
purchases(invoice_date)

product_serials(serial_number)
product_serials(product_id)

inventory_transactions(product_id)
inventory_transactions(created_at)

payments(sale_id)
payments(purchase_id)
```

---

# 21. Transaction Safety

Sales and purchases must use database transactions.

### Sale transaction

```text
BEGIN

1. Validate customer
2. Validate products
3. Check stock
4. Create sale
5. Create sale_items
6. Create inventory_transactions
7. Update serial numbers if applicable
8. Create payment
9. Commit

If any step fails:
ROLLBACK
```

The same principle applies to purchases.

This prevents situations such as:

```text
Invoice created
BUT
Stock not reduced
```

---

# 22. Soft Delete

Products, customers and suppliers should generally use:

```text
is_active
```

instead of permanently deleting records.

Example:

```text
is_active = false
```

Historical sales and invoices must remain available.

---

# 23. Monetary Values

All financial values will use:

```text
DECIMAL(12,2)
```

Do not use floating-point types for money.

Example:

```text
₹10,500.50
```

---

# 24. Timestamps

All tables should use:

```text
created_at
updated_at
```

Where applicable.

Backend will store timestamps consistently, preferably in:

```text
UTC
```

Frontend can display local Indian time:

```text
IST (Asia/Kolkata)
```

---

# 25. V1 Scope

### Included

```text
✓ Users
✓ Customers
✓ Suppliers
✓ Categories
✓ Products
✓ Product serial numbers
✓ Purchases
✓ Sales
✓ Inventory
✓ Payments
✓ Warranty
✓ Audit logs
✓ Profit calculation
✓ Dashboard reporting
```

### Not required for V1

```text
✗ Multi-store inventory
✗ Multi-warehouse
✗ Complex accounting
✗ GST filing integration
✗ Marketplace integration
✗ Advanced procurement workflow
✗ MongoDB
✗ Distributed database
```

These can be added in future versions.

---

# 26. Recommended PostgreSQL Schema

```text
users
customers
suppliers
categories
products
product_serials

purchases
purchase_items

sales
sale_items

inventory_transactions
payments
warranties

audit_logs
```

---

# 27. Database Design Principle

The most important principle for Matsagar V1:

```text
Sales and purchases are immutable historical records.

Current product price may change.

Historical invoice price must NEVER change.
```

Therefore:

```text
products.selling_price
        ↓
Default/current price

sale_items.unit_price
        ↓
Actual historical selling price
```

and:

```text
products.purchase_price
        ↓
Current/default cost

sale_items.cost_price
        ↓
Actual cost used for profit calculation
```

This design allows reliable:

```text
Sales Reports
Purchase Reports
Inventory Reports
Profit Reports
Customer History
Supplier History
Warranty Tracking
Dashboard Analytics
```

---

# 28. Future AI Integration

The database is designed so that future AI agents can consume structured business data.

Example:

```text
AI Sales Agent
      ↓
PostgreSQL
      ↓
Sales + Products + Inventory
      ↓
Business Insights
```

Possible future queries:

```text
"Which products are low in stock?"

"Which product generated the highest profit?"

"What were this month's total sales?"

"Which customers purchased the most?"

"Which products should be reordered?"

"What is today's profit?"
```

AI agents should access the database through **controlled backend APIs/services**, not direct unrestricted database access.
