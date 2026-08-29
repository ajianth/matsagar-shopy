# Matsagar Computer & Electronics
# Inventory & Retail Management System

## 1. Project Overview

Matsagar Computer & Electronics is a retail electronics business selling
TVs, mobiles, refrigerators, washing machines, ACs, laptops, computers,
accessories and other electronic products.

The system will provide:

1. Customer-facing product catalog
2. Admin inventory management
3. Product management
4. Purchase management
5. Sales management
6. Customer management
7. Supplier management
8. Invoice management
9. Warranty management
10. Reports and dashboard
11. User and role management

The application should be responsive and usable on desktop, tablet and mobile.

---

# 2. Technology Stack

## Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Redux Toolkit
- RTK Query

## Backend

- Node.js
- Express.js
- TypeScript
- REST API
- JWT Authentication
- Zod validation

## Databases

### PostgreSQL

Transactional and relational data:

- Users
- Roles
- Customers
- Suppliers
- Sales
- Sale Items
- Purchases
- Purchase Items
- Payments
- Invoices
- Inventory Transactions
- Warranties

### MongoDB

Flexible product catalog data:

- Products
- Product specifications
- Product attributes
- Product image metadata

## Development Tools

- Git
- GitHub
- VS Code
- Postman
- MongoDB Compass
- pgAdmin

## Testing

- Vitest
- Playwright
- API testing with Postman

---

# 3. User Types

## Customer

Customer can:

- Browse products
- Search products
- Filter products
- Sort products
- View product details
- View product images
- View price
- View discount
- View specifications
- View warranty information
- Check stock availability
- Contact/enquire about a product

Customer must NOT see:

- Purchase price
- Supplier details
- Internal stock cost
- Profit
- Admin reports

---

## Super Admin

Super Admin has complete access.

Can:

- Manage users
- Manage roles
- Manage products
- Manage categories
- Manage brands
- Manage inventory
- Manage purchases
- Manage sales
- Manage customers
- Manage suppliers
- Manage invoices
- Manage warranties
- View reports
- View profit
- View purchase cost
- View audit logs

---

## Manager

Manager can:

- View dashboard
- Manage products
- Manage inventory
- Manage sales
- Manage purchases
- Manage customers
- Manage suppliers
- View reports

Manager cannot:

- Manage Super Admin
- Change system-level permissions

---

## Sales Staff

Sales staff can:

- Search products
- Check stock
- Create sales
- Create invoices
- Manage customers
- View sales history

Sales staff cannot:

- Change purchase price
- Manage users
- Delete products
- View sensitive financial reports

---

## Inventory Staff

Inventory staff can:

- Receive stock
- Update stock
- Perform stock adjustment
- View stock history
- View product information
- Manage inventory locations

Inventory staff cannot:

- Create users
- View profit reports
- Change sales prices without permission

---

# 4. Product Management

Admin can create products.

Product information:

- Product name
- SKU
- Category
- Sub-category
- Brand
- Model number
- MRP
- Selling price
- Discount
- Purchase price
- Stock quantity
- Minimum stock level
- Warranty
- Color
- Weight
- Dimensions
- Description
- Product images
- Product specifications
- Serial number requirement
- Status

Product status:

- Active
- Inactive
- Out of Stock
- Discontinued

---

# 5. Product Categories

Initial categories:

- Mobile
- Laptop
- Desktop
- TV
- Refrigerator
- Washing Machine
- Air Conditioner
- Monitor
- Printer
- Computer Accessories
- Mobile Accessories
- Speakers
- Headphones
- Other Electronics

Categories should be configurable from Admin Panel.

---

# 6. Category-Specific Specifications

Different product categories have different specifications.

## Mobile

Example:

- RAM
- Storage
- Processor
- Display
- Camera
- Battery
- Operating System
- Network
- Color

## TV

Example:

- Screen Size
- Resolution
- Panel Type
- Refresh Rate
- Smart TV
- HDMI Ports
- USB Ports
- Operating System

## Refrigerator

Example:

- Capacity
- Type
- Number of Doors
- Energy Rating
- Compressor
- Cooling Technology
- Warranty

## Washing Machine

Example:

