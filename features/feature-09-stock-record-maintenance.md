# Feature: Stock Record Maintenance

**Feature ID:** 9
**Branch pattern:** `feature/09-stock-record-maintenance`
**Status:** Draft
**Created:** 2026-09-28
**Input:** Stock each item in each warehouse and keep its min and max right (with suggestions based on how fast it sells).
**Depends on:** [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md); [Feature 6 — Item Maintenance](feature-06-item-maintenance.md)

---

## User Stories

### US-9.1: Stock an item in a warehouse

**As a** manager
**I want to** add an item to a warehouse with its starting quantity, min, and max
**So that** the system tracks it there and reorders it when it gets low
**Priority:** P1
**Independent test:** Stock "CH-1001" in "WH1" with 40 on hand, min 15, max 50; it shows 40 on hand
**Acceptance Scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Change min and max inventory

**As a** manager
**I want to** change an item's min and max in a warehouse
**So that** reorder levels match how fast it sells
**Priority:** P1
**Independent test:** Change min and max; the new values are shown and the reorder check runs
**Acceptance Scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Get suggested min and max

**As a** manager
**I want** the system to suggest min and max from how many units stores ordered in the last 60 days
**So that** I can keep reorder levels right without doing the math for 10,000 items
**Priority:** P2
**Independent test:** 900 units ordered in 60 days with settings 14/60 days suggests min 210 and max 900
**Acceptance Scenarios:** see ### US-9.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** There MUST be one stock record per item per warehouse, with **on hand**, **min**, and **max**, all counted in single units.
- **FR-002:** Stocking the same item twice in one warehouse MUST give a duplicate error.
- **FR-003:** Min and max MUST be whole numbers where 0 ≤ min ≤ max and max is at least 1.
- **FR-004:** Stocking an item MUST save the starting quantity (0 or more) as the first history entry.
- **FR-005:** Any change to min or max MUST trigger the reorder check in Feature 10.
- **FR-006:** **Demand** = units ordered by stores for that item and warehouse in the last 60 days. Orders cancelled by office staff do not count. Orders cancelled because "Nothing picked" DO count (that was real demand we could not fill).
- **FR-007:** **Per day** = demand ÷ 60. **Suggested min** = per day × min days of stock (Feature 3), rounded up. **Suggested max** = per day × max days of stock, rounded up (and always at least suggested min + 1).
- **FR-008:** Items with no demand show "No recent demand" and no suggestion.
- **FR-009:** The manager MAY accept one suggestion or a checked group. Accepting works like changing min/max by hand.
- **FR-010:** Manager MAY stock items, change min/max, and accept suggestions.

---

## Assumptions

- **A-1:** The 60-day window matches "we keep about 2 months of inventory".
- **A-2:** Removing an item from a warehouse is not in this version.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Min bigger than max. | Validation error. | FR-003 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.

---

## Key Entities

- **Stock Record** — One item in one warehouse, with on hand, min, and max
- **Min/Max Suggestion** — A suggested min and max worked out from recent demand

---

## Data Model Requirements

Min/max suggestions are calculated when the screen opens and are not stored.

### `stock_records` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required, references `items.id` |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id`; `itemId` + `warehouseId` is unique |
| `onHand` | INTEGER | Required, 0 or more; set from the starting quantity, then changed only through Feature 16 history entries |
| `min` | INTEGER | Required, 0 or more, not more than `max` |
| `max` | INTEGER | Required, at least 1 |

---

## Gherkin AC

### US-9.1 — Stock an item in a warehouse



#### Scenario: Manager stocks an item with good levels

- **Given** "CH-1001" is not stocked in "WH1"
- **When** the manager stocks it with starting quantity 40, min 15, and max 50
- **Then** the record is saved with 40 on hand
- **And** the history shows one Starting entry of 40



#### Scenario: Record is not saved when min is bigger than max

- **Given** "CH-1001" is not stocked in "WH1"
- **When** the manager stocks it with min 60 and max 50
- **Then** the system gives a validation error



#### Scenario: Stocking the same item twice is rejected

- **Given** "CH-1001" is already stocked in "WH1"
- **When** the manager stocks "CH-1001" in "WH1" again
- **Then** the system gives a duplicate error



### US-9.2 — Change min and max inventory



#### Scenario: Manager changes min and max

- **Given** "CH-1001" in "WH1" has min 15 and max 50
- **When** the manager sets min 20 and max 80
- **Then** the record shows min 20 and max 80
- **And** the reorder check runs for "CH-1001"



### US-9.3 — Get suggested min and max



#### Scenario: Suggestion comes from recent demand

- **Given** "WH1" has min days 14 and max days 60
- **And** stores ordered 900 units of "CH-1001" in "WH1" in the last 60 days
- **When** the manager opens Min/Max Suggestions
- **Then** "CH-1001" shows 15.00 per day, suggested min 210, and suggested max 900



#### Scenario: Orders cancelled for nothing picked still count

- **Given** in the last 60 days "CH-1005" had 60 units on delivered orders, 60 units on an order cancelled as "Nothing picked", and 30 units on an order cancelled by office staff
- **When** the manager opens Min/Max Suggestions
- **Then** "CH-1005" shows 2.00 per day



#### Scenario: Manager accepts a suggestion

- **Given** "CH-1001" has min 15, max 50, and suggested min 210, max 900
- **When** the manager accepts the suggestion
- **Then** "CH-1001" has min 210 and max 900



#### Scenario: Item with no demand has no suggestion

- **Given** "AU-3003" has no store orders in the last 60 days
- **When** the manager opens Min/Max Suggestions
- **Then** "AU-3003" shows "No recent demand"



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Stock Record | This feature (Feature 9) | Owns | Stock records belong to one warehouse. Non-managers only see their own warehouse. On hand changes after stocking are made in Feature 16. |
| Customer Order | [Feature 12 — Store Order Entry](feature-12-store-order-entry.md) | Reads | Demand for suggestions comes from store orders (FR-006). |
