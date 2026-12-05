# Feature: Supplier Order Receiving

**Feature ID:** 11\
**Branch pattern:** `feature/11-supplier-order-receiving`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Check in supplier deliveries when they arrive.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md); [Feature 16 — Inventory Adjustment](feature-16-inventory-adjustment.md)

---

## User Stories

### US-11.1: Receive a supplier delivery

**As a** warehouse staff member
**I want to** type in the PO number from the delivery paperwork, scan each item and enter how many cases came, see what is different from the order, and then finish receiving
**So that** stock on hand matches what actually arrived\
**Priority:** P1\
**Independent test:** Receive 4 of 4 cases on one line and 1 of 2 on another; on hand goes up by what came and the order is Received\
**Acceptance Scenarios:** see ### US-11.1 under Gherkin AC

---

## Functional Requirements

- **FR-001:** Only Sent orders for the worker's warehouse can be received. The worker finds the order by typing the PO number from the delivery paperwork.
- **FR-002:** The worker scans or types each item and enters the number of cases (default 1 each scan; scanning the same item again adds to it).
- **FR-003:** When the worker selects Done, the system MUST show each line with ordered, received, and difference. The worker checks each difference, can fix a count, and chooses the **location** for each line before finishing. Lines never scanned count as 0 received.
- **FR-004:** Finishing MUST: add the received units to on hand at the chosen location (Feature 16), take the whole order off "on order", and set status Received. It happens all at once or not at all.
- **FR-005:** An order is received **one time only**. Mistakes after that are fixed with an inventory adjustment (Feature 16).
- **FR-006:** Scanning an item that is not on the order MUST show "Not on this order" and not add it.
- **FR-007:** Manager and Warehouse Staff MAY receive.

---

## Assumptions

- **A-1:** Suppliers deliver each order in one trip.
- **A-2:** Received goods are put in a location the worker chooses before finishing.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Receiving an order that is not Sent. | Rejected as an invalid status transition (409 Conflict). | FR-001 |
| EC-2 | Receiving the same order twice. | Rejected as an invalid status transition (409 Conflict). | FR-005 |
| EC-3 | Finishing with a line that has no location. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** After receiving, on hand went up by exactly what was received.

---

## Key Entities

- **Supplier Order** — An order to one supplier for one warehouse (also called a PO)
- **Supplier Order Line** — One item and number of cases on a supplier order

---

## Data Model Requirements

### `supplier_orders` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing order from Feature 10 |
| `poNumber` | STRING | Used to find the order |
| `status` | STRING(20) | Set to `Received` once, in the same transaction as the on hand update |

### `supplier_order_lines` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing line from Feature 10 |
| `receivedCases` | INTEGER | 0 or more; default 0 for lines never scanned |
| `locationId` | INTEGER FK | Required to finish, references `locations.id` |

---

## Gherkin AC

### US-11.1 — Receive a supplier delivery



#### Scenario: Worker receives a complete delivery

- **Given** Sent order "PO-000118" has 4 cases of "CH-1001" (24 per case)
- **And** "CH-1001" in "WH1" has 10 on hand and 96 on order
- **When** the worker enters "PO-000118", scans "CH-1001" and enters 4 cases, selects Done, chooses location "A1-03-B", and finishes
- **Then** "CH-1001" has 106 on hand and 0 on order
- **And** "PO-000118" is Received



#### Scenario: Worker sees differences before finishing

- **Given** "PO-000122" ordered 4 cases of "CH-1001" and 3 cases of "CH-1003"
- **When** the worker scans 4 cases of "CH-1001" and 5 cases of "CH-1003" and selects Done
- **Then** the system shows "CH-1001" difference 0 and "CH-1003" difference +2



#### Scenario: Short delivery can cause a new reorder

- **Given** Sent order "PO-000121" has 5 cases of "CH-1002" (12 per case)
- **And** "CH-1002" has min 50, max 100, on hand 0, and nothing committed
- **When** the worker receives only 2 cases and finishes
- **Then** "CH-1002" has 24 on hand
- **And** "CH-1002" is added to a new draft order for its supplier



#### Scenario: Item not on the order is refused

- **Given** the worker is receiving "PO-000118"
- **When** the worker scans "AU-3003", which is not on that order
- **Then** the system shows "Not on this order"



#### Scenario: An order cannot be received twice

