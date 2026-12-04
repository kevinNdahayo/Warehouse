# Feature: Inventory Adjustment

**Feature ID:** 16\
**Branch pattern:** `feature/16-inventory-adjustment`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Fix stock counts and keep a history of every change.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md)

---

## User Stories

### US-16.1: Update stock / inventory

**As a** warehouse staff member
**I want to** add or take away units at a location with a reason (damaged, lost, found, count fix, other)
**So that** the system matches what is really on the shelf\
**Priority:** P1\
**Independent test:** Take away 3 as Damaged; on hand goes down by 3 and the history shows it\
**Acceptance Scenarios:** see ### US-16.1 under Gherkin AC

### US-16.2: Count an item

**As a** warehouse staff member
**I want to** type in how many I counted in a location and let the system work out the difference
**So that** I don't have to do the math myself\
**Priority:** P2\
**Independent test:** System says 40, I count 37; the system posts a -3 "count fix" adjustment\
**Acceptance Scenarios:** see ### US-16.2 under Gherkin AC

### US-16.3: See stock and its history

**As an** employee
**I want to** see on hand (in total and by location), on order, available, min, and max, and every change that happened
**So that** I can answer "how many do we have, and what happened to them?"\
**Priority:** P1\
**Independent test:** After two adjustments, the history shows both with the running total\
**Acceptance Scenarios:** see ### US-16.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** For each record the system MUST show:
  - **on hand** — units on the shelves, in total and for each location
  - **on order** — units on open supplier orders (Feature 10)
  - **committed** — units promised to customers but not shipped yet (Feature 12)
  - **available = on hand + on order − committed**
  - **below min** — yes if available < min
- **FR-002:** Any change to on hand, on order, or committed MUST make the system check right away whether the item needs to be reordered (Feature 10 FR-008).
- **FR-003:** On hand only changes through a history entry. Nobody types over the on hand number directly.
- **FR-004:** An adjustment is made for one location. It MUST have a quantity (not 0, plus or minus), a reason (Count Fix, Damaged, Lost, Found, Other), and a note if the reason is Other.
- **FR-005:** An adjustment MUST NOT make the quantity at that location go below 0.
- **FR-006:** **Count** lets the worker enter the counted number for one location. The system posts a Count Fix adjustment for the difference. If the count matches, nothing is posted.
- **FR-007:** Every history entry MUST save: type (Starting, Adjustment, Received, Shipped), location, quantity, new quantity at that location, date and time, employee, reason or note, and the order number when there is one. History entries can never be changed or deleted.
- **FR-008:** Manager and Warehouse Staff MAY adjust and count. Manager, Office Staff, and Warehouse Staff MAY view stock and history for their warehouse.

---

## Assumptions

- **A-1:** Stock is tracked by location (aisle, slot, bin).
- **A-2:** Products do not expire, so no lot numbers or FIFO/LIFO.
- **A-3:** Until Features 10 and 12 are built, on order and committed are always 0.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Adjustment of 0. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-2 | Adjustment that would make on hand negative. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-3 | Reason Other with no note. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-4 | Count that equals on hand. | No adjustment is posted. | FR-006 |
| EC-5 | Office staff tries to adjust. | Access denied (403 Forbidden). | FR-008 |
| EC-6 | Warehouse staff opens another warehouse's stock. | Returns 404 Not Found. | FR-008 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** For every record, on hand equals the sum of its history entries.
- **SC-3:** On hand is never negative.

---

## Key Entities

- **Inventory Record** — One item in one location, with its quantity
- **Stock History Entry** — One change to the quantity at a location (starting, adjustment, received, shipped)

---

## Data Model Requirements

### `stock_history_entries` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `inventoryId` | INTEGER FK | Required, references `inventory.id` |
| `type` | STRING(20) | Required; one of `Starting`, `Adjustment`, `Received`, `Shipped` |
| `quantity` | INTEGER | Required; not 0 for `Adjustment` |
| `newQuantity` | INTEGER | Required, 0 or more |
| `createdAt` | DATE | Required |
| `userId` | INTEGER FK | Required, references `users.id` |
| `reason` | STRING(20) | Required for `Adjustment`; one of `Count Fix`, `Damaged`, `Lost`, `Found`, `Other` |
| `note` | STRING | Required when `reason` is `Other` |
| `orderNumber` | STRING | Optional |

---

## Gherkin AC

### US-16.1 — Update stock / inventory



#### Scenario: Worker records damaged units

- **Given** "CH-1001" in "WH1" has 40 on hand
- **When** warehouse staff from "WH1" takes away 3 from location "A1-03-B" with reason "Damaged"
- **Then** on hand is 37
- **And** the history shows -3, "Damaged", and who did it



#### Scenario: Adjustment cannot make on hand negative

- **Given** "CH-1001" in "WH1" has 2 on hand
- **When** the worker takes away 5
- **Then** the system does not save it and shows what to fix
- **And** on hand stays 2



