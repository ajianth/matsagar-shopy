# Matsagar V1 — System Architecture

## 1. Architecture Overview

Matsagar V1 will follow a modular full-stack architecture.

```text
┌─────────────────────────────────────────────┐
│                  FRONTEND                   │
│                                             │
│ React + TypeScript                          │
│ UI + State + API Client                     │
└──────────────────────┬──────────────────────┘
                       │ HTTPS / REST
                       ▼
┌─────────────────────────────────────────────┐
│                  BACKEND                    │
│                                             │
│ Node.js + Express + TypeScript              │
│                                             │
│ Controller → Service → Repository           │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│                PostgreSQL                   │
│                                             │
│ Users / Products / Inventory / Sales        │
│ Purchases / Customers / Reports             │
└─────────────────────────────────────────────┘
                       ▲
                       │
                 Controlled APIs
                       │
┌──────────────────────┴──────────────────────┐
│                 AI LAYER                    │
│                                             │
│ LLM + AI Agents + Tools                     │
│ Business insights / automation              │
└─────────────────────────────────────────────┘
```

---

# 2. Architecture Principles

The system should follow these principles:

```text
1. Modular
2. Scalable
3. Secure
4. Testable
5. Maintainable
6. API-first
7. Database integrity
8. AI-ready
```

Business logic must not be tightly coupled to React components or Express controllers.

---

# 3. Technology Stack

## Frontend

```text
React
TypeScript
Vite
React Router
TanStack Query
React Hook Form
Zod
```

Purpose:

```text
React
    ↓
UI

TanStack Query
    ↓
Server state

React Hook Form + Zod
    ↓
Form handling + validation
```

---

# 4. Backend

```text
Node.js
Express.js
TypeScript
```

Responsibilities:

```text
Authentication
Authorization
Business logic
Validation
Inventory processing
Sales processing
Purchase processing
Reporting
AI integration
```

---

# 5. Database

Primary database:

```text
PostgreSQL
```

The database is the source of truth for:

```text
Users
Customers
Suppliers
Products
Inventory
Purchases
Sales
Payments
Warranty
Audit Logs
```

---

# 6. Frontend Architecture

Frontend follows feature-based organization.

```text
src/
├── app/
├── components/
├── features/
│   ├── auth/
│   ├── dashboard/
│   ├── products/
│   ├── inventory/
│   ├── customers/
│   ├── suppliers/
│   ├── purchases/
│   ├── sales/
│   ├── reports/
│   └── warranty/
│
├── pages/
├── services/
├── hooks/
├── types/
├── utils/
└── main.tsx
```

---

# 7. Frontend Request Flow

Example: Create Sale

```text
User
 ↓
Sales Page
 ↓
Sales Form
 ↓
React Query Mutation
 ↓
API Client
 ↓
POST /api/v1/sales
 ↓
Backend
```

The frontend should never directly access PostgreSQL.

---

# 8. Backend Architecture

Backend follows:

```text
Route
  ↓
Middleware
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
PostgreSQL
```

Example:

```text
POST /api/v1/sales
        ↓
sales.routes.ts
        ↓
authMiddleware
        ↓
salesController.create()
        ↓
salesService.createSale()
        ↓
salesRepository
        ↓
PostgreSQL
```

---

# 9. Backend Folder Structure

```text
src/
├── config/
│
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── client.ts
│
├── middleware/
│   ├── auth.ts
│   ├── errorHandler.ts
│   ├── validation.ts
│   └── rateLimiter.ts
│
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
├── ai/
│   ├── agents/
│   ├── tools/
│   └── services/
│
├── shared/
│   ├── errors/
│   ├── types/
│   ├── constants/
│   └── utils/
│
├── routes/
│
├── app.ts
└── server.ts
```

---

# 10. Module Structure

Each business module should follow a consistent structure.

Example:

```text
sales/
├── sales.routes.ts
├── sales.controller.ts
├── sales.service.ts
├── sales.repository.ts
├── sales.schema.ts
├── sales.types.ts
└── sales.test.ts
```

This makes modules independently maintainable.

---

# 11. Controller Responsibility

Controllers should handle:

```text
Request
Response
HTTP status
Input extraction
Calling services
```

Controllers should NOT contain complex business logic.

Bad:

```text
Controller
 ├── calculate stock
 ├── calculate profit
 ├── update inventory
 ├── create invoice
 └── process payment
```

Good:

```text
Controller
      ↓
SalesService
      ↓
Business logic
```

---

# 12. Service Layer

The service layer contains business rules.

Example:

```text
SalesService.createSale()
```

Responsibilities:

```text
Validate products
Check stock
Calculate totals
Calculate profit
Create sale
Create sale items
Update inventory
Update serial number
Create payment
```

All operations should execute inside a database transaction where required.

---

# 13. Repository Layer

Repositories handle database access.

Example:

```text
ProductRepository
CustomerRepository
SalesRepository
InventoryRepository
PurchaseRepository
```

