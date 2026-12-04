# Feature: Item Maintenance

**Feature ID:** 6\
**Branch pattern:** `feature/06-item-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Add and edit the items Eagle Wholesale sells.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 5 — Supplier Maintenance](feature-05-supplier-maintenance.md)

---

## User Stories

### US-6.1: Add an item

**As an** office staff member
**I want to** add an item with its Stock Keeping Unit (SKU), Universal Product Codes (UPCs), description, prices, case size, and suppliers
**So that** we can stock it, order it from the supplier, and sell it to customers\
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
- **FR-005:** A used SKU or UPC MUST NOT be saved; the screen says it is already used. Missing or bad data MUST NOT be saved; the screen says what to fix.
- **FR-006:** A **supplier item** links the item to a saved supplier (Feature 5) and saves that supplier's **item number** and **case cost**. An item MAY have several supplier items, but only one per supplier. Exactly one supplier item is **primary**; automatic reorder uses it (Feature 10).
- **FR-007:** The SKU MUST NOT change after it is saved. UPCs can be added or changed (for example, new packaging), as long as the item keeps at least two.
- **FR-008:** Prices are kept with an **effective date**. Changing a price adds a new price and keeps the old ones. Orders typed in **after** the change use the new price; old order lines keep their price (Feature 12).
- **FR-009:** Units per case MUST NOT be changed while the item is on an open supplier order or an unshipped customer order. If someone tries, the system MUST refuse and say the item is on an open order.
- **FR-010:** Find MUST work by exact SKU or any of the item's UPCs (scanned or typed) and by part of the description. The item list shows 50 items per page.
- **FR-011:** Manager and Office Staff MAY add and edit items. Warehouse Staff MAY find and view items.

---

## Assumptions

- **A-1:** The same case size is used for buying from the supplier and selling by the case.
- **A-2:** The case price is set by hand (it can include a small discount); it is not calculated from the unit price.
- **A-3:** A barcode scanner types the UPC like a keyboard, so no special hardware code is needed.
- **A-4:** Items are never deleted, because past orders and stock history point to them.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | UPC with a wrong check digit. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-2 | Units per case = 0. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001 |
| EC-3 | Supplier that does not exist. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-006 |
| EC-4 | Find with a UPC that is not in the system. | Returns 404 Not Found. | FR-010 |
| EC-5 | Search that matches more than 50 items. | Results are paginated, 50 per page. | FR-010 |
| EC-6 | Item saved with fewer than two UPCs. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001 |
| EC-7 | Item saved with no supplier item, or with no primary supplier item. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001, FR-006 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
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
| `unitsPerCase` | INTEGER | Required, 1 or more |
| `min` | INTEGER | Required, default 0; 0 or more, not more than `max` |
| `max` | INTEGER | Required, default 0 |
| `category` | STRING(20) | Optional; one of `Grocery`, `Candy`, `Snacks`, `Beauty`, `Auto`, `Other` |

### `item_upcs` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required, references `items.id` |
| `upcCode` | STRING(13) | Required, unique; digits only, 12 or 13 long, valid check digit |
| `type` | STRING(4) | Required; `Unit` or `Case` |

### `item_prices` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required, references `items.id` |
| `type` | STRING(4) | Required; `Unit` or `Case` |
| `price` | DECIMAL(10,2) | Required, more than 0 |
| `effectiveDate` | DATE | Required |

### `supplier_items` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `supplierId` | INTEGER FK | Required, references `suppliers.id` |
| `itemId` | INTEGER FK | Required, references `items.id`; `supplierId` + `itemId` is unique |
| `number` | STRING | Required |
| `cost` | DECIMAL(10,2) | Required, more than 0 |
| `isPrimary` | BOOLEAN | Required |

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
- **Then** the system does not save it and shows what to fix
- **And** no item is saved



#### Scenario: Item is not saved with zero units per case

- **Given** office staff is adding an item
- **When** the employee enters 0 units per case
- **Then** the system does not save it and shows what to fix



#### Scenario: Duplicate UPC is rejected

- **Given** an item with UPC "012345678905" exists
- **When** the employee adds another item with UPC "012345678905"
- **Then** the system does not save it and says it is already used



#### Scenario: Duplicate SKU is rejected

- **Given** an item with SKU "CH-1001" exists
- **When** the employee adds another item with SKU "CH-1001"
- **Then** the system does not save it and says it is already used



### US-6.2 — Edit an item



#### Scenario: Office staff changes an item's unit price

- **Given** "CH-1001" has unit price 0.89
- **When** the employee changes it to 0.95 and saves
- **Then** "CH-1001" shows unit price 0.95
- **And** the price history keeps unit price 0.89 with its effective date



#### Scenario: Units per case cannot change while the item is on order

- **Given** "CH-1001" is on a Sent supplier order
- **When** the employee changes units per case from 24 to 12
- **Then** the system does not allow it and says why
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
- **Then** the system shows it as not found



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

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /items` | Find items. Query: `code` (exact SKU or UPC), `search` (part of the description), `category`, `page` (50 per page). | Manager, Office Staff, Warehouse Staff | 200 | — | US-6.3 |
| 2 | `POST /items` | Add an item with its UPCs, prices and supplier items. | Manager, Office Staff | 201 + Location | 400 VALIDATION_FAILED, 409 DUPLICATE (SKU or UPC) | US-6.1 |
| 3 | `GET /items/{itemId}` | Get one item with its UPCs, current prices, price history and supplier items. | Manager, Office Staff, Warehouse Staff | 200 | 404 NOT_FOUND | US-6.2 |
| 4 | `PUT /items/{itemId}` | Change an item, its UPCs and its supplier items. The SKU cannot change. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 DUPLICATE, 409 IN_USE (units per case while on an open order) | US-6.2 |
| 5 | `POST /items/{itemId}/prices` | Add a new unit price and case price with an effective date. | Manager, Office Staff | 201 | 400 VALIDATION_FAILED, 404 NOT_FOUND | US-6.2 |

