# Feature: Customer Order Picking

**Feature ID:** 13\
**Branch pattern:** `feature/13-customer-order-picking`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Pick released customer orders and record what was picked.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 12 — Customer Order Entry](feature-12-customer-order-entry.md)

---

## User Stories

### US-13.1: Pick an order

**As a** warehouse staff member
**I want to** take the next order from the pick list, walk the aisles, and enter how much of each line I actually picked
**So that** the order ships with what we really have, and anything short is cancelled\
**Priority:** P1\
**Independent test:** Pick 2 of 3 cases on one line; the order is Picked and the line shows 1 case short\
**Acceptance Scenarios:** see ### US-13.1 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The pick list MUST show Released orders for the worker's warehouse, oldest requested date first.
- **FR-002:** Starting a pick marks the order "being picked by" that worker. Another worker cannot pick the same order at the same time.
- **FR-003:** The worker MUST enter a picked quantity for **every** line, from 0 up to the ordered quantity. **Short = ordered − picked**, and the short amount is cancelled (no backorder).
- **FR-004:** When finished, the order becomes Picked. If **nothing** was picked on any line, the order becomes Cancelled with reason "Nothing picked".
- **FR-005:** The pick screen MUST show each line's location (aisle, slot, bin) and sort the lines in that order. The location a line is picked from is saved on the line.
- **FR-006:** Manager and Warehouse Staff MAY pick. Non-managers only see their own warehouse.

---

## Assumptions

- **A-1:** Stock is tracked by location, so pick lines are sorted by aisle, slot, and bin.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Picked more than ordered. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-2 | A second worker starts a pick that is already in progress. | Rejected as a conflict (409 Conflict); the message names the worker holding the pick. | FR-002 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.

---

## Key Entities

- **Customer Order** — One customer's order. Moves Entered → Released → Picked → Shipped → Delivered.
- **Customer Order Line** — An item, Case or Each, quantity, and saved price

---

## Data Model Requirements

### `customer_orders` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing order from Feature 12 |
| `pickedBy` | INTEGER FK | References `users.id` |
| `status` | STRING(20) | Set to `Picked`, or `Cancelled` with reason "Nothing picked" |

### `customer_order_lines` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing line from Feature 12 |
| `pickLocationId` | INTEGER FK | References `locations.id` |
| `pickedQuantity` | INTEGER | Required for every line when finishing; 0 up to `quantity` |

---

## Gherkin AC

### US-13.1 — Pick an order



#### Scenario: Pick list shows the oldest order first

- **Given** "WH1" has Released orders "SO-000021" (wanted Oct 3) and "SO-000020" (wanted Oct 2)
- **When** warehouse staff opens Pick
- **Then** "SO-000020" is listed before "SO-000021"



#### Scenario: Worker picks an order with a short line

- **Given** "aruiz" is picking "SO-000020" with 3 cases of "CH-1001" and 6 each of "CH-1002"
- **When** "aruiz" enters 2 cases for "CH-1001" and 6 each for "CH-1002" and finishes
- **Then** "SO-000020" is Picked
- **And** the "CH-1001" line shows picked 2, short 1



#### Scenario: Two workers cannot pick the same order

- **Given** "aruiz" has started picking "SO-000020"
- **When** "jlee" tries to start picking "SO-000020"
- **Then** the system does not allow it and says "aruiz" is already picking it



#### Scenario: Order with nothing picked is cancelled

- **Given** "SO-000023" has one line of 2 cases of "CH-1005"
- **When** the worker enters 0 picked and finishes
- **Then** "SO-000023" is Cancelled with reason "Nothing picked"



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Customer Order, Customer Order Line | [Feature 12 — Customer Order Entry](feature-12-customer-order-entry.md) | Updates | Saves picked quantities and sets status Picked (or Cancelled with reason "Nothing picked"). |
| Inventory Record | [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md) | Reads | Locations that hold each item. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /pick-list` | List Released orders for the worker's warehouse, oldest requested date first. | Manager, Warehouse Staff | 200 | — | US-13.1 |
| 2 | `POST /customer-orders/{orderId}/pick/start` | Start picking. Marks the order as being picked by this worker. | Manager, Warehouse Staff | 200 | 404 NOT_FOUND, 409 WRONG_STATUS (not Released), 409 IN_USE (another worker is picking it; the message names them) | US-13.1 |
| 3 | `GET /customer-orders/{orderId}/pick` | Get the pick lines sorted by aisle, slot and bin. | Manager, Warehouse Staff | 200 | 404 NOT_FOUND | US-13.1 |
| 4 | `POST /customer-orders/{orderId}/pick/finish` | Finish with a picked quantity for every line. Sets Picked, or Cancelled with reason "Nothing picked". | Manager, Warehouse Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS | US-13.1 |

**Request and response notes**

- Body for finish: `lines` (list of `lineId`, `pickedQuantity` from 0 to the ordered quantity, `locationId`).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 12 — Customer Order Entry: `getOrder(orderId)` and `savePick(orderId, lines)`.
- Feature 9 — Inventory Maintenance: `locationsForItem(itemId, warehouseId)`.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-13.1 | Pick List | Desktop | Choose the next Released order to pick. | [E6 Fulfillment](../docs/ui/images/37-Fulfillment.png) | US-13.1 |
| SCR-13.2 | Pick Order | Desktop | Walk the aisles in location order and record what was picked. | [E7 Picking scanner](../docs/ui/images/38-Picking-scanner.png)<br>[E8 Picking complete](../docs/ui/images/39-Picking-complete.png) | US-13.1 |

### SCR-13.1 — Pick List

#### Fulfillment Screen

![Fulfillment Screen](../docs/ui/images/37-Fulfillment.png)

### SCR-13.2 — Pick Order

#### Picking scanner Screen

![Picking scanner Screen](../docs/ui/images/38-Picking-scanner.png)

#### Picking complete Screen

![Picking complete Screen](../docs/ui/images/39-Picking-complete.png)
