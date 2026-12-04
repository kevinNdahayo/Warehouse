# Feature: Supplier Order Creation

**Feature ID:** 10\
**Branch pattern:** `feature/10-supplier-order-creation`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Create supplier orders automatically when stock runs low, and email them to suppliers.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md); [Feature 5 — Supplier Maintenance](feature-05-supplier-maintenance.md); [Feature 6 — Item Maintenance](feature-06-item-maintenance.md); [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md)

---

## User Stories

### US-10.1: Reorder automatically when stock gets low

**As the** system
**I want to** check an item every time its stock changes, and order more from its supplier when available drops below min
**So that** the warehouse does not run out of things customers want\
**Priority:** P1\
**Independent test:** An item with 10 available, min 15, max 50, and 24 per case drops below min; 2 cases are added to its supplier's draft order\
**Acceptance Scenarios:** see ### US-10.1 under Gherkin AC

### US-10.2: Create or change a supplier order

**As an** office staff member
**I want to** start a supplier order and add, change, or remove items (in cases) before it is sent
**So that** I can order extra when I know something big is coming\
**Priority:** P1\
**Independent test:** Add 4 cases of a 24-per-case item to a draft order; "on order" for that item goes up by 96\
**Acceptance Scenarios:** see ### US-10.2 under Gherkin AC

### US-10.3: Email supplier orders

**As an** office staff member
**I want** all draft orders emailed to their suppliers at the warehouse's order send time
**So that** each supplier gets one order a day without us faxing it\
**Priority:** P1\
**Independent test:** At the warehouse's order send time (4:00 PM), every draft order with at least one line is emailed to its supplier and marked Sent\
**Acceptance Scenarios:** see ### US-10.3 under Gherkin AC

### US-10.4: Cancel a supplier order

**As an** office staff member
**I want to** cancel a supplier order that should not be filled
**So that** "on order" numbers stay correct\
**Priority:** P2\
**Independent test:** Cancel a Sent order; its status is Cancelled and "on order" goes down\
**Acceptance Scenarios:** see ### US-10.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A supplier order MUST have: a PO number made by the system (like `PO-000123`), warehouse, supplier, status, date created, and who created it (an employee or "System").
- **FR-002:** The statuses are: **Draft** → **Sent** → **Received**. An order can also be **Send Failed** (email did not go through) or **Cancelled**.
- **FR-003:** There is **only one Draft order per supplier per warehouse**. New lines for that supplier go onto that draft.
- **FR-004:** Each line has an item, a number of **whole cases** (1 or more), and the supplier item's case cost at the time it was added. Units = cases × units per case.
- **FR-005:** An item can only be added if it has a supplier item for that supplier and the item is stocked in that warehouse (Feature 9).
- **FR-006:** Lines can only be changed while the order is Draft.
- **FR-007:** "On order" for an item = the units on all Draft, Sent, and Send Failed orders for that warehouse.
- **FR-008:** Every time an item's stock changes (received, shipped, adjusted, ordered by a customer, or min/max changed), the system MUST check the reorder rule:
  - If **available < min**, then units needed = **max − available**, and cases = units needed ÷ units per case, **rounded up**.
  - Those cases are added to the Draft order of the item's **primary supplier** (a new Draft is made if there isn't one).