Repositories should not contain HTTP-specific logic.

---

# 14. Authentication Architecture

Authentication flow:

```text
Login
 ↓
Validate email/password
 ↓
Verify password hash
 ↓
Generate JWT
 ↓
Return access token
```

Protected request:

```text
Frontend
 ↓
Authorization: Bearer TOKEN
 ↓
Auth Middleware
 ↓
Verify JWT
 ↓
Attach user to request
 ↓
Controller
```

---

# 15. Authorization

Authentication answers:

```text
"Who are you?"
```

Authorization answers:

```text
"What are you allowed to do?"
```

Roles:

```text
ADMIN
MANAGER
STAFF
```

Example:

```text
ADMIN
 ├── Users
 ├── Products
 ├── Sales
 ├── Purchases
 ├── Inventory
 └── Reports

MANAGER
 ├── Products
 ├── Sales
 ├── Purchases
 ├── Inventory
 └── Reports

STAFF
 ├── Products
 ├── Sales
 └── Customers
```

Backend must enforce permissions.

---

# 16. Inventory Architecture

Inventory is transaction-based.

```text
Purchase
   ↓
+ Stock

Sale
   ↓
- Stock

Return
   ↓
+ Stock

Damage
   ↓
- Stock

Adjustment
   ↓
+/- Stock
```

Example:

```text
Opening stock = 10

Purchase = +5
Sale = -3
Damage = -1

Current stock = 11
```

---

# 17. Sales Architecture

Sales are processed atomically.

```text
Frontend
   ↓
POST /sales
   ↓
SalesController
   ↓
SalesService
   ↓
BEGIN TRANSACTION
   ↓
Validate stock
   ↓
Create sale
   ↓
Create sale items
   ↓
Update inventory
   ↓
Update serial numbers
   ↓
Create payment
   ↓
COMMIT
```

If any operation fails:

```text
ROLLBACK
```

---

# 18. Purchase Architecture

```text
Frontend
   ↓
POST /purchases
   ↓
PurchaseController
   ↓
PurchaseService
   ↓
BEGIN TRANSACTION
   ↓
Create purchase
   ↓
Create purchase items
   ↓
Increase inventory
   ↓
Create serial numbers
   ↓
Create payment
   ↓
COMMIT
```

---

# 19. Reporting Architecture

Reports should be generated from PostgreSQL data.

```text
Sales
Purchases
Inventory
Payments
        ↓
Reporting Service
        ↓
SQL Queries
        ↓
Aggregated Results
        ↓
Dashboard / Reports
```

Examples:

```text
Total Sales
Total Purchases
Gross Profit
Low Stock
Top Products
Top Customers
Daily Sales
Monthly Sales
```

---

# 20. Dashboard Architecture

Dashboard request:

```text
GET /api/v1/dashboard/summary
```

Flow:

```text
React Dashboard
       ↓
API Client
       ↓
Dashboard Controller
       ↓
Dashboard Service
       ↓
PostgreSQL
       ↓
Aggregated metrics
       ↓
React charts/cards
```

---

# 21. AI Architecture

AI is an additional layer, not the source of truth.

```text
                 ┌───────────────┐
                 │   React UI    │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Node Backend  │
                 └───────┬───────┘
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
      Business APIs             AI Service
             │                       │
             ▼                       ▼
        PostgreSQL              LLM / Agent
```

AI should access business information through controlled tools.

---

# 22. AI Agent Tools

Future tools may include:

```text
get_sales_summary()
get_inventory()
get_low_stock_products()
get_product_details()
get_customer_history()
get_top_products()
get_profit_report()
```

Example:

```text
User:
"Which products are low in stock?"

        ↓

AI Agent

        ↓

get_low_stock_products()

        ↓

Backend

        ↓

PostgreSQL

        ↓

Result

        ↓

AI Response
```

---

# 23. AI Safety Boundary

AI must not directly execute arbitrary SQL.

Bad:

```text
LLM
 ↓
Raw PostgreSQL
```

Good:

```text
LLM
 ↓
Approved Tool
 ↓
Backend Service
 ↓
Repository
 ↓
PostgreSQL
```

For write operations, additional authorization and confirmation should be required.

---

# 24. API Client

Frontend should use a centralized API client.

Example:

```text
src/services/apiClient.ts
```

Responsibilities:

```text
Base URL
Authorization
Headers
JSON parsing
Error handling
Request timeout
```

Feature-specific services:

```text
productApi.ts
salesApi.ts
purchaseApi.ts
customerApi.ts
inventoryApi.ts
```

---

# 25. State Management

Use server-state management for API data.

Recommended:

```text
TanStack Query
```

Example:

```text
Products
Customers
Inventory
Sales
Purchases
Dashboard
```

Local UI state should remain inside React where possible.

Avoid putting all API data into one global state store.

---

# 26. Validation

Validation should happen at multiple levels.

```text
React Form
    ↓
Client validation

Backend
    ↓
Request validation

Service
    ↓
Business validation

PostgreSQL
    ↓
Database constraints
```

