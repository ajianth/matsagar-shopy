# Matsagar V1 — API Contract

## 1. API Overview

Matsagar V1 backend will expose REST APIs.

```text
Base URL

/api/v1
```

Example:

```text
GET /api/v1/products
```

Backend stack:

```text
Node.js
Express.js
TypeScript
PostgreSQL
JWT Authentication
```

---

# 2. Standard Response Format

## Success

```json
{
  "success": true,
  "data": {},
  "message": "Operation successful"
}
```

## Error

```json
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "Product not found"
  }
}
```

---

# 3. Authentication

All protected APIs require:

```http
Authorization: Bearer <JWT_TOKEN>
```

---

## 3.1 Register

```http
POST /api/v1/auth/register
```

### Request

```json
{
  "name": "Admin User",
  "email": "admin@matsagar.com",
  "password": "StrongPassword123",
  "role": "ADMIN"
}
```

### Response

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Admin User",
    "email": "admin@matsagar.com",
    "role": "ADMIN"
  },
  "message": "User registered successfully"
}
```

---

# 4. Login

```http
POST /api/v1/auth/login
```

### Request

```json
{
  "email": "admin@matsagar.com",
  "password": "StrongPassword123"
}
```

### Response

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "name": "Admin User",
      "email": "admin@matsagar.com",
      "role": "ADMIN"
    },
    "accessToken": "jwt-token"
  },
  "message": "Login successful"
}
```

---

# 5. Current User

```http
GET /api/v1/auth/me
```

### Response

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Admin User",
    "email": "admin@matsagar.com",
    "role": "ADMIN"
  }
}
```

---

# 6. Categories

## Get Categories

```http
GET /api/v1/categories
```

### Response

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "Mobile",
      "description": "Mobile phones"
    }
  ]
}
```

---

## Create Category

```http
POST /api/v1/categories
```

### Request

```json
{
  "name": "Mobile",
  "description": "Mobile phones"
}
```

---

## Update Category

```http
PUT /api/v1/categories/:id
```

### Request

```json
{
  "name": "Smartphones",
  "description": "Smartphones and mobile devices"
}
```

---

## Delete/Deactivate Category

```http
DELETE /api/v1/categories/:id
```

For V1 this should preferably deactivate the category instead of permanently deleting it.

---

# 7. Products

## Get Products

```http
GET /api/v1/products
```

### Query Parameters

```text
?page=1
&limit=20
&search=samsung
&categoryId=uuid
&isActive=true
```

Example:

```http
GET /api/v1/products?page=1&limit=20&search=samsung
```

### Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "name": "Samsung Galaxy S25",
        "brand": "Samsung",
        "model": "S25",
        "sku": "SAM-S25-256",
        "barcode": "8901234567890",
        "purchasePrice": 65000,
        "sellingPrice": 72000,
        "taxRate": 18,
        "reorderLevel": 5,
        "isSerialized": true,
        "category": {
          "id": "uuid",
          "name": "Mobile"
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 1,
      "totalPages": 1
    }
  }
}
```

---

# 8. Get Product

```http
GET /api/v1/products/:id
```

Returns complete product information.

---

# 9. Create Product

```http
POST /api/v1/products
```

### Request

```json
{
  "categoryId": "uuid",
  "name": "Samsung Galaxy S25",
  "brand": "Samsung",
  "model": "S25",
  "sku": "SAM-S25-256",
  "barcode": "8901234567890",
  "purchasePrice": 65000,
  "sellingPrice": 72000,
  "taxRate": 18,
  "reorderLevel": 5,
  "isSerialized": true
}
```

---

# 10. Update Product

```http
PUT /api/v1/products/:id
```

### Request

```json
{
  "sellingPrice": 71000,
  "reorderLevel": 10
}
```

---

# 11. Inventory

## Get Inventory

```http
GET /api/v1/inventory
```

### Query Parameters

```text
?page=1
&limit=20
&search=samsung
&lowStock=true
```

### Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "productId": "uuid",
        "productName": "Samsung Galaxy S25",
        "sku": "SAM-S25-256",
        "stock": 8,
        "reorderLevel": 5,
        "isLowStock": false
      }
    ]
  }
}
```

---

# 12. Product Stock

```http
GET /api/v1/inventory/products/:productId
```

Returns:

```json
{
  "success": true,
  "data": {
    "productId": "uuid",
    "stock": 8,
    "transactions": []
  }
}
```

---

# 13. Inventory Adjustment

```http
POST /api/v1/inventory/adjustments
```

### Request

```json
{
  "productId": "uuid",
  "quantity": -1,
  "reason": "DAMAGED"
}
```

### Response

```json
{
  "success": true,
  "data": {
    "transactionId": "uuid",
    "productId": "uuid",
    "quantity": -1
  },
  "message": "Inventory adjusted successfully"
}
```

---

# 14. Product Serial Numbers

## Get Serials

```http
GET /api/v1/products/:productId/serials
```

