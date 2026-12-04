# Feature: Customer Order Entry

**Feature ID:** 12\
**Branch pattern:** `feature/12-customer-order-entry`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Enter, change, cancel, and release customer orders.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md); [Feature 6 — Item Maintenance](feature-06-item-maintenance.md); [Feature 7 — Customer Maintenance](feature-07-customer-maintenance.md); [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md)

---

## User Stories

### US-12.1: Type in a customer order

**As an** office staff member
**I want to** start an order for a customer and add items by SKU or UPC with a number of cases or units
**So that** the customer's paper order sheet is in the system with the right prices\
**Priority:** P1\
**Independent test:** Add 3 cases and 6 units of an item; the totals use the case price and the unit price\
**Acceptance Scenarios:** see ### US-12.1 under Gherkin AC

### US-12.2: Change or cancel a customer order

**As an** office staff member
**I want to** change lines before the order goes to the warehouse, and cancel an order any time before it ships
**So that** I can fix typing mistakes and customer changes\
**Priority:** P1\
**Independent test:** Change a line from 3 cases to 2; the total and "committed" both go down\
**Acceptance Scenarios:** see ### US-12.2 under Gherkin AC

### US-12.3: Send an order to the warehouse

**As an** office staff member
**I want to** release a finished order to the warehouse floor
**So that** it shows up on the pick list\
**Priority:** P1\
**Independent test:** Release an order; it is Released and appears on the warehouse's Pick screen\
**Acceptance Scenarios:** see ### US-12.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A customer order MUST have: an order number made by the system (like `SO-000001`), the customer, the customer's warehouse, order date, and who typed it in. It MAY have the customer's own sheet number and a requested delivery date (today or later).
- **FR-002:** Order statuses go in this order: **Entered → Released → Picked → Shipped → Delivered**. An order can be **Cancelled** any time before Shipped. Delivered is set in Feature 15.
- **FR-003:** Each line has an item, **Case** or **Each**, and a quantity (whole number, 1 or more). Units = quantity × units per case for Case, or just the quantity for Each.
- **FR-004:** The line MUST save the price **at the time it is typed in**: case price for Case, unit price for Each. Line total = quantity × price. Order total = sum of line totals.
- **FR-005:** The item MUST be stocked in the order's warehouse (Feature 9).
- **FR-006:** Orders MUST be accepted even if we don't have enough stock. Shortages are handled when picking.
- **FR-007:** Lines can only be changed while the order is Entered. Release needs at least one line.
- **FR-008:** "Committed" for an item = units on Entered and Released orders + picked units on Picked orders. Any change to committed counts as a stock change (Feature 10 reorder check).
- **FR-009:** Cancelling needs a reason and removes the order from committed.
- **FR-010:** The customer order form (printable) MUST show the company, warehouse, order number, dates, customer and delivery address, each line, and the total.
- **FR-011:** Manager and Office Staff MAY type in, change, release, and cancel orders. Non-managers only see their own warehouse.

---

## Assumptions

- **A-1:** Customers send paper order sheets. Customers do not log in.
- **A-2:** Every customer pays the same price. No invoices or payments.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Item not stocked in the warehouse. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-2 | Quantity 0 or less. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-3 | Changing lines on a Released order. | Rejected as an invalid status transition (409 Conflict). | FR-007 |
| EC-4 | Cancelling a Shipped order. | Rejected as an invalid status transition (409 Conflict). | FR-002 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** A 30-line order sheet can be typed in using only the keyboard.
- **SC-3:** Line prices never change after they are typed in.

---

## Key Entities

- **Customer Order** — One customer's order. Moves Entered → Released → Picked → Shipped → Delivered.
- **Customer Order Line** — An item, Case or Each, quantity, and saved price

---

## Data Model Requirements

### `customer_orders` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `orderNumber` | STRING | Required, unique; system generated (`SO-000001`) |
| `customerId` | INTEGER FK | Required, references `customers.id` |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `orderDate` | DATE | Required |
| `enteredBy` | INTEGER FK | Required, references `users.id` |
| `customerSheetNumber` | STRING | Optional |
| `requestedDeliveryDate` | DATE | Optional; today or later |
| `status` | STRING(20) | Required, default `Entered`; one of `Entered`, `Released`, `Picked`, `Shipped`, `Delivered`, `Cancelled` |
| `cancelReason` | STRING | Required when `status` is `Cancelled` |

### `customer_order_lines` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `customerOrderId` | INTEGER FK | Required, references `customer_orders.id` |
| `itemId` | INTEGER FK | Required, references `items.id` |
| `unitType` | STRING(4) | Required; `Case` or `Each` |
| `quantity` | INTEGER | Required, whole number, 1 or more |
| `price` | DECIMAL(10,2) | Required; never changes |

---

## Gherkin AC

### US-12.1 — Type in a customer order



#### Scenario: Office staff orders by case and by unit

- **Given** "CH-1001" has case price 19.99, unit price 0.89, 24 per case, and is stocked in "WH1"
- **And** customer "C001" is served by "WH1"
- **When** the employee starts an order for "C001" and adds 3 cases and 6 each of "CH-1001"
- **Then** the order is Entered with a new order number
- **And** the lines are 59.97 and 5.34, and the order total is 65.31
- **And** committed for "CH-1001" goes up by 78 units



#### Scenario: Order is taken even when stock is low

- **Given** "CH-1001" in "WH1" has 10 on hand
- **When** the employee adds 2 cases of "CH-1001" to an order
- **Then** the line is added with no warning



#### Scenario: Item not stocked in the warehouse cannot be added

- **Given** item "AU-3003" is not stocked in "WH1"
- **When** the employee adds "AU-3003" to an order for "C001"
- **Then** the system does not save it and shows what to fix



