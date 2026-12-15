# Online Retail Inventory and Order Management System (ORIMS)

## Brief Description

Many small and mid-size online fashion and outdoor retailers in Vietnam still track stock, orders, and returns with Excel sheets and separate platform dashboards. Quantities change all the time, products come in several sizes and colors, orders are cancelled or returned after delivery, promotions overlap, and it becomes hard to know what is really in stock or when to reorder. Our project is an inventory and order management system that keeps products, suppliers, purchases, customer orders, payments, shipments, returns, promotions, stock levels, and employees in one relational database. The goal is to reduce stock errors, keep a clear history of every change, and make daily operations easier for warehouse and sales staff.

## Functional Requirements

• Create, view, update, and deactivate products and categories, storing details such as SKU, category, segment, size, color, selling price, cost of goods (COGS), and image.
• Manage supplier information and supplier contracts (validity period, terms), and warn when a contract is about to expire.
• Create purchase orders to suppliers and record goods received, with stock increasing automatically on receipt.
• Record customer orders with multiple items per order, with stock decreasing automatically when an order is placed or paid.
• Track the order lifecycle: created, paid, shipped, delivered, cancelled, returned. Cancelled orders release stock back.
• Record payments per order (method, amount, installments) and shipments (ship date, delivery date, shipping fee).
• Support returns with a reason and refund amount, with stock adjusted accordingly.
• Create and apply promotions (percentage or fixed discount, validity period, applicable category, minimum order value, stackable or not), and store the discount on each order item.
• Track current stock per product and keep monthly inventory snapshots (received, sold, stock on hand, days of supply, sell-through rate).
• Alert staff when a product is out of stock, below its reorder level, or overstocked..

## Non-functional Requirements

• Use primary keys, foreign keys, and constraints so stock quantities and prices can never become invalid (e.g., no negative stock, no negative price).
• Use transactions so an order and its stock update either both succeed or both fail.
• Common operations (product search, stock lookup, order creation) should respond within about 1 to 2 seconds, supported by indexes and Redis caching.
• Passwords are hashed, access is controlled by user roles, and all API input is validated before reaching the database.
• Use soft deletes for key records and keep an audit trail so history is preserved.
• A simple, clear web interface that works on common browsers and screen sizes, usable by staff with little technical training.
• Clean, modular code with a documented REST API.
• The whole system runs with Docker Compose and can be set up with one command.


## Planned Core Entities

### Entities from the dataset

- **Category**: Groups products together.
  - Attributes: `category_id`, `name`, `description` (description is synthetic)
  - Example: (1, "Streetwear", "Urban everyday apparel")

- **Product**: An item sold online. Each size and color is its own row.
  - Attributes: `product_id`, `sku`, `name`, `category_id`, `segment`, `size`, `color`, `price`, `cogs`, `reorder_level`, `image_url`, `is_active` (`sku`, `reorder_level`, `image_url`, `is_active` are synthetic)
  - Example: (536, "SGF-UC01-S-GRN", "SaigonFlex UC-01", 1, "Everyday", "S", "green", 11059.65, 9704.84, 20, "uc01.jpg", true)

- **Geography**: Location lookup for customers and deliveries.
  - Attributes: `zip`, `city`, `region`, `district`
  - Example: ("15201", "Hai Phong", "East", "District #13")

- **Customer**: A shopper with an account.
  - Attributes: `customer_id`, `full_name`, `phone`, `email`, `zip`, `signup_date`, `gender`, `age_group`, `acquisition_channel`, `is_active` (`full_name`, `phone`, `email`, `is_active` are synthetic)
  - Example: (1, "Nguyen Van A", "0987654321", "a@example.com", "15201", "2021-12-30", "Female", "35-44", "social_media", true)

- **Promotion**: A discount campaign.
  - Attributes: `promo_id`, `promo_name`, `promo_type`, `discount_value`, `start_date`, `end_date`, `applicable_category`, `promo_channel`, `stackable_flag`, `min_order_value`
  - Example: ("PROMO-0001", "Spring Sale 2013", "percentage", 12.0, "2013-03-18", "2013-04-17", null, "email", 1, 0)