- Capacity
- Type
- RPM
- Energy Rating
- Programs
- Warranty

Specifications must be flexible so new categories can be added later.

---

# 7. Product Images

Admin can:

- Upload multiple images
- Set primary image
- Delete image
- Reorder images

Customer product card shows primary image.

Product detail page shows all available images.

Image storage provider should be configurable.

The database stores image metadata, not large binary image files.

---

# 8. Customer Product Catalog

Customer homepage should contain:

- Search bar
- Categories
- Featured products
- Latest products
- Products on sale
- Available products

Product card should show:

- Product image
- Product name
- Brand
- Rating if implemented
- MRP
- Selling price
- Discount
- Stock status
- View Details button

The design should be inspired by modern e-commerce websites such as
Amazon and Flipkart but should use Matsagar branding and original UI design.

---

# 9. Search

Customer/Admin should be able to search by:

- Product name
- SKU
- Brand
- Model number
- Category

Search should support partial matching.

---

# 10. Product Filters

Filters:

- Category
- Brand
- Price range
- Availability
- Discount
- Product attributes where applicable

---

# 11. Product Sorting

Customer can sort by:

- Price low to high
- Price high to low
- Newest
- Popular
- Discount

---

# 12. Inventory Management

Inventory must maintain stock movement history.

Stock operations:

- Stock In
- Stock Out
- Stock Adjustment
- Stock Transfer (future if multiple locations are introduced)

Every stock movement should record:

- Product
- Quantity
- Operation
- User
- Date/time
- Reference
- Reason

---

# 13. Low Stock Management

Each product can have a minimum stock level.

Example:

Current stock = 2

Minimum stock = 5

System should mark:

LOW STOCK

Admin dashboard should show:

- Low-stock products
- Out-of-stock products

---

# 14. Purchase Management

Admin can create purchase records.

Purchase information:

- Supplier
- Purchase invoice number
- Purchase date
- Products
- Quantity
- Purchase price
- Tax
- Discount
- Total amount
- Payment status

When purchase is completed:

Stock should automatically increase.

Example:

Current stock = 10

Purchase quantity = 5

New stock = 15

---

# 15. Sales Management

Admin/Sales Staff can create sales.

Sale information:

- Customer
- Products
- Quantity
- Selling price
- Discount
- Tax
- Total
- Payment method
- Payment status
- Sale date

When sale is completed:

Stock should automatically decrease.

Example:

Current stock = 15

Sale quantity = 2

New stock = 13

System must prevent selling more quantity than available stock.

---

# 16. Serial Number Management

For products where serial number tracking is required:

Example:

- Mobile
- Laptop
- TV
- Refrigerator
- AC

System should support:

- Serial number
- Product
- Purchase reference
- Sale reference
- Customer
- Warranty

This allows tracking a specific physical item.

---

# 17. Customer Management

Customer information:

- Name
- Mobile number
- Email
- Address
- City
- State
- Purchase history
- Warranty history

Customer purchase history should be available to authorized staff.

---

# 18. Supplier Management

Supplier information:

- Supplier name
- Contact person
- Mobile
- Email
- Address
- GST details if required
- Purchase history
- Outstanding amount

---

# 19. Invoice Management

System should support:

- Generate invoice
- Invoice number
- Customer details
- Product details
- Quantity
- Price
- Discount
- Tax
- Total
- Payment status
- Invoice date

Invoice should be printable/downloadable as PDF.

---

# 20. Warranty Management

Warranty record can contain:

- Product
- Serial number
- Customer
- Purchase date
- Warranty start date
- Warranty end date
- Warranty provider
- Warranty status

System should allow staff to search warranty using:

- Invoice number
- Mobile number
- Serial number

---

# 21. Admin Dashboard

Dashboard should show:

- Total products
- Total stock quantity
- Total inventory value
- Today's sales
- Monthly sales
- Total customers
- Total suppliers
- Low-stock products
- Out-of-stock products
- Recent sales
- Recent purchases
- Top-selling products

Charts:

- Sales trend
- Purchase trend
- Category-wise sales
- Stock distribution

---

# 22. Reports

Reports should include:

## Sales Report

- Daily
- Weekly
- Monthly
- Custom date range

