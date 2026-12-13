# Supermarket Inventory Management System (SIMS)

## Brief Description

Many small and mid-size supermarkets in Vietnam still manage stock with Excel sheets or paper records. Quantities change all the time, products get edited or removed, supplier contracts expire, and it becomes hard to know what is actually on the shelf or when to reorder. Our project is an inventory management system that keeps track of products, suppliers, purchases, sales, stock levels, and employees in one relational database. The goal is to reduce stock errors, keep a clear history of every change, and make daily operations easier for supermarket staff.

## Functional Requirements

- Create, view, update, and deactivate products and categories, storing details such as barcode, unit, price, and image.
- Manage supplier information and supplier contracts (validity period, terms, supplied products), and warn when a contract is about to expire.
- Create purchase orders to suppliers and record goods received, with stock increasing automatically on receipt.
- Record sales invoices with multiple items per invoice, with stock decreasing automatically after each sale.
- Support returns and cancelled invoices, with stock adjusted accordingly.
- Track current stock per product and per batch, including expiry dates.
- Alert staff when stock falls below the reorder level or when products are near expiry.
- Record stock adjustments for damaged, lost, or expired goods, with a reason.
- Store customer information and purchase history, and allow customers to be edited or removed without breaking past invoices.
- Manage employee records and roles (admin, manager, cashier, warehouse staff), and restrict features based on role.
- Generate daily and monthly sales reports, best-selling product lists, current stock reports, and low-stock lists.
- Record who changed or deleted important data and when, in an audit log.

## Non-functional Requirements

- Use primary keys, foreign keys, and constraints so stock quantities and prices can never become invalid (e.g., no negative stock).
- Use transactions so a sale and its stock update either both succeed or both fail.
- Common operations (product search, stock lookup, invoice creation) should respond within about 1 to 2 seconds, supported by indexes and Redis caching.
- Passwords are hashed, access is controlled by user roles, and all API input is validated before reaching the database.
- Use soft deletes for key records and keep an audit trail so history is preserved.
- A simple, clear web interface that works on common browsers and screen sizes, usable by staff with little technical training.
- Clean, modular code with a documented REST API.
- The whole system runs with Docker Compose and can be set up with one command.


## Planned Core Entities

- **Category**: Groups products together.
  - Attributes: `category_id`, `name`, `description`
  - Example: (1, "Beverages", "Soft drinks, water, juice")

- **Product**: An item sold in the supermarket.
  - Attributes: `product_id`, `barcode`, `name`, `category_id`, `unit`, `unit_price`, `reorder_level`, `image_url`, `is_active`
  - Example: (101, "8934588012345", "Fresh Milk 1L", 1, "carton", 32000, 20, "milk.jpg", true)

- **Supplier**: A company that provides products to the supermarket.
  - Attributes: `supplier_id`, `name`, `phone`, `email`, `address`
  - Example: (5, "Vinamilk Distribution", "0901234567", "sales@example.com", "Hanoi")

- **SupplierContract**: An agreement with a supplier covering dates and terms.
  - Attributes: `contract_id`, `supplier_id`, `start_date`, `end_date`, `payment_terms`, `status`
  - Example: (12, 5, "2026-01-01", "2026-12-31", "Net 30 days", "active")

- **PurchaseOrder**: An order placed with a supplier.
  - Attributes: `po_id`, `supplier_id`, `employee_id`, `order_date`, `status`, `total_amount`
  - Example: (301, 5, 2, "2026-12-01", "received", 4500000)

- **PurchaseOrderItem**: One product line inside a purchase order.
  - Attributes: `po_id`, `product_id`, `quantity`, `unit_cost`
  - Example: (301, 101, 200, 22500)

- **InventoryBatch**: Stock of a product received together, with its own expiry date.
  - Attributes: `batch_id`, `product_id`, `po_id`, `quantity_on_hand`, `received_date`, `expiry_date`
  - Example: (801, 101, 301, 180, "2026-12-03", "2027-01-15")

- **Customer**: A shopper who may be registered for loyalty or purchase history.
  - Attributes: `customer_id`, `full_name`, `phone`, `email`, `is_active`
  - Example: (77, "Nguyen Van A", "0987654321", "a@example.com", true)

- **SalesInvoice**: A completed sale at the checkout.
  - Attributes: `invoice_id`, `customer_id`, `employee_id`, `sale_date`, `payment_method`, `total_amount`, `status`
  - Example: (9001, 77, 3, "2026-12-10 14:30", "cash", 96000, "completed")

- **SalesInvoiceItem**: One product line inside a sales invoice.
  - Attributes: `invoice_id`, `product_id`, `quantity`, `unit_price`
  - Example: (9001, 101, 3, 32000)

- **Employee**: A staff member who uses the system.
  - Attributes: `employee_id`, `full_name`, `role`, `phone`, `hire_date`, `username`, `password_hash`
  - Example: (3, "Tran Thi B", "cashier", "0912345678", "2025-06-01", "ttb", "...")

- **StockAdjustment**: A manual change to stock for damaged, lost, or expired goods.
  - Attributes: `adjustment_id`, `batch_id`, `employee_id`, `quantity_change`, `reason`, `created_at`
  - Example: (45, 801, 2, -5, "expired", "2026-12-12")

- **AuditLog**: A record of important changes made in the system.
  - Attributes: `log_id`, `employee_id`, `table_name`, `action`, `record_id`, `timestamp`
  - Example: (1200, 2, "Product", "UPDATE", 101, "2026-12-11 09:00")

## Tech Stack

- **Backend:** [FastAPI](https://fastapi.tiangolo.com/) (Python), RESTful API
- **Database:**
  - MySQL: Core relational database (normalized schema, foreign keys, constraints, stored procedures, triggers, and views)
  - Redis: Caching for frequently read data (e.g., product lookup)
  - MinIO: Object storage for product images
- **Frontend:** [Next.js](https://nextjs.org/) (React, TypeScript, Tailwind CSS)
- **Validation:** Pydantic (FastAPI request validation)
- **Deployment:** Docker, Docker Compose

## Team Members and Roles

| Name | Student ID | Role                                                                                |
|------|-----------|-------------------------------------------------------------------------------------|
| Tran Minh Khang| V202301067| Desgins ER diagram, schema, data rules, and sample data                             |
| Tran Binh Minh |V202301065 | Connects the database to the application, handling business rules and data requests |
| Truong Hoang Bach |V20230999| Desgins UI for system users, plus testing, documentation, and presentation          |





## Project Timeline

| Milestone | Target Date |
|-----------|-------------|
| Topic selection and team registration | December 13, 2026 |
| Peer review of other teams' proposals | December 18, 2026 |
| ER diagram and relational schema design | December 23, 2026 |
| Table implementation and design document submission | December 25, 2026 |
| Triggers, procedures, views, test data, backend, and frontend | December 26, 2026 |
| Final testing, documentation, submission, and presentation | December 27-28, 2026 |