### Response

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "serialNumber": "SN123456",
      "status": "IN_STOCK"
    }
  ]
}
```

---

# 15. Customers

## Get Customers

```http
GET /api/v1/customers
```

### Query

```text
?page=1
&limit=20
&search=Ajinath
&phone=9876543210
```

---

## Get Customer

```http
GET /api/v1/customers/:id
```

---

## Create Customer

```http
POST /api/v1/customers
```

### Request

```json
{
  "name": "Rahul Patil",
  "phone": "9876543210",
  "email": "rahul@example.com",
  "address": "Pune",
  "city": "Pune",
  "state": "Maharashtra",
  "pincode": "411001"
}
```

---

## Update Customer

```http
PUT /api/v1/customers/:id
```

---

## Deactivate Customer

```http
DELETE /api/v1/customers/:id
```

---

# 16. Suppliers

## Get Suppliers

```http
GET /api/v1/suppliers
```

---

## Get Supplier

```http
GET /api/v1/suppliers/:id
```

---

## Create Supplier

```http
POST /api/v1/suppliers
```

### Request

```json
{
  "name": "ABC Electronics",
  "companyName": "ABC Electronics Pvt Ltd",
  "phone": "9876543210",
  "email": "supplier@example.com",
  "gstNumber": "27ABCDE1234F1Z5",
  "address": "Pune"
}
```

---

## Update Supplier

```http
PUT /api/v1/suppliers/:id
```

---

# 17. Purchases

## Create Purchase

```http
POST /api/v1/purchases
```

### Request

```json
{
  "supplierId": "uuid",
  "invoiceNumber": "PUR-2026-001",
  "invoiceDate": "2026-08-29",
  "items": [
    {
      "productId": "uuid",
      "quantity": 10,
      "unitPrice": 65000,
      "taxRate": 18,
      "discountAmount": 0
    }
  ],
  "paymentMethod": "BANK_TRANSFER"
}
```

### Backend Responsibilities

The backend must:

```text
1. Validate supplier
2. Validate products
3. Calculate totals
4. Create purchase
5. Create purchase_items
6. Create inventory transactions
7. Create serial numbers when required
8. Create payment
9. Commit database transaction
```

---

# 18. Get Purchases

```http
GET /api/v1/purchases
```

### Query

```text
?page=1
&limit=20
&supplierId=uuid
&fromDate=2026-08-01
&toDate=2026-08-29
```

---

# 19. Get Purchase

```http
GET /api/v1/purchases/:id
```

Returns purchase header, items, supplier and payment information.

---

# 20. Sales

## Create Sale

```http
POST /api/v1/sales
```

### Request

```json
{
  "customerId": "uuid",
  "items": [
    {
      "productId": "uuid",
      "quantity": 1,
      "unitPrice": 72000,
      "serialNumber": "SN123456"
    }
  ],
  "discountAmount": 0,
  "payment": {
    "amount": 72000,
    "method": "UPI"
  }
}
```

---

# 21. Sale Processing Rules

Sale creation must happen inside a PostgreSQL transaction.

```text
BEGIN

Validate customer
       ↓
Validate product
       ↓
Check stock
       ↓
Validate serial number
       ↓
Calculate totals
       ↓
Create sale
       ↓
Create sale_items
       ↓
Create inventory transaction
       ↓
Mark serial as SOLD
       ↓
Create payment
       ↓
