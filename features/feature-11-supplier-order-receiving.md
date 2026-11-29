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

**As a** warehouse staff member\
**I want to** type in the PO number from the delivery paperwork, scan each item and enter how many cases came, see what is different from the order, and then finish receiving\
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
| EC-1 | Receiving an order that is not Sent. | Wrong status error. | FR-001 |
| EC-2 | Receiving the same order twice. | Wrong status error. | FR-005 |
| EC-3 | Finishing with a line that has no location. | Validation error. | FR-003 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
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
| `poNumber` | STRING | Used to find the order; must be `Sent` and for the worker's warehouse |
| `status` | STRING(20) | Set to `Received` once, in the same transaction as the on hand update |

### `supplier_order_lines` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing line from Feature 10 |
| `receivedCases` | INTEGER | 0 or more; default 0 for lines never scanned; set when receiving finishes |
| `locationId` | INTEGER FK | Required to finish, references `locations.id`; where the received units are put |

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
- **Then** the system gives a wrong status error



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Supplier Order | [Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md) | Updates | Sets status Received. Supplier orders belong to one warehouse. Non-managers only see their own warehouse's orders. |
| Stock History Entry | [Feature 16 — Inventory Adjustment](feature-16-inventory-adjustment.md) | Creates (via owner) | Received units are added to on hand as a Received history entry. |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-11.1 | Receive – Enter PO Number | Desktop | Find the Sent order from the delivery paperwork. | [B3 Expected deliveries](../docs/ui/images/02-Expected-deliveries.png)<br>[B4 Truck check-in](../docs/ui/images/03-Truck-check-in.png)<br>[B5 Bill of lading](../docs/ui/images/01-Bill-of-lading.png)<br>[B5b PO matching](../docs/ui/images/04-Po-matching.png) | US-11.1 |
| SCR-11.2 | Receive – Scan Items | Desktop | Scan each item and enter cases. | [B6 Receiving scanner](../docs/ui/images/05-Receiving-scanner.png)<br>[B6b Receiving scanner complete](../docs/ui/images/06-Receiving-scanner-complete.png)<br>[C4 Putaway scanner](../docs/ui/images/12-Putaway-scanner.png) | US-11.1 |
| SCR-11.3 | Receive – Review Differences | Desktop | Check ordered against received, choose locations, and finish. | [B7 Receiving summary](../docs/ui/images/07-Receiving-summary.png)<br>[B8 Goods receipt posted](../docs/ui/images/08-Goods-receipt-posted.png)<br>[C1 Inspection and discrepancies](../docs/ui/images/09-Inspection-and-discrepancies.png)<br>[C2 Discrepancy detail](../docs/ui/images/10-Discrepancy-detail.png)<br>[C3 Putaway queue](../docs/ui/images/11-Putaway-queue.png)<br>[C5 Putaway complete](../docs/ui/images/13-Putaway-complete.png) | US-11.1 |

### SCR-11.1 — Receive – Enter PO Number

**Device:** Desktop. **Purpose:** Find the Sent order from the delivery paperwork.

- Field: PO number.
- Only Sent orders for the worker's warehouse.

#### Expected deliveries Screen

![Expected deliveries Screen](../docs/ui/images/02-Expected-deliveries.png)

#### Truck check-in Screen

![Truck check-in Screen](../docs/ui/images/03-Truck-check-in.png)

#### Bill of lading Screen

![Bill of lading Screen](../docs/ui/images/01-Bill-of-lading.png)

#### PO matching Screen

![PO matching Screen](../docs/ui/images/04-Po-matching.png)

### SCR-11.2 — Receive – Scan Items

**Device:** Desktop. **Purpose:** Scan each item and enter cases.

- Scan field; Cases (default 1, a repeat scan adds).
- Message: "Not on this order".
- Buttons: Done.

#### Receiving scanner Screen

![Receiving scanner Screen](../docs/ui/images/05-Receiving-scanner.png)

#### Receiving scanner complete Screen

![Receiving scanner complete Screen](../docs/ui/images/06-Receiving-scanner-complete.png)

#### Putaway scanner Screen

![Putaway scanner Screen](../docs/ui/images/12-Putaway-scanner.png)

### SCR-11.3 — Receive – Review Differences

**Device:** Desktop. **Purpose:** Check ordered against received, choose locations, and finish.

- Lines: Ordered, Received, Difference, Location.
- Fix a count before finishing.
- Buttons: Finish, Back.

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
