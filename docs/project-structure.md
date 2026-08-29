# Matsagar V1 — Project Structure

## 1. Project Goal

Matsagar V1 is a **production-ready full-stack inventory and billing application** for a mobile/electronics shop.

The project uses a **monorepo** so frontend, backend, shared types and documentation stay in one repository.

---

# 2. Root Project Structure

```text
matsagar-shopy/
│
├── apps/
│   ├── web/                 # React + TypeScript (Frontend)
│   └── api/                 # Node + Express (Backend)
│
├── packages/
│   └── shared/              # Shared Types & Validation Schemas
│
├── docs/                    # Architecture & Requirements
│
├── docker/                  # Docker configuration (Future)
│
├── .github/
│   └── workflows/           # CI/CD Pipelines
│
├── .gitignore
├── package.json
├── pnpm-workspace.yaml
├── README.md
└── tsconfig.base.json
```

---

# 3. Frontend Structure (React)

```text
apps/web/src/
│
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
│
├── assets/
│
├── components/
│   ├── common/
│   ├── layout/
│   ├── forms/
│   └── ui/
│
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
├── hooks/
├── services/
├── types/
├── utils/
├── constants/
├── styles/
└── main.tsx
```

---

# 4. Backend Structure (Node)

```text
apps/api/src/
│
├── config/
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── client.ts
│
├── middleware/
├── routes/
├── modules/
│   ├── auth/
│   ├── users/
│   ├── categories/
│   ├── products/
│   ├── inventory/
│   ├── customers/
│   ├── suppliers/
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
│   ├── constants/
│   ├── utils/
│   └── types/
│
├── app.ts
└── server.ts
```

---

# 5. Module Structure

Each backend module follows the same pattern.

```text
products/
│
├── products.routes.ts
├── products.controller.ts
├── products.service.ts
├── products.repository.ts
├── products.schema.ts
├── products.types.ts
└── products.test.ts
```

This keeps modules independent and easy to test.

---

# 6. Shared Package

Reusable code lives in one place.

```text
packages/shared/src/
│
├── types/
│   ├── product.ts
│   ├── customer.ts
│   ├── sales.ts
│   └── inventory.ts
│
├── schemas/
│   ├── product.schema.ts
│   ├── customer.schema.ts
│   └── sale.schema.ts
│
├── constants/
└── index.ts
```

Frontend and backend both import from this package.

---

# 7. Documentation Folder

```text
docs/
│
├── requirements.md
├── database-design.md
├── api-contract.md
├── architecture.md
├── project-structure.md
├── coding-guidelines.md
├── deployment.md
└── roadmap.md
```

---

# 8. Environment Files

Backend:

```text
apps/api/

.env.example
.env.development
.env.production
```

Frontend:

```text
apps/web/

.env.example
.env.development
.env.production
```

Never commit real secrets.

---

# 9. Database Folder

```text
database/
│
├── migrations/
│   ├── create_users.sql
│   ├── create_products.sql
│   ├── create_sales.sql
│   └── create_inventory.sql
│
├── seeds/
│   ├── categories.seed.ts
│   ├── admin.seed.ts
│   └── suppliers.seed.ts
│
└── client.ts
```

---

# 10. API Layer

```text
Frontend
    ↓
services/productApi.ts
    ↓
HTTP Request
    ↓
Backend Route
    ↓
Controller
    ↓
Service
    ↓
Repository
    ↓
PostgreSQL
```

---

# 11. Frontend Services

```text
services/
│
├── apiClient.ts
├── authApi.ts
├── productApi.ts
├── inventoryApi.ts
├── customerApi.ts
├── supplierApi.ts
├── purchaseApi.ts
├── salesApi.ts
├── reportApi.ts
└── dashboardApi.ts
```

Each file manages one module's API calls.

---

# 12. Custom Hooks

```text
hooks/
│
├── useProducts.ts
├── useInventory.ts
├── useCustomers.ts
├── useSuppliers.ts
├── useSales.ts
└── useDashboard.ts
```

Built using TanStack Query.

---

# 13. React Pages

```text
pages/
│
├── LoginPage.tsx
├── DashboardPage.tsx
├── ProductsPage.tsx
├── ProductDetailsPage.tsx
├── CustomersPage.tsx
├── SuppliersPage.tsx
├── PurchasesPage.tsx
├── SalesPage.tsx
├── ReportsPage.tsx
└── WarrantyPage.tsx
```

---

# 14. Reusable Components

```text
components/common/

Button
Input
Select
Table
Modal
Loader
Pagination
SearchBar
ConfirmDialog
```

---

# 15. Layout Components

```text
components/layout/

Sidebar
TopNavbar
PageHeader
Breadcrumb
ContentLayout
```

---

# 16. AI Folder

Future AI implementation.

```text
ai/
│
├── agents/
│   ├── salesAgent.ts
│   ├── inventoryAgent.ts
│   └── dashboardAgent.ts
│
├── tools/
│   ├── inventoryTool.ts
│   ├── salesTool.ts
│   └── reportTool.ts
│
└── services/
    └── openai.service.ts
```

AI must access backend services only.

---

# 17. Test Structure

```text
tests/
│
├── unit/
├── integration/
└── e2e/
```

Examples:

```text
products.service.test.ts
sales.service.test.ts
auth.integration.test.ts
```

---

# 18. Assets Structure

```text
assets/
│
├── images/
├── icons/
└── logos/
```

---

# 19. Git Ignore

```text
node_modules
dist
coverage
.env
.env.*
*.log
```

---

# 20. Project Growth Plan

### V1

* Authentication
* Dashboard
* Product Management
* Inventory
* Purchase
* Sales
* Customers
* Suppliers
* Warranty
* Reports

### V2

* GST Invoice PDF
* Barcode Scanner
* WhatsApp Invoice
* Multi-store Inventory
* AI Business Assistant
* Voice Search
* Analytics
* Cloud Backup

---

# 21. Final Structure Summary

```text
matsagar-shopy
│
├── apps
│   ├── web
│   └── api
│
├── packages
│   └── shared
│
├── docs
├── docker
├── .github
├── README.md
└── package.json
```

This structure is scalable, clean, and suitable for a production React + Node + PostgreSQL application.
