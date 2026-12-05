# Feature: Customer Order Shipping

**Feature ID:** 14\
**Branch pattern:** `feature/14-customer-order-shipping`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Check, package, and ship picked customer orders with a bill of lading.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 8 — Route Maintenance](feature-08-route-maintenance.md); [Feature 13 — Customer Order Picking](feature-13-customer-order-picking.md); [Feature 16 — Inventory Adjustment](feature-16-inventory-adjustment.md)

---

## User Stories

### US-14.1: Check, package, and ship an order

**As a** warehouse staff member (shipping)
**I want to** check the picked order, enter the number of packages, pick the route, driver, and delivery date, and print the bill of lading
**So that** the order goes on the right truck and stock goes down\
**Priority:** P1\
**Independent test:** Ship an order; it is Shipped, on hand goes down, and a bill of lading prints\
**Acceptance Scenarios:** see ### US-14.1 under Gherkin AC

---

## Functional Requirements

- **FR-001:** Only Picked orders can be shipped. First the shipping worker checks each line and can fix the picked quantity if the cart does not match.
- **FR-002:** The worker MUST enter the number of packages (1 or more), a route, a driver (from that warehouse), and a delivery date (today or later). The customer's route and that route's driver are filled in for them.
- **FR-003:** Shipping MUST, all at once: take the shipped units off on hand at each line's pick location (Feature 16), remove the order from committed, set it to Shipped, and create the bill of lading.
- **FR-004:** If on hand is less than what is being shipped, the system MUST stop with a message naming the item. The worker fixes the count first (Feature 16).
- **FR-005:** The **bill of lading** MUST have its own number and show: company and warehouse, customer name and delivery address, delivery instructions, order number, ship date, delivery date, route, driver, number of packages, each line (ordered, shipped, short), and signature lines for the driver and the customer.
- **FR-006:** Manager and Warehouse Staff MAY ship. Non-managers only see their own warehouse.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Shipping with 0 packages. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-2 | Shipping with a driver from another warehouse. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** After shipping, on hand went down by exactly what shipped.

---

## Key Entities

- **Customer Order** — One customer's order. Moves Entered → Released → Picked → Shipped → Delivered.
- **Bill of Lading** — The paper that goes with the order on the truck

---

## Data Model Requirements

### `bills_of_lading` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `bolNumber` | STRING | Required, unique |
| `customerOrderId` | INTEGER FK | Required, unique, references `customer_orders.id` |
| `shipDate` | DATE | Required |
| `deliveryDate` | DATE | Required; today or later |
| `routeId` | INTEGER FK | Required, references `routes.id`; defaults to the customer's route |
| `driverId` | INTEGER FK | Required, references `users.id`; defaults to the route's driver |
| `packages` | INTEGER | Required, 1 or more |

---

## Gherkin AC

### US-14.1 — Check, package, and ship an order



#### Scenario: Worker ships an order

- **Given** Picked order "SO-000020" has 48 units of "CH-1001" picked
- **And** "CH-1001" in "WH1" has 100 on hand
- **When** the worker checks the order, enters 2 packages, route "N1", driver "D7", delivery date Oct 2, and ships
- **Then** "SO-000020" is Shipped
- **And** "CH-1001" has 52 on hand
- **And** a bill of lading prints with its own number, the customer's address, route "N1", driver "D7", 2 packages, and signature lines



#### Scenario: Worker fixes a picked quantity while checking

- **Given** Picked order "SO-000020" shows 2 cases of "CH-1001" picked
- **When** the worker finds only 1 case on the cart and changes it to 1
- **Then** the line shows picked 1, short 2



#### Scenario: Route and driver are filled in from the customer

- **Given** customer "C001" is on route "N1" whose driver is "D7"
- **When** the worker gets to the ship step for an order for "C001"
- **Then** route "N1" and driver "D7" are already filled in



#### Scenario: Order cannot ship when on hand is too low

- **Given** Picked order "SO-000025" has 30 units of "CH-1006" and "CH-1006" has 20 on hand
- **When** the worker ships it
- **Then** the system stops with a message naming "CH-1006"
- **And** on hand stays 20



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Bill of Lading | This feature (Feature 14) | Owns | Created when the order ships. |
| Customer Order | [Feature 12 — Customer Order Entry](feature-12-customer-order-entry.md) | Updates | Sets status Shipped and removes the order from committed. |
| Route | [Feature 8 — Route Maintenance](feature-08-route-maintenance.md) | Reads | The customer's route and that route's driver are filled in. |
| Stock History Entry | [Feature 16 — Inventory Adjustment](feature-16-inventory-adjustment.md) | Creates (via owner) | Shipped units are taken off on hand as a Shipped history entry. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /shipping/orders` | List Picked orders for the worker's warehouse. | Manager, Warehouse Staff | 200 | — | US-14.1 |
| 2 | `GET /customer-orders/{orderId}/ship` | Get the order to check, with the customer's route and that route's driver filled in. | Manager, Warehouse Staff | 200 | 404 NOT_FOUND, 409 WRONG_STATUS (not Picked) | US-14.1 |
| 3 | `POST /customer-orders/{orderId}/ship` | Ship the order: fixed picked quantities, packages, route, driver and delivery date. Takes stock off and creates the bill of lading. | Manager, Warehouse Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS, 409 NOT_ENOUGH_STOCK (the message names the item) | US-14.1 |
| 4 | `GET /bills-of-lading/{bolId}` | Get the printable bill of lading. | Manager, Office Staff, Warehouse Staff | 200 | 404 NOT_FOUND | US-14.1 |

**Request and response notes**

- Body for ship: `lines` (list of `lineId`, `pickedQuantity`), `packages` (1 or more), `routeId`, `driverId`, `deliveryDate` (today or later).
- Shipping runs in one transaction ([NFR-D1](../docs/nfr/nfr.md)).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 12 — Customer Order Entry: `markShipped(orderId)`.
- Feature 8 — Route Maintenance: `routeForCustomer(customerId)`.
- Feature 16 — Inventory Adjustment: `postShippedEntry(...)` for each line.
- Feature 2 — Company Maintenance: `getCompany()` for the bill of lading.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-14.1 | Ship – Check and Package | Desktop | Check the picked order, enter packages, route, driver, and date, then ship. | [E9 Packing station](../docs/ui/images/40-Packing-station.png)<br>[E10 Packing complete](../docs/ui/images/41-Packing-complete.png)<br>[H1 Shipments](../docs/ui/images/42-Shipments.png) | US-14.1 |
| SCR-14.2 | Bill of Lading | Printout | The paper that goes on the truck. | [H3 Dispatch confirmed](../docs/ui/images/44-Dispatch-confirmed.png) | US-14.1 |

### SCR-14.1 — Ship – Check and Package

#### Packing station Screen

![Packing station Screen](../docs/ui/images/40-Packing-station.png)

#### Packing complete Screen

![Packing complete Screen](../docs/ui/images/41-Packing-complete.png)

#### Shipments Screen

![Shipments Screen](../docs/ui/images/42-Shipments.png)

### SCR-14.2 — Bill of Lading

#### Dispatch confirmed Screen

![Dispatch confirmed Screen](../docs/ui/images/44-Dispatch-confirmed.png)
