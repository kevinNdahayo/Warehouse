# Feature: Inventory Maintenance

**Feature ID:** 9\
**Branch pattern:** `feature/09-inventory-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Stock each item in warehouse locations and keep its min and max right (with suggestions based on how fast it sells).\
**Depends on:** [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md); [Feature 6 — Item Maintenance](feature-06-item-maintenance.md)

---

## User Stories

### US-9.1: Stock an item in a warehouse

**As a** manager
**I want to** stock an item in a warehouse location with its starting quantity, and set the item's min and max
**So that** the system tracks it there and reorders it when it gets low\
**Priority:** P1\
**Independent test:** Stock "CH-1001" in location "A1-03-B" of "WH1" with 40 on hand, min 15, max 50; it shows 40 on hand\
**Acceptance Scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Change min and max inventory

**As a** manager
**I want to** change an item's min and max
**So that** reorder levels match how fast it sells\
**Priority:** P1\
**Independent test:** Change the min and max for an item and save; the new values are shown, and if stock is now below min, the item is added to its supplier's draft order\
**Acceptance Scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Get suggested min and max

**As a** manager
**I want** the system to suggest min and max from how many units stores ordered in the last 60 days
**So that** I can keep reorder levels right without doing the math for 10,000 items\
**Priority:** P2\
**Independent test:** 900 units ordered in 60 days with settings 14/60 days suggests min 210 and max 900\
**Acceptance Scenarios:** see ### US-9.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** There MUST be one inventory record per item per location, with the **quantity** at that location. An item's **on hand** in a warehouse = the total of its inventory records in that warehouse's locations. **Min** and **max** are stored on the item (Feature 6). All are counted in single units.
- **FR-002:** Stocking the same item twice in one location MUST give a duplicate error. The same item MAY be stocked in more than one location.
- **FR-003:** Min and max MUST be whole numbers where 0 ≤ min ≤ max and max is at least 1.
- **FR-004:** Stocking an item MUST save the starting quantity (0 or more) as the first history entry.
- **FR-005:** Any change to min or max MUST make the system check right away whether the item needs to be reordered (Feature 10 FR-008).
- **FR-006:** **Demand** = units ordered by stores for that item and warehouse in the last 60 days. Orders cancelled by office staff do not count. Orders cancelled because "Nothing picked" DO count (that was real demand we could not fill).
- **FR-007:** **Per day** = demand ÷ 60. **Suggested min** = per day × min days of stock (Feature 3), rounded up. **Suggested max** = per day × max days of stock, rounded up (and always at least suggested min + 1).
- **FR-008:** Items with no demand show "No recent demand" and no suggestion.
- **FR-009:** The manager MAY accept one suggestion or a checked group. Accepting works like changing min/max by hand.
- **FR-010:** Manager MAY stock items, change min/max, and accept suggestions.

---

## Assumptions

- **A-1:** Min and max are set on the item, so the same min and max apply in every warehouse that stocks it. Suggestions use the demand and settings of the warehouse being viewed.
- **A-2:** The 60-day window matches "we keep about 2 months of inventory".
- **A-3:** Removing an item from a warehouse is not in this version.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Min bigger than max. | Validation error. | FR-003 |
| EC-2 | Stocking an item in a location where it is already stocked. | Duplicate error. | FR-002 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.

---

## Key Entities

- **Inventory Record** — One item in one location, with its quantity
- **Min/Max Suggestion** — A suggested min and max worked out from recent demand

---

## Data Model Requirements

Min/max suggestions are calculated when the screen opens and are not stored.

### `inventory` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `locationId` | INTEGER FK | Required, references `locations.id` |
| `itemId` | INTEGER FK | Required, references `items.id`; `locationId` + `itemId` is unique |
| `quantity` | INTEGER | Required, 0 or more; set from the starting quantity, then changed only through Feature 16 history entries |

### `items` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing item from Feature 6 |
| `min` | INTEGER | Required, 0 or more, not more than `max` |
| `max` | INTEGER | Required, at least 1 |

---

## Gherkin AC

### US-9.1 — Stock an item in a warehouse



#### Scenario: Manager stocks an item with good levels

- **Given** "CH-1001" is not stocked in "WH1"
- **When** the manager stocks it in location "A1-03-B" with starting quantity 40, min 15, and max 50
- **Then** the record is saved with 40 on hand
- **And** the history shows one Starting entry of 40



#### Scenario: Record is not saved when min is bigger than max

- **Given** "CH-1001" is not stocked in "WH1"
- **When** the manager stocks it with min 60 and max 50
- **Then** the system gives a validation error



#### Scenario: Stocking the same item twice is rejected

- **Given** "CH-1001" is already stocked in location "A1-03-B" of "WH1"
- **When** the manager stocks "CH-1001" in location "A1-03-B" again
- **Then** the system gives a duplicate error



#### Scenario: Item is stocked in a second location

- **Given** "CH-1001" has 40 in location "A1-03-B" of "WH1"
- **When** the manager stocks it in location "B2-01-A" with starting quantity 10
- **Then** "CH-1001" shows 50 on hand in "WH1"
- **And** both locations are listed with their quantities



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
| Inventory Record | This feature (Feature 9) | Owns | Inventory belongs to one warehouse through its location. Non-managers only see their own warehouse. Quantities change after stocking only in Feature 16. |
| Item (min, max) | [Feature 6 — Item Maintenance](feature-06-item-maintenance.md) | Updates (via owner) | Min and max are stored on the item. |
| Location | [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md) | Reads | The location an item is stocked in. |
| Customer Order | [Feature 12 — Store Order Entry](feature-12-store-order-entry.md) | Reads | Demand for suggestions comes from store orders. |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-9.1 | Stock an Item | Desktop | Stock an item in a location with its starting quantity and min/max. | [Q5 Stock an item](../docs/ui/images/19-Stock-an-item.png) | US-9.1 |
| SCR-9.2 | Change Min/Max | Desktop | Change an item's min and max. | [G6 Replenishment rule EWH-001](../docs/ui/images/22-Replenishment-rule-ewh-001.png) | US-9.2 |
| SCR-9.3 | Min/Max Suggestions | Desktop | Review suggested min and max and accept them. | [G2 Replenishment EWH-001](../docs/ui/images/21-Replenishment-ewh-001.png) | US-9.3 |

### SCR-9.1 — Stock an Item

**Device:** Desktop. **Purpose:** Stock an item in a location with its starting quantity and min/max.

- Fields: Item, Location (aisle, slot, bin), Starting quantity, Min, Max.
- Errors: min bigger than max, already stocked in that location.
- Buttons: Save, Cancel.

#### Stock an item Screen

![Stock an item Screen](../docs/ui/images/19-Stock-an-item.png)

### SCR-9.2 — Change Min/Max

**Device:** Desktop. **Purpose:** Change an item's min and max.

- Fields: Min, Max.
- Buttons: Save, Cancel.

#### Replenishment rule EWH-001 Screen

![Replenishment rule EWH-001 Screen](../docs/ui/images/22-Replenishment-rule-ewh-001.png)

### SCR-9.3 — Min/Max Suggestions

**Device:** Desktop. **Purpose:** Review suggested min and max and accept them.

- Table columns: Item, Per day, Current min/max, Suggested min/max.
- "No recent demand" for items with no demand.
- Buttons: Accept, Accept checked.

#### Replenishment EWH-001 Screen

![Replenishment EWH-001 Screen](../docs/ui/images/21-Replenishment-ewh-001.png)