- **Given** "PO-000118" is Received
- **When** a worker tries to receive it again
- **Then** the system does not allow it and says why



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Supplier Order | [Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md) | Updates | Sets status Received. Supplier orders belong to one warehouse. Non-managers only see their own warehouse's orders. |
| Stock History Entry | [Feature 16 — Inventory Adjustment](feature-16-inventory-adjustment.md) | Creates (via owner) | Received units are added to on hand as a Received history entry. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /receiving/orders?poNumber=` | Find a Sent order for the worker's warehouse by PO number. | Manager, Warehouse Staff | 200 | 404 NOT_FOUND, 409 WRONG_STATUS (not Sent) | US-11.1 |
| 2 | `POST /receiving/orders/{orderId}/scans` | Add a scanned or typed item and cases (default 1). Scanning again adds to it. | Manager, Warehouse Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 IN_USE ("Not on this order") | US-11.1 |
| 3 | `GET /receiving/orders/{orderId}/review` | Get each line with ordered, received and difference. | Manager, Warehouse Staff | 200 | 404 NOT_FOUND | US-11.1 |
| 4 | `POST /receiving/orders/{orderId}/finish` | Finish receiving: final cases and a location for each line. Adds stock, takes the order off on order, and sets it Received. | Manager, Warehouse Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS (already Received) | US-11.1 |

**Request and response notes**

- Body for a scan: `code` (UPC or SKU), `cases`. Body for finish: `lines` (list of `lineId`, `casesReceived`, `locationId`).
- Finish runs in one transaction ([NFR-D1](../docs/nfr/nfr.md)). An order can be received one time only.

**Calls to other features (internal service calls, not public endpoints)**

- Feature 10 — Supplier Order Creation: `getOrder(orderId)` and `markReceived(orderId)`.
- Feature 6 — Item Maintenance: `findByCode(code)`.
- Feature 16 — Inventory Adjustment: `postReceivedEntry(...)` for each line.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-11.1 | Receive – Enter PO Number | Desktop | Find the Sent order from the delivery paperwork. | [B3 Expected deliveries](../docs/ui/images/02-Expected-deliveries.png)<br>[B4 Truck check-in](../docs/ui/images/03-Truck-check-in.png)<br>[B5 Bill of lading](../docs/ui/images/01-Bill-of-lading.png)<br>[B5b PO matching](../docs/ui/images/04-Po-matching.png) | US-11.1 |
| SCR-11.2 | Receive – Scan Items | Desktop | Scan each item and enter cases. | [B6 Receiving scanner](../docs/ui/images/05-Receiving-scanner.png)<br>[B6b Receiving scanner complete](../docs/ui/images/06-Receiving-scanner-complete.png)<br>[C4 Putaway scanner](../docs/ui/images/12-Putaway-scanner.png) | US-11.1 |
| SCR-11.3 | Receive – Review Differences | Desktop | Check ordered against received, choose locations, and finish. | [B7 Receiving summary](../docs/ui/images/07-Receiving-summary.png)<br>[B8 Goods receipt posted](../docs/ui/images/08-Goods-receipt-posted.png)<br>[C1 Inspection and discrepancies](../docs/ui/images/09-Inspection-and-discrepancies.png)<br>[C2 Discrepancy detail](../docs/ui/images/10-Discrepancy-detail.png)<br>[C3 Putaway queue](../docs/ui/images/11-Putaway-queue.png)<br>[C5 Putaway complete](../docs/ui/images/13-Putaway-complete.png) | US-11.1 |

### SCR-11.1 — Receive – Enter PO Number

#### Expected deliveries Screen

![Expected deliveries Screen](../docs/ui/images/02-Expected-deliveries.png)

#### Truck check-in Screen

![Truck check-in Screen](../docs/ui/images/03-Truck-check-in.png)

#### Bill of lading Screen

![Bill of lading Screen](../docs/ui/images/01-Bill-of-lading.png)

#### PO matching Screen

![PO matching Screen](../docs/ui/images/04-Po-matching.png)

### SCR-11.2 — Receive – Scan Items

#### Receiving scanner Screen

![Receiving scanner Screen](../docs/ui/images/05-Receiving-scanner.png)

#### Receiving scanner complete Screen

![Receiving scanner complete Screen](../docs/ui/images/06-Receiving-scanner-complete.png)

#### Putaway scanner Screen

![Putaway scanner Screen](../docs/ui/images/12-Putaway-scanner.png)

### SCR-11.3 — Receive – Review Differences

#### Receiving summary Screen

![Receiving summary Screen](../docs/ui/images/07-Receiving-summary.png)

#### Goods receipt posted Screen

![Goods receipt posted Screen](../docs/ui/images/08-Goods-receipt-posted.png)

#### Inspection and discrepancies Screen

![Inspection and discrepancies Screen](../docs/ui/images/09-Inspection-and-discrepancies.png)

#### Discrepancy detail Screen

![Discrepancy detail Screen](../docs/ui/images/10-Discrepancy-detail.png)

#### Putaway queue Screen

![Putaway queue Screen](../docs/ui/images/11-Putaway-queue.png)

#### Putaway complete Screen

![Putaway complete Screen](../docs/ui/images/13-Putaway-complete.png)