## Purchase Report

- Daily
- Monthly
- Supplier-wise

## Inventory Report

- Current stock
- Low stock
- Out of stock
- Stock movement

## Product Report

- Best-selling products
- Slow-moving products

## Financial Report

Authorized users only:

- Sales
- Purchase cost
- Gross margin
- Profit

---

# 23. Authentication

Authentication should use:

- Login
- JWT
- Password hashing
- Role-based access control

Protected areas:

- Admin Panel
- Inventory
- Sales
- Purchases
- Reports
- User Management

---

# 24. Audit Logs

Important admin actions should be logged.

Examples:

- Product created
- Product updated
- Product deleted
- Stock changed
- Sale created
- Purchase created
- User created
- Permission changed

Log should contain:

- User
- Action
- Entity
- Entity ID
- Timestamp

---

# 25. API Architecture

Frontend must communicate with backend through REST APIs.

React must NEVER directly connect to PostgreSQL or MongoDB.

Flow:

React
    ↓
RTK Query
    ↓
Node.js REST API
    ↓
Service Layer
    ↓
Database Layer
    ↓
PostgreSQL / MongoDB

---

# 26. State Management

## RTK Query

Use for server state:

- Products
- Categories
- Inventory
- Customers
- Suppliers
- Sales
- Purchases
- Reports

RTK Query provides:

- API calls
- Caching
- Loading state
- Error state
- Refetching
- Cache invalidation

## Redux Toolkit Slices

Use only for client/application state such as:

- Authentication state
- User information
- UI state
- Theme
- Global preferences

## React Local State

Use for temporary component state:

- Modal
- Form input
- Selected image
- Dropdown
- Temporary UI state

---

# 27. Security Requirements

Backend must implement:

- Authentication
- Authorization
- Input validation
- Password hashing
- Secure environment variables
- API error handling
- Rate limiting where required
- Protection against unauthorized access

Sensitive information must never be exposed to customer APIs.

Example:

Purchase price must not be returned by customer product API.

---

# 28. Non-Functional Requirements

## Performance

Product listing should support pagination.

API should avoid unnecessary database queries.

Images should be optimized.

## Scalability

Architecture should allow:

- More products
- More users
- More categories
- Multiple shop/warehouse locations in future

## Maintainability

Code should be:

- Modular
- Typed
- Tested
- Documented

## Reliability

Sales and inventory transactions must maintain consistent stock.

---

# 29. V1 Scope

V1 will include:

- Authentication
- Roles
- Product catalog
- Product images
- Categories
- Brands
- Product specifications
- Inventory
- Stock In
- Stock Out
- Customers
- Suppliers
- Purchases
- Sales
- Invoices
- Warranty
- Dashboard
- Reports
- Search
- Filters
- Admin panel
- Customer product catalog

---

# 30. Future Scope

The following are NOT required for V1:

- Online payment gateway
- Customer checkout
- Delivery management
- Multiple warehouses
- Mobile application
- Customer reviews
- Product ratings
- WhatsApp automation
- Email automation
- AI sales assistant
- AI inventory assistant
- Recommendation engine
- Advanced analytics
- Microservices

These features can be added in later versions.

---

# 31. AI Future Architecture

Future AI assistant:

Customer/Admin
      ↓
AI Agent
      ↓
Tool Calling
      ↓
Backend APIs
      ↓
PostgreSQL / MongoDB

Example questions:

"Which TVs are under ₹50,000?"

"Which products are low in stock?"

"Show me this month's top-selling products."

"Which refrigerator has the highest stock?"

AI must access data through authorized backend tools/APIs.

AI must NOT directly access production databases.

---

# 32. Architecture Rule

This document is the source of truth for V1.

Claude agents must follow this document.

Agents must NOT introduce major technologies or features
without an explicit architecture decision.

Any major change must first be documented in the architecture
decision records.

---

# 33. Development Workflow

Requirements
    ↓
Architecture
    ↓
Database Design
    ↓
API Contract
    ↓
Agent Setup
    ↓
Backend
    ↓
Frontend
    ↓
Integration
    ↓
Testing
    ↓
Deployment

No production implementation should begin before the corresponding
design has been reviewed.