Backend validation is mandatory.

---

# 27. Error Handling

Backend should have centralized error handling.

```text
Request
 ↓
Controller
 ↓
Service
 ↓
Error
 ↓
Global Error Handler
 ↓
Standard API Error
 ↓
Frontend
```

Example:

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Insufficient stock for Samsung Galaxy S25"
  }
}
```

---

# 28. Security Architecture

Required security controls:

```text
JWT authentication
Password hashing
RBAC
Input validation
SQL injection protection
CORS
Rate limiting
Secure headers
Environment variables
Audit logging
```

Secrets must never be committed to Git.

---

# 29. Environment Configuration

Environment-specific configuration:

```text
.env
.env.development
.env.test
.env.production
```

Example:

```text
DATABASE_URL=
JWT_SECRET=
OPENAI_API_KEY=
PORT=
FRONTEND_URL=
```

`.env` must be included in `.gitignore`.

---

# 30. Logging

Backend should use structured logging.

Log:

```text
Request
Response status
Errors
Important business operations
Authentication failures
Database errors
AI tool calls
```

Do NOT log:

```text
Passwords
JWT secrets
API keys
Sensitive customer information
```

---

# 31. Testing Architecture

Testing layers:

```text
Unit Tests
    ↓
Service/business logic

Integration Tests
    ↓
API + Database

E2E Tests
    ↓
Frontend → Backend
```

Priority tests:

```text
Authentication
Product creation
Purchase creation
Inventory update
Sale creation
Stock validation
Profit calculation
Payment
Authorization
```

---

# 32. Deployment Architecture

Initial deployment:

```text
                 Internet
                    │
                    ▼
             ┌─────────────┐
             │   Frontend  │
             │ React/Vite  │
             └──────┬──────┘
                    │ HTTPS
                    ▼
             ┌─────────────┐
             │   Backend   │
             │ Node/Express│
             └──────┬──────┘
                    │
                    ▼
             ┌─────────────┐
             │ PostgreSQL  │
             └─────────────┘
```

AI service can be deployed with the backend initially.

---

# 33. CI/CD

Git workflow:

```text
Developer
   ↓
Feature Branch
   ↓
Pull Request
   ↓
Tests
   ↓
Build
   ↓
Review
   ↓
Merge
   ↓
Deploy
```

CI should run:

```text
Lint
TypeScript check
Unit tests
Integration tests
Production build
```

---

# 34. Git Branch Strategy

Recommended:

```text
main
develop
feature/*
fix/*
```

Example:

```text
feature/product-management
feature/sales-module
feature/ai-agent
fix/inventory-calculation
```

Production deployments should originate from stable branches.

---

# 35. Scalability Strategy

V1 should start as a modular monolith.

```text
React
   ↓
Node.js Modular Monolith
   ↓
PostgreSQL
```

Do NOT start with microservices.

Future scaling can split modules if required:

```text
Auth Service
Sales Service
Inventory Service
AI Service
Reporting Service
```

Only introduce microservices when there is a real operational need.

---

# 36. Performance Strategy

Initial optimization:

```text
Database indexes
Pagination
Efficient SQL queries
API response limits
TanStack Query caching
Lazy loading
Code splitting
```

Avoid premature optimization.

---

# 37. Observability

Future production observability should include:

```text
Application logs
Error tracking
API latency
Database performance
Server health
AI usage
```

Health endpoint:

```http
GET /api/v1/health
```

Response:

```json
{
  "success": true,
  "data": {
    "status": "healthy"
  }
}
```

---

# 38. Architecture Decision Records

Important architectural decisions should be documented.

Examples:

```text
ADR-001 PostgreSQL as primary database
ADR-002 Modular monolith for V1
ADR-003 REST API
ADR-004 JWT authentication
ADR-005 AI through controlled tools
```

---

# 39. Final V1 Architecture

```text
                    ┌──────────────────┐
                    │    React TS      │
                    │   Web Frontend   │
                    └────────┬─────────┘
                             │
                           HTTPS
                             │
                             ▼
                    ┌──────────────────┐
                    │   Node + Express │
                    │    REST API      │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
         Auth Module    Business Modules   AI Layer
              │              │              │
              │       ┌──────┴──────┐       │
              │       │             │       │
              │    Services     Repositories│
              │       │             │       │
              │       └──────┬──────┘       │
              │              │              │
              └──────────────┼──────────────┘
                             ▼
                    ┌──────────────────┐
                    │   PostgreSQL     │
                    │  Source of Truth │
                    └──────────────────┘
```

---

# 40. Architecture Goal

Matsagar V1 should be:

```text
Simple enough to build quickly
+
Structured enough to maintain
+
Secure enough for production
+
Modular enough to scale
+
AI-ready for future automation
```

The architecture intentionally starts as a **modular monolith**, not microservices.

This keeps development and deployment simple while preserving clear boundaries for future scaling.
