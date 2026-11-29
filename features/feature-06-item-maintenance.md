# Feature: Item Maintenance

**Feature ID:** 6\
**Branch pattern:** `feature/06-item-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Add and edit the Eagle Wholesale Items\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 5 — Supplier Maintenance](feature-05-supplier-maintenance.md)

---

## User Stories

### US-6.1: Add an item

**As an** office staff member
**I want to** add an item with its Stock Keeping Unit (SKU), Universal Product Codes (UPCs), description, prices, case size, and suppliers
**So that** we can stock it, order it from the supplier, and sell it to stores\
**Priority:** P1\
**Independent test:** Add an item with good data; looking up its UPC finds it\
**Acceptance Scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: Edit an item

**As an** office staff member
**I want to** change an item's prices, description, case size, UPCs, or suppliers
**So that** new orders use current information\
**Priority:** P1\
**Independent test:** Change the unit price; the item shows the new price\
**Acceptance Scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Find an item

**As a** warehouse staff member or office staff member
**I want to** find an item by scanning or typing its UPC or SKU, or by searching its description
**So that** I can answer questions and do my work quickly\
**Priority:** P1\
**Independent test:** Scan UPC "012345678905"; item "CH-1001" is shown\
**Acceptance Scenarios:** see ### US-6.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** An item MUST have: **SKU** (our item number, unique, up to 20 letters/numbers), at least **two UPCs**, description, **unit price**, **case price**, **units per case** (1 or more), and at least one **supplier item**.
- **FR-002:** An item MAY have a category: Grocery, Candy, Snacks, Beauty, Auto, or Other.
- **FR-003:** Unit price, case price, and each supplier item's case cost MUST be more than 0.
- **FR-004:** Each UPC MUST be digits only, 12 or 13 digits long, with a correct check digit (the last digit that proves the barcode is valid). Each UPC has a **type** (Unit or Case).
- **FR-005:** A used SKU or UPC MUST give a duplicate error. Missing or bad data MUST give a validation error.
- **FR-006:** A **supplier item** links the item to a saved supplier (Feature 5) and saves that supplier's **item number** and **case cost**. An item MAY have several supplier items, but only one per supplier. Exactly one supplier item is **primary**; automatic reorder uses it (Feature 10).
- **FR-007:** The SKU MUST NOT change after it is saved. UPCs can be added or changed (for example, new packaging), as long as the item keeps at least two.
- **FR-008:** Prices are kept with an **effective date**. Changing a price adds a new price and keeps the old ones. Orders typed in **after** the change use the new price; old order lines keep their price (Feature 12).
- **FR-009:** Units per case MUST NOT be changed while the item is on an open supplier order or an unshipped store order. If someone tries, the system MUST refuse and say the item is on an open order.
- **FR-010:** Find MUST work by exact SKU or any of the item's UPCs (scanned or typed) and by part of the description. The item list shows 50 items per page.
- **FR-011:** Manager and Office Staff MAY add and edit items. Warehouse Staff MAY find and view items.

---

## Assumptions

- **A-1:** The same case size is used for buying from the supplier and selling by the case.
- **A-2:** The case price is set by hand (it can include a small discount); it is not calculated from the unit price.
- **A-3:** A barcode scanner types the UPC like a keyboard, so no special hardware code is needed.
- **A-4:** Removing an item is not in this version.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | UPC with a wrong check digit. | Validation error. | FR-004 |
| EC-2 | Units per case = 0. | Validation error. | FR-001 |
| EC-3 | Supplier that does not exist. | Validation error. | FR-006 |
| EC-4 | Find with a UPC that is not in the system. | Not found error. | FR-010 |
| EC-5 | Search that matches more than 50 items. | Shown on more than one page. | FR-010 |
| EC-6 | Item saved with fewer than two UPCs. | Validation error. | FR-001 |
| EC-7 | Item saved with no supplier item, or with no primary supplier item. | Validation error. | FR-001, FR-006 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
- **SC-2:** Finding an item by UPC or SKU takes under 1 second with 10,000 items.

---

## Key Entities

- **Item** — A product we buy by the case and sell by the case or unit. Comes from one or more suppliers.
- **Item UPC** — One barcode of an item, with its type (Unit or Case)
- **Item Price** — A unit or case price with the date it takes effect
- **Supplier Item** — The link between an item and a supplier, with the supplier's item number and case cost

---

## Data Model Requirements

### `items` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `sku` | STRING(20) | Required, unique; letters/numbers only; cannot change after save |
| `description` | STRING | Required |
| `unitsPerCase` | INTEGER | Required, 1 or more; cannot change while on an open supplier order or unshipped store order |
| `min` | INTEGER | Required, default 0; 0 or more, not more than `max`; set in Feature 9 |
| `max` | INTEGER | Required, default 0; set in Feature 9 (at least 1 once stocked) |
| `category` | STRING(20) | Optional; one of `Grocery`, `Candy`, `Snacks`, `Beauty`, `Auto`, `Other` |

### `item_upcs` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required, references `items.id`; each item has at least two |
| `upcCode` | STRING(13) | Required, unique; digits only, 12 or 13 long, valid check digit |
| `type` | STRING(4) | Required; `Unit` or `Case` |

### `item_prices` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required, references `items.id` |
| `type` | STRING(4) | Required; `Unit` or `Case` |
| `price` | DECIMAL(10,2) | Required, more than 0 |
| `effectiveDate` | DATE | Required; the newest date on or before today is the current price; old rows are kept |

### `supplier_items` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `supplierId` | INTEGER FK | Required, references `suppliers.id` |
| `itemId` | INTEGER FK | Required, references `items.id`; `supplierId` + `itemId` is unique; each item has at least one |
| `number` | STRING | Required; the supplier's item number |
| `cost` | DECIMAL(10,2) | Required, more than 0; case cost from this supplier |
| `isPrimary` | BOOLEAN | Required; exactly one primary supplier item per item |

---

## Gherkin AC

### US-6.1 — Add an item



#### Scenario: Office staff adds an item with good data

- **Given** supplier "S100" exists
- **When** the employee adds SKU "CH-1001", unit UPC "012345678905", case UPC "1001234567894", "Cheddar Chips 2oz", unit price 0.89, case price 19.99, 24 units per case, and primary supplier "S100" with supplier item "F-2231" and case cost 14.40
- **Then** the item is saved
- **And** it shows up in the item list



#### Scenario: Item is not saved with a bad UPC

- **Given** office staff is adding an item
- **When** the employee enters UPC "012345678901"
- **Then** the system shows "UPC is not valid"
- **And** no item is saved



#### Scenario: Item is not saved with only one UPC

- **Given** office staff is adding an item
- **When** the employee enters only the unit UPC "012345678905" and saves
- **Then** the system gives a validation error
- **And** no item is saved



#### Scenario: Item is not saved with zero units per case

- **Given** office staff is adding an item
- **When** the employee enters 0 units per case
- **Then** the system gives a validation error



#### Scenario: Duplicate UPC is rejected

- **Given** an item with UPC "012345678905" exists
- **When** the employee adds another item with UPC "012345678905"
- **Then** the system gives a duplicate error



#### Scenario: Duplicate SKU is rejected

- **Given** an item with SKU "CH-1001" exists
- **When** the employee adds another item with SKU "CH-1001"
- **Then** the system gives a duplicate error



### US-6.2 — Edit an item



#### Scenario: Office staff changes an item's unit price

- **Given** "CH-1001" has unit price 0.89
- **When** the employee changes it to 0.95 and saves
- **Then** "CH-1001" shows unit price 0.95
- **And** the price history keeps unit price 0.89 with its effective date



#### Scenario: Units per case cannot change while the item is on order

- **Given** "CH-1001" is on a Sent supplier order
- **When** the employee changes units per case from 24 to 12
- **Then** the system gives a wrong status error
- **And** units per case stays 24



#### Scenario: Office staff adds a second supplier

- **Given** "CH-1001" has primary supplier "S100"
- **When** the employee adds supplier "S300" with supplier item "X-77" and case cost 15.10
- **Then** "CH-1001" has supplier items for "S100" and "S300"
- **And** "S100" is still the primary supplier



### US-6.3 — Find an item



#### Scenario: Warehouse staff scans a UPC

- **Given** "CH-1001" has UPC "012345678905"
- **When** warehouse staff scans "012345678905" on Find Item
- **Then** "CH-1001" "Cheddar Chips 2oz" is shown



#### Scenario: Warehouse staff scans a case UPC

- **Given** "CH-1001" has case UPC "1001234567894"
- **When** warehouse staff scans "1001234567894" on Find Item
- **Then** "CH-1001" "Cheddar Chips 2oz" is shown



#### Scenario: Item that is not in the system

- **Given** no item has SKU or UPC "999"
- **When** the employee looks up "999"
- **Then** the system gives a not found error



#### Scenario: Search items by description

- **Given** items "Cheddar Chips 2oz" and "Cherry Cola Candy" exist
- **When** the employee searches for "chips"
- **Then** only "Cheddar Chips 2oz" is listed



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Item, Item UPC, Item Price, Supplier Item | This feature (Feature 6) | Owns | Items belong to the company. Every warehouse uses the same item list. |
| Supplier | [Feature 5 — Supplier Maintenance](feature-05-supplier-maintenance.md) | Reads | Each supplier item must refer to a saved supplier (FR-006). |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-6.1 | Items | Desktop | Find items by SKU, UPC, or description. | [D1 Products](../docs/ui/images/47-Products.png) | US-6.3 |
| SCR-6.2 | Add or Edit Item | Desktop | Enter or change an item, its UPCs, prices, and suppliers. | [D2 Product EWH-001](../docs/ui/images/48-Product-ewh-001.png) | US-6.1, US-6.2 |
| SCR-6.3 | Find Item | Desktop | Scan or type a UPC or SKU and show the item. | [M11 Handheld look up](../docs/ui/images/68-Handheld-look-up.png)<br>[M12 Handheld unknown barcode](../docs/ui/images/69-Handheld-unknown-barcode.png) | US-6.3 |

### SCR-6.1 — Items

**Device:** Desktop. **Purpose:** Find items by SKU, UPC, or description.

- Search box: SKU, UPC, or description; 50 items per page.
- Table columns: SKU, Description, Units per case, Unit price, Case price, Primary supplier.
- Buttons: Add item, Edit.

#### Products Screen

![Products Screen](../docs/ui/images/47-Products.png)

### SCR-6.2 — Add or Edit Item

**Device:** Desktop. **Purpose:** Enter or change an item, its UPCs, prices, and suppliers.

- Fields: SKU (locked), Description, Units per case, Category.
- UPCs list (at least two): UPC, Type (Unit or Case).
- Prices: Unit price, Case price, with price history and effective dates.
- Supplier items list: Supplier, Supplier item #, Case cost, Primary.
- Errors: "UPC is not valid", fewer than two UPCs, units per case locked while on an open order.
- Buttons: Save, Cancel.

#### Product EWH-001 Screen

![Product EWH-001 Screen](../docs/ui/images/48-Product-ewh-001.png)

### SCR-6.3 — Find Item

**Device:** Desktop. **Purpose:** Scan or type a UPC or SKU and show the item.

- Scan field: any UPC or SKU.
- Result: SKU, Description, UPCs.
- Not found state.

#### Handheld look up Screen

![Handheld look up Screen](../docs/ui/images/68-Handheld-look-up.png)

#### Handheld unknown barcode Screen

![Handheld unknown barcode Screen](../docs/ui/images/69-Handheld-unknown-barcode.png)