COMMIT
```

If any operation fails:

```text
ROLLBACK
```

No partial sale should remain in the database.

---

# 22. Get Sales

```http
GET /api/v1/sales
```

### Query

```text
?page=1
&limit=20
&customerId=uuid
&fromDate=2026-08-01
&toDate=2026-08-29
```

---

# 23. Get Sale

```http
GET /api/v1/sales/:id
```

Returns:

```text
Invoice
Customer
Items
Products
Serial numbers
Payment
Profit
Warranty
```

---

# 24. Payments

## Create Payment

Normally payment will be created as part of sale/purchase creation.

For additional payments:

```http
POST /api/v1/payments
```

### Request

```json
{
  "saleId": "uuid",
  "amount": 20000,
  "paymentMethod": "CASH",
  "referenceNumber": null
}
```

---

# 25. Warranty

## Create Warranty

```http
POST /api/v1/warranties
```

### Request

```json
{
  "saleItemId": "uuid",
  "serialId": "uuid",
  "warrantyStartDate": "2026-08-29",
  "warrantyEndDate": "2027-08-29",
  "warrantyProvider": "Samsung",
  "warrantyNumber": "WAR-12345"
}
```

---

## Check Warranty

```http
GET /api/v1/warranties/:serialNumber
```

Returns warranty status.

Example:

```json
{
  "success": true,
  "data": {
    "serialNumber": "SN123456",
    "status": "ACTIVE",
    "warrantyStartDate": "2026-08-29",
    "warrantyEndDate": "2027-08-29",
    "provider": "Samsung"
  }
}
```

---

# 26. Dashboard

## Dashboard Summary

```http
GET /api/v1/dashboard/summary
```

### Query

```text
?fromDate=2026-08-01
&toDate=2026-08-29
```

### Response

```json
{
  "success": true,
  "data": {
    "totalSales": 1250000,
    "totalPurchases": 950000,
    "totalProfit": 300000,
    "totalProducts": 450,
    "lowStockProducts": 12,
    "totalCustomers": 320
  }
}
```

---

# 27. Reports

## Sales Report

```http
GET /api/v1/reports/sales
```

Query:

```text
?fromDate=2026-08-01
&toDate=2026-08-29
```

---

## Purchase Report

```http
GET /api/v1/reports/purchases
```

---

## Profit Report

```http
GET /api/v1/reports/profit
```

---

## Inventory Report

```http
GET /api/v1/reports/inventory
```

---

# 28. Pagination

All collection APIs should support:

```text
page
limit
```

Example:

```http
GET /api/v1/products?page=2&limit=20
```

Default:

```text
page = 1
limit = 20
```

Maximum:

```text
limit = 100
```

---

# 29. Filtering

Supported filtering should be implemented using query parameters.

Example:

```http
GET /api/v1/products?categoryId=uuid&search=samsung
```

Date filtering:

```http
GET /api/v1/sales?fromDate=2026-08-01&toDate=2026-08-29
```

---

# 30. HTTP Status Codes

Use standard HTTP status codes.

```text
200 OK
201 Created
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
409 Conflict
422 Unprocessable Entity
500 Internal Server Error
```

---

# 31. Common Error Codes

```text
VALIDATION_ERROR
UNAUTHORIZED
FORBIDDEN
RESOURCE_NOT_FOUND
PRODUCT_NOT_FOUND
CUSTOMER_NOT_FOUND
SUPPLIER_NOT_FOUND
INSUFFICIENT_STOCK
DUPLICATE_SKU
DUPLICATE_BARCODE
DUPLICATE_SERIAL_NUMBER
DUPLICATE_INVOICE_NUMBER
INVALID_PAYMENT
DATABASE_ERROR
INTERNAL_SERVER_ERROR
```

---

# 32. Validation

Backend validation is mandatory.

Examples:

```text
Product name → required
SKU → required + unique
Selling price → >= 0
Purchase price → >= 0
Quantity → > 0
Tax rate → 0–100
Customer phone → valid format
Email → valid email format
```

Frontend validation improves UX but **must not replace backend validation**.

---

# 33. Authentication & Authorization

Role-based access:

```text
ADMIN
MANAGER
STAFF
```

Example:

| API                  | ADMIN | MANAGER |   STAFF |
| -------------------- | ----: | ------: | ------: |
| Products             |     ✓ |       ✓ |       ✓ |
| Purchases            |     ✓ |       ✓ |       ✓ |
| Sales                |     ✓ |       ✓ |       ✓ |
| Inventory Adjustment |     ✓ |       ✓ |       ✗ |
| Reports              |     ✓ |       ✓ | Limited |
| Users                |     ✓ |       ✗ |       ✗ |
| Audit Logs           |     ✓ |       ✗ |       ✗ |

Authorization must be enforced on the backend.

---

# 34. API Security

The API must implement:

```text
JWT authentication
Password hashing
Role-based authorization
Request validation
Rate limiting
CORS configuration
Secure HTTP headers
Environment-based secrets
SQL injection protection
```

Passwords must never be stored as plain text.

---

# 35. API Versioning

All V1 APIs use:

```text
/api/v1
```

Future versions:

```text
/api/v2
```

Existing V1 APIs should not be silently broken.

---

# 36. AI Agent Access

AI agents must **not receive unrestricted PostgreSQL access**.

Architecture:

```text
AI Agent
   ↓
AI Service
   ↓
Controlled Backend APIs
   ↓
Business Services
   ↓
PostgreSQL
```

Example:

```text
AI:
"Which products are low in stock?"

        ↓

GET /api/v1/inventory?lowStock=true

        ↓

AI summarizes result
```

This keeps business rules and database security inside the backend.

---

# 37. API Module Structure

Backend modules should roughly follow:

```text
src/
├── modules/
│   ├── auth/
│   ├── users/
│   ├── customers/
│   ├── suppliers/
│   ├── categories/
│   ├── products/
│   ├── inventory/
│   ├── purchases/
│   ├── sales/
│   ├── payments/
│   ├── warranties/
│   ├── dashboard/
│   └── reports/
│
├── middleware/
├── database/
├── shared/
└── app.ts
```

---

# 38. API Design Principle

The API layer should remain thin.

```text
Controller
    ↓
Service
    ↓
Repository / Database
```

Example:

```text
POST /sales
      ↓
SalesController
      ↓
SalesService
      ↓
PostgreSQL
```

Business logic must primarily live in services, not controllers.

---

# 39. V1 API Priority

Implementation order:

```text
1. Auth
2. Categories
3. Products
4. Customers
5. Suppliers
6. Inventory
7. Purchases
8. Sales
9. Payments
10. Warranty
11. Dashboard
12. Reports
```

This order allows the system to be developed incrementally.

---

# 40. Contract Stability

Once an API is implemented and consumed by the frontend:

```text
Request structure
Response structure
Error structure
HTTP method
Endpoint
```

should not be changed casually.

Breaking changes require a new API version or documented migration.
