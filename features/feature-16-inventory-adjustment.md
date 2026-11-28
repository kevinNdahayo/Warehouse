# Feature: Inventory Adjustment

**Feature ID:** 16
**Branch pattern:** `feature/16-inventory-adjustment`
**Status:** Draft
**Created:** 2026-09-28
**Input:** Track how many units of each item are in each location, fix counts, and keep a history of every change.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md)

---

## User Stories

### US-16.1: Update stock / inventory

**As a** warehouse staff member
**I want to** add or take away units at a location with a reason (damaged, lost, found, count fix, other)
**So that** the system matches what is really on the shelf
**Priority:** P1
**Independent test:** Take away 3 as Damaged; on hand goes down by 3 and the history shows it
**Acceptance Scenarios:** see ### US-16.1 under Gherkin AC

### US-16.2: Count an item

**As a** warehouse staff member
**I want to** type in how many I counted in a location and let the system work out the difference
**So that** I don't have to do the math myself
**Priority:** P2
**Independent test:** System says 40, I count 37; the system posts a -3 "count fix" adjustment
**Acceptance Scenarios:** see ### US-16.2 under Gherkin AC

### US-16.3: See stock and its history

**As an** employee
**I want to** see on hand (in total and by location), on order, available, min, and max, and every change that happened
**So that** I can answer "how many do we have, and what happened to them?"
**Priority:** P1
**Independent test:** After two adjustments, the history shows both with the running total
**Acceptance Scenarios:** see ### US-16.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** For each record the system MUST show:
  - **on hand** — units on the shelves, in total and for each location
  - **on order** — units on open supplier orders (Feature 10)
  - **committed** — units promised to stores but not shipped yet (Feature 12)
  - **available = on hand + on order − committed**
  - **below min** — yes if available < min
- **FR-002:** Any change to on hand, on order, or committed MUST trigger the reorder check in Feature 10.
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
- **A-3:** Until Feature 10 and Feature 12 are built, on order and committed are 0 (tests can fake them).

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Adjustment of 0. | Validation error. | FR-004 |
| EC-2 | Adjustment that would make on hand negative. | Validation error. | FR-005 |
| EC-3 | Reason Other with no note. | Validation error. | FR-004 |
| EC-4 | Count that equals on hand. | No adjustment is posted. | FR-006 |
| EC-5 | Office staff tries to adjust. | Not allowed error. | FR-008 |
| EC-6 | Warehouse staff opens another warehouse's stock. | Not found error. | FR-008 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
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
| `id` | INTEGER PK | Auto-increment; entries can never be changed or deleted |
| `inventoryId` | INTEGER FK | Required, references `inventory.id` (the item in one location) |
| `type` | STRING(20) | Required; one of `Starting`, `Adjustment`, `Received`, `Shipped` |
| `quantity` | INTEGER | Required; not 0 for `Adjustment` |
| `newQuantity` | INTEGER | Required, 0 or more; the quantity at that location after the change |
| `createdAt` | DATE | Required; saved with the time |
| `userId` | INTEGER FK | Required, references `users.id` |
| `reason` | STRING(20) | Required for `Adjustment`; one of `Count Fix`, `Damaged`, `Lost`, `Found`, `Other` |
| `note` | STRING | Required when `reason` is `Other` |
| `orderNumber` | STRING | Optional; set when the change comes from an order |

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
- **Then** the system gives a validation error
- **And** on hand stays 2



#### Scenario: Reason Other needs a note

- **Given** a worker is adjusting "CH-1001"
- **When** the worker adds 4 with reason "Other" and no note
- **Then** the system gives a validation error



#### Scenario: Office staff cannot adjust stock

- **Given** office staff is logged in
- **When** the employee tries to adjust stock
- **Then** the system gives a not allowed error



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

## Screen Requirements

The screens are on the Figma [Warehouse – Screens page](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=0-1). Each frame link opens the frame.

| Screen | Name | Device | Purpose | Figma frames | Stories |
|---|---|---|---|---|---|
| SCR-16.1 | Stock | Desktop | List stock with the numbers and a below-min filter. | [9.1 Manager](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=22-5100), [9.1o Office Staff](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=38-6943), [9.1w Warehouse Staff](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=38-7194) | US-16.3 |
| SCR-16.2 | Stock Item – History | Desktop | Show one item's numbers, locations, and history. | [9.2 Warehouse Staff](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=22-5380), [9.2m Manager](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=38-7826), [9.2o Office Staff](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=38-7584) | US-16.3 |
| SCR-16.3 | Adjust Stock | Desktop | Add or take away units at a location with a reason. | [9.5](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=22-6139), [9.5m Reason menu](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=38-8297) | US-16.1 |
| SCR-16.4 | Count Item | Desktop | Enter the counted quantity for a location. | [9.6](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=22-6388) | US-16.2 |

### SCR-16.1 — Stock

**Device:** Desktop. **Purpose:** List stock with the numbers and a below-min filter.

- Table columns: Item, On hand, On order, Committed, Available, Min, Max, Below min.
- Filter: Below min only.

### SCR-16.2 — Stock Item – History

**Device:** Desktop. **Purpose:** Show one item's numbers, locations, and history.

- Numbers as on the Stock list; quantity in each location.
- History: Type, Location, Quantity, New quantity, Date and time, Employee, Reason or note, Order #.
- Buttons (Manager, Warehouse Staff): Adjust, Count.

### SCR-16.3 — Adjust Stock

**Device:** Desktop. **Purpose:** Add or take away units at a location with a reason.

- Fields: Location, Quantity (+/-), Reason (Count Fix, Damaged, Lost, Found, Other), Note (required for Other).
- Figma frame has no Location field yet.
- Buttons: Save, Back.

### SCR-16.4 — Count Item

**Device:** Desktop. **Purpose:** Enter the counted quantity for a location.

- Fields: Location, Counted quantity; the system shows the difference.
- Buttons: Save, Back.