### US-12.2 — Change or cancel a customer order



#### Scenario: Office staff lowers a line before release

- **Given** Entered order "SO-000010" has 3 cases of "CH-1001"
- **When** the employee changes it to 2 cases
- **Then** the line total is 39.98
- **And** committed for "CH-1001" goes down by 24



#### Scenario: Price change does not change typed-in lines

- **Given** Entered order "SO-000010" has 2 cases of "CH-1001" at 19.99
- **When** the case price of "CH-1001" changes to 21.00
- **Then** the line on "SO-000010" still shows 19.99



#### Scenario: Office staff cancels a released order

- **Given** Released order "SO-000011" commits 48 units of "CH-1001"
- **When** the employee cancels it with reason "Customer closed"
- **Then** the order is Cancelled
- **And** committed for "CH-1001" goes down by 48



#### Scenario: Shipped order cannot be cancelled

- **Given** order "SO-000005" is Shipped
- **When** the employee tries to cancel it
- **Then** the system does not allow it and says why



### US-12.3 — Send an order to the warehouse



#### Scenario: Office staff releases an order

- **Given** Entered order "SO-000010" has at least one line
- **When** the employee releases it
- **Then** the order is Released
- **And** it shows on the Pick screen for "WH1"



#### Scenario: Empty order cannot be released

- **Given** Entered order "SO-000012" has no lines
- **When** the employee releases it
- **Then** the system does not save it and shows what to fix



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Customer Order, Customer Order Line | This feature (Feature 12) | Owns | Customer orders belong to one warehouse. Non-managers only see their own warehouse. |
| Customer | [Feature 7 — Customer Maintenance](feature-07-customer-maintenance.md) | Reads | The customer the order is for. |
| Item | [Feature 6 — Item Maintenance](feature-06-item-maintenance.md) | Reads | Case price and unit price saved on the line. |
| Inventory Record | [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md) | Reads | The item must be stocked in the order's warehouse. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /customer-orders` | List customer orders. Query: `warehouseId`, `customerId`, `status`, `search` (order number). | Manager, Office Staff | 200 | — | US-12.2 |
| 2 | `POST /customer-orders` | Create an order for a customer with its lines. | Manager, Office Staff | 201 + Location | 400 VALIDATION_FAILED (item not stocked in the warehouse) | US-12.1 |
| 3 | `GET /customer-orders/{orderId}` | Get one order with its lines and total. | Manager, Office Staff | 200 | 404 NOT_FOUND | US-12.2 |
| 4 | `PUT /customer-orders/{orderId}` | Change an Entered order: requested date, sheet number and lines. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS (not Entered) | US-12.2 |
| 5 | `POST /customer-orders/{orderId}/release` | Send the order to the warehouse (Entered → Released). | Manager, Office Staff | 200 | 400 VALIDATION_FAILED (no lines), 404 NOT_FOUND, 409 WRONG_STATUS | US-12.3 |
| 6 | `POST /customer-orders/{orderId}/cancel` | Cancel the order with a `reason`. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS (Shipped or later) | US-12.2 |
| 7 | `GET /customer-orders/{orderId}/form` | Get the printable customer order form. | Manager, Office Staff | 200 | 404 NOT_FOUND | US-12.1 |

**Request and response notes**

- Body for POST and PUT: `customerId` (POST only), `customerSheetNumber`, `requestedDeliveryDate`, `lines` (list of `itemId`, `unit` = `Case` or `Each`, `quantity`). The server saves the price on each line ([ADR-010](../docs/adr/0010-prices-saved-on-order-lines.md)).
- Orders are accepted even if there is not enough stock (FR-006).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 7 — Customer Maintenance: `getCustomer(customerId)`.
- Feature 6 — Item Maintenance: `currentPrices(itemId)`.
- Feature 9 — Inventory Maintenance: `isStocked(itemId, warehouseId)`.
- Feature 10 — Supplier Order Creation: `checkReorder(itemId, warehouseId)` when committed changes.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-12.1 | Customer Orders | Desktop | See customer orders and their status. | [E1 Orders](../docs/ui/images/31-Orders.png) | US-12.1, US-12.2, US-12.3 |
| SCR-12.2 | Customer Order Entry | Desktop | Type in the order sheet with the keyboard and release it. | [E2 Create order](../docs/ui/images/32-Create-order.png)<br>[E3 Allocation review](../docs/ui/images/33-Allocation-review.png) | US-12.1, US-12.2, US-12.3 |
| SCR-12.3 | Cancel Customer Order | Desktop | Cancel an order with a reason before it ships. | [E4 Order SO-10582](../docs/ui/images/34-Order-so-10582.png)<br>[T2 Cancel customer order](../docs/ui/images/35-Cancel-store-order.png) | US-12.2 |
| SCR-12.4 | Customer Order Form | Printout | The printable copy of a customer order. | [T4 Customer order form](../docs/ui/images/36-Store-order-form.png) | US-12.1 |

### SCR-12.1 — Customer Orders

#### Orders Screen

![Orders Screen](../docs/ui/images/31-Orders.png)

### SCR-12.2 — Customer Order Entry

#### Create order Screen

![Create order Screen](../docs/ui/images/32-Create-order.png)

#### Allocation review Screen

![Allocation review Screen](../docs/ui/images/33-Allocation-review.png)

### SCR-12.3 — Cancel Customer Order

#### Order SO-10582 Screen

![Order SO-10582 Screen](../docs/ui/images/34-Order-so-10582.png)

#### Cancel customer order Screen

![Cancel customer order Screen](../docs/ui/images/35-Cancel-store-order.png)

### SCR-12.4 — Customer Order Form

#### Customer order form Screen

![Customer order form Screen](../docs/ui/images/36-Store-order-form.png)