- **FR-009:** Because draft lines count as "on order", checking the same item again right away MUST NOT order it twice.
- **FR-010:** At each warehouse's order send time (Feature 3), the system MUST email every Draft order that has at least one line, plus every Send Failed order, to the supplier's email.
- **FR-011:** The email MUST include the supplier order form: company name and address, PO number and date, ship-to warehouse, supplier, and each line (supplier item #, SKU, description, cases, case cost, line cost) with the total. Replies go to the company email.
- **FR-012:** If the email goes through, the order becomes Sent. If not, it becomes Send Failed and is tried again at the next send time. An order is never emailed twice.
- **FR-013:** Draft, Sent, and Send Failed orders MAY be cancelled with a reason. Received orders cannot. Cancelling removes the order from "on order".
- **FR-014:** Manager and Office Staff MAY manage supplier orders. Warehouse Staff MAY view supplier orders.

---

## Assumptions

- **A-1:** An item can have several suppliers; automatic reorder uses its primary supplier (Feature 6).

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Available exactly equal to min. | No reorder (must be **less than** min). | FR-008 |
| EC-2 | Need fewer units than one case. | Order 1 case. | FR-008 |
| EC-3 | Adding an item that has no supplier item for this supplier. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-4 | 0 cases on a line. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-5 | Changing lines on a Sent order. | Rejected as an invalid status transition (409 Conflict). | FR-006 |
| EC-6 | Draft order with no lines at send time. | Send is blocked by validation; the order stays in Draft. | FR-010 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** "On order" always equals the units on open orders.
- **SC-3:** Each supplier gets at most one new order email per warehouse per day.

---

## Key Entities

- **Supplier Order** — An order to one supplier for one warehouse (also called a PO)
- **Supplier Order Line** — One item and number of cases on a supplier order
- **Supplier Order Form** — The printable/emailed copy of the order

---

## Data Model Requirements

### `supplier_orders` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `poNumber` | STRING | Required, unique; system generated (`PO-000123`) |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `supplierId` | INTEGER FK | Required, references `suppliers.id` |
| `status` | STRING(20) | Required, default `Draft`; one of `Draft`, `Sent`, `Received`, `Send Failed`, `Cancelled` |
| `createdAt` | DATE | Required |
| `createdBy` | INTEGER FK | References `users.id` |
| `cancelReason` | STRING | Required when `status` is `Cancelled` |

### `supplier_order_lines` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `supplierOrderId` | INTEGER FK | Required, references `supplier_orders.id` |
| `itemId` | INTEGER FK | Required, references `items.id` |
| `cases` | INTEGER | Required, whole cases, 1 or more |
| `caseCost` | DECIMAL(10,2) | Required |

---

## Gherkin AC

### US-10.1 — Reorder automatically when stock gets low



#### Scenario: Low item is added to the supplier's draft in whole cases

- **Given** item "CH-1001" (24 per case, primary supplier "S100") in "WH1" has on hand 30, on order 0, committed 20, min 15, max 50
- **When** its stock changes
- **Then** the Draft order for "S100" and "WH1" gets 2 cases of "CH-1001"
- **And** "on order" for "CH-1001" becomes 48



#### Scenario: Item at min is not reordered

- **Given** "CH-1001" in "WH1" has available 15 and min 15
- **When** its stock changes
- **Then** nothing is added to any supplier order



#### Scenario: Checking again does not order twice

- **Given** "CH-1001" was just reordered and has 48 units on the draft
- **When** its stock is checked again with no other change
- **Then** the draft still has 2 cases of "CH-1001"



#### Scenario: Two low items from the same supplier share one draft

- **Given** "CH-1001" and "CH-1002" both have primary supplier "S100" and both drop below min in "WH1"
- **When** each item is checked
- **Then** there is one Draft order for "S100" and "WH1" with both items on it



### US-10.2 — Create or change a supplier order



#### Scenario: Office staff adds cases to a draft order

- **Given** "CH-1001" (24 per case) has a supplier item for "S100" with case cost 14.40 and is stocked in "WH1"
- **And** "WH1" has a Draft order for "S100"
- **When** the employee adds 4 cases of "CH-1001"
- **Then** the line shows 4 cases, 96 units, and line cost 57.60
- **And** "on order" for "CH-1001" in "WH1" goes up by 96



#### Scenario: Item from another supplier cannot be added

- **Given** item "SH-2002" has a supplier item only for "S300"
- **When** the employee adds "SH-2002" to an order for "S100"
- **Then** the system does not save it and shows what to fix



#### Scenario: Sent order cannot be changed

- **Given** order "PO-000118" is Sent
- **When** the employee changes a line
- **Then** the system does not allow it and says why



### US-10.3 — Email supplier orders



#### Scenario: Draft orders are emailed at the send time

- **Given** "WH1" has order send time 4:00 PM
- **And** Draft orders for "S100" and "S300" each have at least one line
- **When** it is 4:00 PM
- **Then** each order is emailed to its supplier with the supplier order form attached
- **And** both orders become Sent



#### Scenario: Empty draft is not emailed

- **Given** the Draft order for "S200" in "WH1" has no lines
- **When** the 4:00 PM send runs
- **Then** no email is sent for it
- **And** it stays Draft



#### Scenario: Failed email is tried again the next day

- **Given** the email for "PO-000140" does not go through
- **When** the 4:00 PM send runs
- **Then** "PO-000140" becomes Send Failed
- **And** it is emailed again at the next send time



### US-10.4 — Cancel a supplier order



#### Scenario: Office staff cancels a sent order

- **Given** Sent order "PO-000118" has 96 units of "CH-1001" for "WH1"
- **When** the employee cancels it with reason "Supplier out of stock"
- **Then** the order becomes Cancelled
- **And** "on order" for "CH-1001" goes down by 96



#### Scenario: Received order cannot be cancelled

- **Given** order "PO-000110" is Received
- **When** the employee tries to cancel it
- **Then** the system does not allow it and says why



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Supplier Order, Supplier Order Line | This feature (Feature 10) | Owns | Supplier orders belong to one warehouse. Non-managers only see their own warehouse's orders. |
| Supplier | [Feature 5 — Supplier Maintenance](feature-05-supplier-maintenance.md) | Reads | An order is for one saved supplier. |
| Supplier Item | [Feature 6 — Item Maintenance](feature-06-item-maintenance.md) | Reads | Supplier item number, case cost, and the primary supplier. |
| Inventory Record | [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md) | Reads | Min, max, and whether the item is stocked in the warehouse. |
| Company | [Feature 2 — Company Maintenance](feature-02-company-maintenance.md) | Reads | Company name, address, and email on the supplier order form. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /supplier-orders` | List supplier orders. Query: `warehouseId`, `supplierId`, `status`, `search` (PO number). | Manager, Office Staff, Warehouse Staff | 200 | — | US-10.2 |
| 2 | `POST /supplier-orders/lines` | Add cases of an item to the Draft order for that supplier and warehouse. Creates the Draft if there isn't one. | Manager, Office Staff | 201 | 400 VALIDATION_FAILED (item has no supplier item for that supplier, or is not stocked in the warehouse) | US-10.2 |
| 3 | `GET /supplier-orders/{orderId}` | Get one order with its lines and total. | Manager, Office Staff, Warehouse Staff | 200 | 404 NOT_FOUND | US-10.2 |
| 4 | `PUT /supplier-orders/{orderId}/lines/{lineId}` | Change the cases on a line. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS (not Draft) | US-10.2 |
| 5 | `DELETE /supplier-orders/{orderId}/lines/{lineId}` | Remove a line from a Draft order. | Manager, Office Staff | 204 | 404 NOT_FOUND, 409 WRONG_STATUS (not Draft) | US-10.2 |
| 6 | `GET /supplier-orders/{orderId}/form` | Get the supplier order form (the document that is emailed). | Manager, Office Staff, Warehouse Staff | 200 | 404 NOT_FOUND | US-10.3 |
| 7 | `POST /supplier-orders/{orderId}/cancel` | Cancel a Draft, Sent or Send Failed order with a `reason`. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS (Received or already Cancelled) | US-10.4 |

**Request and response notes**

- Body for adding a line: `warehouseId`, `supplierId`, `itemId`, `cases` (1 or more). The case cost is saved on the line.
- Removing a line is not a record delete: it only changes a Draft order before it is sent.
- Automatic reorder (US-10.1) and emailing (US-10.3) are not public endpoints. They run inside the API: `checkReorder` after each stock change ([ADR-008](../docs/adr/0008-reorder-check.md)), and a scheduled job at each warehouse's send time ([ADR-009](../docs/adr/0009-scheduled-supplier-order-email.md)).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 6 — Item Maintenance: `getSupplierItem(itemId, supplierId)` and the primary supplier.
- Feature 9 — Inventory Maintenance: `isStocked(itemId, warehouseId)` and min and max.
- Feature 2 — Company Maintenance: `getCompany()` for the order form.
- Feature 3 — Warehouse Maintenance: the order send time.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-10.1 | Supplier Orders | Desktop | See supplier orders and their status. | [B1 Purchase orders](../docs/ui/images/24-Purchase-orders.png)<br>[G1 Replenishment](../docs/ui/images/20-Replenishment.png)<br>[G5 Inbound next week](../docs/ui/images/23-Inbound-next-week.png) | US-10.2, US-10.3, US-10.4 |
| SCR-10.2 | Supplier Order – Draft | Desktop | Add, change, or remove lines while the order is Draft. | [B2 Create purchase order](../docs/ui/images/25-Create-purchase-order.png)<br>[B2b Purchase order PO-2026-0418](../docs/ui/images/26-Purchase-order-po-2026-0418.png)<br>[G3 PO approval](../docs/ui/images/27-Po-approval.png)<br>[G4 Check after dispatch](../docs/ui/images/28-Check-after-dispatch.png) | US-10.1, US-10.2 |
| SCR-10.3 | Cancel Supplier Order | Desktop | Cancel an order with a reason. | [T1 Cancel purchase order](../docs/ui/images/30-Cancel-purchase-order.png) | US-10.4 |
| SCR-10.4 | Supplier Order Form | Printout and email | The copy of the order sent to the supplier. | [T3 Purchase order form](../docs/ui/images/29-Purchase-order-form.png) | US-10.3 |

### SCR-10.1 — Supplier Orders

#### Purchase orders Screen

![Purchase orders Screen](../docs/ui/images/24-Purchase-orders.png)

#### Replenishment Screen

![Replenishment Screen](../docs/ui/images/20-Replenishment.png)

#### Inbound next week Screen

![Inbound next week Screen](../docs/ui/images/23-Inbound-next-week.png)

### SCR-10.2 — Supplier Order Draft

#### Create purchase order Screen

![Create purchase order Screen](../docs/ui/images/25-Create-purchase-order.png)

#### Purchase order PO-2026-0418 Screen

![Purchase order PO-2026-0418 Screen](../docs/ui/images/26-Purchase-order-po-2026-0418.png)

#### PO approval Screen

![PO approval Screen](../docs/ui/images/27-Po-approval.png)

#### Check after dispatch Screen

![Check after dispatch Screen](../docs/ui/images/28-Check-after-dispatch.png)

### SCR-10.3 — Cancel Supplier Order

#### Cancel purchase order Screen

![Cancel purchase order Screen](../docs/ui/images/30-Cancel-purchase-order.png)

### SCR-10.4 — Supplier Order Form

#### Purchase order form Screen

![Purchase order form Screen](../docs/ui/images/29-Purchase-order-form.png)