- **Order**: A customer order placed online.
  - Attributes: `order_id`, `customer_id`, `employee_id`, `zip`, `order_date`, `order_status`, `payment_method`, `device_type`, `order_source` (`employee_id` is synthetic)
  - Example: (1, 58578, 3, "1109", "2012-07-04", "delivered", "credit_card", "desktop", "paid_search")

- **OrderItem**: One product line inside an order.
  - Attributes: `order_id`, `product_id`, `quantity`, `unit_price`, `discount_amount`, `promo_id`
  - Example: (1, 2400, 7, 1138.22, 0.0, null)

- **Payment**: The payment for an order.
  - Attributes: `order_id`, `payment_method`, `payment_value`, `installments`
  - Example: (1, "credit_card", 7967.54, 3)

- **Shipment**: Delivery of an order. Cancelled or unshipped orders have none.
  - Attributes: `order_id`, `ship_date`, `delivery_date`, `shipping_fee`
  - Example: (1, "2012-07-07", "2012-07-11", 1.37)

- **Return**: A returned product from an order.
  - Attributes: `return_id`, `order_id`, `product_id`, `return_date`, `return_reason`, `return_quantity`, `refund_amount`
  - Example: ("RET-000001", 2, 609, "2012-07-25", "late_delivery", 6, 52458.01)

- **InventorySnapshot**: Monthly stock position of a product.
  - Attributes: `snapshot_date`, `product_id`, `stock_on_hand`, `units_received`, `units_sold`, `stockout_days`, `days_of_supply`, `fill_rate`, `stockout_flag`, `overstock_flag`, `reorder_flag`, `sell_through_rate`
  - Example: ("2022-10-31", 1, 3, 1, 1, 2, 90.0, 0.9333, 1, 0, 0, 0.25)

### Synthetic entities

- **Supplier**: A company that provides products to the retailer.
  - Attributes: `supplier_id`, `name`, `phone`, `email`, `address`
  - Example: (5, "Saigon Textile Supply", "0901234567", "sales@example.com", "Ho Chi Minh City")

- **SupplierContract**: An agreement with a supplier covering dates and terms.
  - Attributes: `contract_id`, `supplier_id`, `start_date`, `end_date`, `payment_terms`, `status`
  - Example: (12, 5, "2022-01-01", "2022-12-31", "Net 30 days", "active")

- **PurchaseOrder**: An order placed with a supplier.
  - Attributes: `po_id`, `supplier_id`, `employee_id`, `order_date`, `status`, `total_amount`
  - Example: (301, 5, 2, "2022-11-01", "received", 4500000)

- **PurchaseOrderItem**: One product line inside a purchase order.
  - Attributes: `po_id`, `product_id`, `quantity`, `unit_cost`
  - Example: (301, 536, 200, 9704.84)

- **Employee**: A staff member who uses the system.
  - Attributes: `employee_id`, `full_name`, `role`, `phone`, `hire_date`, `username`, `password_hash`
  - Example: (3, "Tran Thi B", "warehouse_staff", "0912345678", "2020-06-01", "ttb", "...")

- **StockAdjustment**: A manual change to stock for damaged or lost goods.
  - Attributes: `adjustment_id`, `product_id`, `employee_id`, `quantity_change`, `reason`, `created_at`
  - Example: (45, 536, 2, -5, "damaged", "2022-12-12")

- **AuditLog**: A record of important changes made in the system.
  - Attributes: `log_id`, `employee_id`, `table_name`, `action`, `record_id`, `timestamp`
  - Example: (1200, 2, "Product", "UPDATE", 536, "2022-12-11 09:00")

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

| Name | Student ID | Role |
|------|------------|------|
| Tran Minh Khang | V202301067 | Designs ER diagram, schema, data rules, and sample data |
| Tran Binh Minh | V202301065 | Connects the database to the application, handling business rules and data requests |
| Truong Hoang Bach | V202300999 | Designs UI for system users, plus testing, documentation, and presentation |


## Project Timeline

| Milestone | Target Date |
|-----------|-------------|
| Topic selection and team registration | December 13, 2026 |
| Peer review of other teams' proposals | December 18, 2026 |
| ER diagram and relational schema design | December 23, 2026 |
| Table implementation and design document submission | December 25, 2026 |
| Triggers, procedures, views, test data, backend, and frontend | December 26, 2026 |
| Final testing, documentation, submission, and presentation | December 27-28, 2026 |
