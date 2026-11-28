# Feature: Inventory Adjustment

**Feature ID:** 16
**Branch pattern:** `feature/16-inventory-adjustment`
**Status:** Draft
**Created:** 2026-09-28
**Input:** Track how many units of each item are in each warehouse, fix counts, and keep a history of every change.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 9 — Stock Record Maintenance](feature-09-stock-record-maintenance.md)

---

## User Stories

### US-16.1: Update stock / inventory

**As a** warehouse staff member
**I want to** add or take away units with a reason (damaged, lost, found, count fix, other)
**So that** the system matches what is really on the shelf
**Priority:** P1
**Independent test:** Take away 3 as Damaged; on hand goes down by 3 and the history shows it
**Acceptance Scenarios:** see ### US-16.1 under Gherkin AC

### US-16.2: Count an item

**As a** warehouse staff member
**I want to** type in how many I counted on the shelf and let the system work out the difference
**So that** I don't have to do the math myself
**Priority:** P2
**Independent test:** System says 40, I count 37; the system posts a -3 "count fix" adjustment
**Acceptance Scenarios:** see ### US-16.2 under Gherkin AC

### US-16.3: See stock and its history

**As an** employee
**I want to** see on hand, on order, available, min, and max, and every change that happened
**So that** I can answer "how many do we have, and what happened to them?"
**Priority:** P1
**Independent test:** After two adjustments, the history shows both with the running total
**Acceptance Scenarios:** see ### US-16.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** For each record the system MUST show:
  - **on hand** — units on the shelves
  - **on order** — units on open supplier orders (Feature 10)
  - **committed** — units promised to stores but not shipped yet (Feature 12)
  - **available = on hand + on order − committed**
  - **below min** — yes if available < min
- **FR-002:** Any change to on hand, on order, or committed MUST trigger the reorder check in Feature 10.
- **FR-003:** On hand only changes through a history entry. Nobody types over the on hand number directly.
- **FR-004:** An adjustment MUST have a quantity (not 0, plus or minus), a reason (Count Fix, Damaged, Lost, Found, Other), and a note if the reason is Other.
- **FR-005:** An adjustment MUST NOT make on hand go below 0.
- **FR-006:** **Count** lets the worker enter the counted number. The system posts a Count Fix adjustment for the difference. If the count matches, nothing is posted.
- **FR-007:** Every history entry MUST save: type (Starting, Adjustment, Received, Shipped), quantity, new on hand, date and time, employee, reason or note, and the order number when there is one. History entries can never be changed or deleted.
- **FR-008:** Manager and Warehouse Staff MAY adjust and count. Manager, Office Staff, and Warehouse Staff MAY view stock and history for their warehouse.

---

## Assumptions

- **A-1:** We only track how many, not where on the shelves.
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

- **Stock Record** — One item in one warehouse, with on hand, min, and max
- **Stock History Entry** — One change to on hand (starting, adjustment, received, shipped)

---

## Data Model Requirements

### `stock_history_entries` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment; entries can never be changed or deleted |
| `stockRecordId` | INTEGER FK | Required, references `stock_records.id` |
| `type` | STRING(20) | Required; one of `Starting`, `Adjustment`, `Received`, `Shipped` |
| `quantity` | INTEGER | Required; not 0 for `Adjustment` |
| `newOnHand` | INTEGER | Required, 0 or more |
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
- **When** warehouse staff from "WH1" takes away 3 with reason "Damaged"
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
- **When** the worker counts 37 and saves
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
| Stock Record | [Feature 9 — Stock Record Maintenance](feature-09-stock-record-maintenance.md) | Updates | On hand only changes through a history entry. Non-managers only see their own warehouse. |