**Request and response notes**

- Body for POST and PUT: `sku` (POST only), `description`, `category`, `unitsPerCase`, `upcs` (list of `upc` and `type`), `supplierItems` (list of `supplierId`, `supplierItemNumber`, `caseCost`, `isPrimary`), and on POST the first `unitPrice` and `casePrice`.
- Changing a price adds a new price row and keeps the old ones ([ADR-010](../docs/adr/0010-prices-saved-on-order-lines.md)).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 5 — Supplier Maintenance: `getSupplier(supplierId)` for each supplier item.
- Features 10 and 12: `hasOpenOrderLines(itemId)` before units per case changes.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-6.1 | Items | Desktop | Find items by SKU, UPC, or description. | [D1 Products](../docs/ui/images/47-Products.png) | US-6.3 |
| SCR-6.2 | Add or Edit Item | Desktop | Enter or change an item, its UPCs, prices, and suppliers. | [D2 Product EWH-001](../docs/ui/images/48-Product-ewh-001.png) | US-6.1, US-6.2 |
| SCR-6.3 | Find Item | Desktop | Scan or type a UPC or SKU and show the item. | [M11 Handheld look up](../docs/ui/images/68-Handheld-look-up.png)<br>[M12 Handheld unknown barcode](../docs/ui/images/69-Handheld-unknown-barcode.png) | US-6.3 |

### SCR-6.1 — Items

#### Products Screen

![Products Screen](../docs/ui/images/47-Products.png)

### SCR-6.2 — Add or Edit Item

#### Product EWH-001 Screen

![Product EWH-001 Screen](../docs/ui/images/48-Product-ewh-001.png)

### SCR-6.3 — Find Item

#### Handheld look up Screen

![Handheld look up Screen](../docs/ui/images/68-Handheld-look-up.png)

#### Handheld unknown barcode Screen

![Handheld unknown barcode Screen](../docs/ui/images/69-Handheld-unknown-barcode.png)