#### Scenario: Reason Other needs a note

- **Given** a worker is adjusting "CH-1001"
- **When** the worker adds 4 with reason "Other" and no note
- **Then** the system does not save it and shows what to fix



#### Scenario: Office staff cannot adjust stock

- **Given** office staff is logged in
- **When** the employee tries to adjust stock
- **Then** the system says they are not allowed



### US-16.2 — Count an item



#### Scenario: Count lower than the system posts a count fix

- **Given** "CH-1001" in "WH1" has 40 on hand
- **When** the worker counts 37 in location "A1-03-B" and saves
- **Then** on hand is 37
- **And** the history shows -3 with reason "Count Fix"



#### Scenario: Count that matches posts nothing

- **Given** "CH-1001" in "WH1" has 40 on hand
- **When** the worker counts 40 and saves
- **Then** no history entry is added



### US-16.3 — See stock and its history



#### Scenario: Available is worked out

- **Given** "CH-1001" in "WH1" has 30 on hand, 24 on order, and 10 committed
- **When** an employee views it
- **Then** available is 44



#### Scenario: Stock is shown by location

- **Given** "CH-1001" in "WH1" has 40 in location "A1-03-B" and 10 in location "B2-01-A"
- **When** an employee views it
- **Then** on hand is 50
- **And** both locations are listed with their quantities



#### Scenario: Below-min items are flagged

- **Given** "CH-1001" in "WH1" has available 12 and min 15
- **When** an employee lists stock with "Below min only"
- **Then** "CH-1001" is listed and marked below min



#### Scenario: History shows every change with a running total

- **Given** "CH-1001" in "WH1" started at 40, then -3, then +5
- **When** an employee views its history
- **Then** three entries are listed with totals 40, 37, and 42



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Stock History Entry | This feature (Feature 16) | Owns | History belongs to one warehouse, records who made each change, and cannot be edited. |
| Inventory Record | [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md) | Updates | Quantities only change through a history entry. Non-managers only see their own warehouse. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /stock` | List stock for a warehouse: on hand, on order, committed, available and below min. Query: `warehouseId`, `itemId`, `search`. | Manager, Office Staff, Warehouse Staff | 200 | — | US-16.3 |
| 2 | `GET /inventory-records/{recordId}/history` | Get the history entries for one record, newest first. | Manager, Office Staff, Warehouse Staff | 200 | 404 NOT_FOUND | US-16.3 |
| 3 | `POST /inventory-records/{recordId}/adjustments` | Post an adjustment: quantity (plus or minus, not 0), reason and note. | Manager, Warehouse Staff | 201 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 NOT_ENOUGH_STOCK (below 0) | US-16.1 |
| 4 | `POST /inventory-records/{recordId}/counts` | Enter a counted quantity. Posts a Count Fix for the difference, or nothing if it matches. | Manager, Warehouse Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND | US-16.2 |

**Request and response notes**

- Body for an adjustment: `quantity`, `reason` (`Count Fix`, `Damaged`, `Lost`, `Found`, `Other`), `note` (required for Other). Body for a count: `countedQuantity`.
- History entries cannot be changed or deleted, so there is no PUT or DELETE ([ADR-005](../docs/adr/0005-stock-history-entries.md)).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 10 — Supplier Order Creation: `onOrder(itemId, warehouseId)` and `checkReorder(itemId, warehouseId)` after each change.
- Feature 12 — Customer Order Entry: `committed(itemId, warehouseId)`.
- Other features post Starting, Received and Shipped entries through this feature's stock service.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-16.1 | Stock | Desktop | List stock with the numbers and a below-min filter. | [F1 Inventory](../docs/ui/images/14-Inventory.png) | US-16.3 |
| SCR-16.2 | Stock Item – History | Desktop | Show one item's numbers, locations, and history. | [F2 Stock movements](../docs/ui/images/15-Stock-movements.png) | US-16.3 |
| SCR-16.3 | Adjust Stock | Desktop | Add or take away units at a location with a reason. | [Q6 Adjust stock](../docs/ui/images/16-Adjust-stock.png) | US-16.1 |
| SCR-16.4 | Count Item | Desktop | Enter the counted quantity for a location. | [F4 Transfers and cycle counts](../docs/ui/images/17-Transfers-and-cycle-counts.png) | US-16.2 |

### SCR-16.1 — Stock

#### Inventory Screen

![Inventory Screen](../docs/ui/images/14-Inventory.png)

### SCR-16.2 — Stock Item – History

#### Stock movements Screen

![Stock movements Screen](../docs/ui/images/15-Stock-movements.png)

### SCR-16.3 — Adjust Stock

#### Adjust stock Screen

![Adjust stock Screen](../docs/ui/images/16-Adjust-stock.png)

### SCR-16.4 — Count Item

#### Transfers and cycle counts Screen

![Transfers and cycle counts Screen](../docs/ui/images/17-Transfers-and-cycle-counts.png)
