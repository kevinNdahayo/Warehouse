# Feature: Store Maintenance

**Feature ID:** 7\
**Branch pattern:** `feature/07-store-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Keep a list of the stores (customers) we sell to.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md)

---

## User Stories

### US-7.1: Add a store

**As an** office staff member\
**I want to** add a store with its delivery address and contact\
**So that** we can take and deliver its orders\
**Priority:** P1\
**Independent test:** Add a store with good data; it shows up in the store list for its warehouse\
**Acceptance Scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Edit a store

**As an** office staff member\
**I want to** edit a store's details\
**So that** deliveries and paperwork use current information\
**Priority:** P1\
**Independent test:** Change the delivery instructions; the new text is shown\
**Acceptance Scenarios:** see ### US-7.2 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A store MUST have: customer number (unique, up to 10 letters/numbers), store name, delivery street, city, state, zip code, phone, and the warehouse that serves it.
- **FR-002:** A store MAY have: contact name, email, and delivery instructions (for example, "back door before 10am").
- **FR-003:** A used customer number MUST give a duplicate error. Missing or bad data MUST give a validation error.
- **FR-004:** The customer number MUST NOT change after it is saved. Only a manager MAY change which warehouse serves a store.
- **FR-005:** Manager and Office Staff MAY manage stores. Non-managers only see their own warehouse.

---

## Assumptions

- **A-1:** Removing a store is not in this version.

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.

---

## Key Entities

- **Customer (Store)** — A convenience store that buys from us. Served by one warehouse.

---

## Data Model Requirements

### `customers` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `customerNumber` | STRING(10) | Required, unique; letters/numbers only; cannot change after save |
| `storeName` | STRING | Required |
| `street` | STRING | Required |
| `city` | STRING | Required |
| `state` | STRING | Required |
| `zip` | STRING | Required |
| `phone` | STRING | Required |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id`; only a manager may change it |
| `contactName` | STRING | Optional |
| `email` | STRING | Optional |
| `deliveryInstructions` | STRING | Optional |

---

## Gherkin AC

### US-7.1 — Add a store



#### Scenario: Office staff adds a store with good data

- **Given** office staff from warehouse "WH1" is logged in
- **When** the employee adds store "C001" "Quick Stop #4" with delivery address and phone
- **Then** the store is saved with warehouse "WH1"
- **And** "C001" shows up in the store list



#### Scenario: Store is not saved without a delivery address

- **Given** office staff is adding a store
- **When** the employee leaves the street blank and saves
- **Then** the system gives a validation error



#### Scenario: Duplicate customer number is rejected

- **Given** store "C001" exists
- **When** the employee adds another store with number "C001"
- **Then** the system gives a duplicate error



### US-7.2 — Edit a store



#### Scenario: Office staff edits delivery instructions

- **Given** store "C001" exists
- **When** the employee sets delivery instructions to "Back door before 10am" and saves
- **Then** "C001" shows the new instructions



#### Scenario: Office staff cannot move a store to another warehouse

- **Given** office staff from "WH1" is logged in
- **When** the employee changes the warehouse of "C001" to "WH2"
- **Then** the system gives a not allowed error



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Customer (Store) | This feature (Feature 7) | Owns | Stores belong to one warehouse. Non-managers only see their own warehouse. |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-7.1 | Stores | Desktop | List the stores of the warehouse. | [Q3 Stores](../docs/ui/images/51-Stores.png) | US-7.1 |
| SCR-7.2 | Add or Edit Store | Desktop | Enter or change a store. | [Q4 Store C-2041](../docs/ui/images/52-Store-c-2041.png)<br>[E5 Customer Harbor Point](../docs/ui/images/53-Customer-harbor-point.png) | US-7.1, US-7.2 |

### SCR-7.1 — Stores

**Device:** Desktop. **Purpose:** List the stores of the warehouse.

- Table columns: Customer #, Store name, City, Phone.
- Buttons: Add store, Edit.

#### Stores Screen

![Stores Screen](../docs/ui/images/51-Stores.png)

### SCR-7.2 — Add or Edit Store

**Device:** Desktop. **Purpose:** Enter or change a store.

- Fields: Customer # (locked), Store name, Street, City, State, Zip, Phone, Warehouse (manager-only change); Contact, Email, Delivery instructions.
- Errors: missing address, duplicate customer number, warehouse change not allowed.
- Buttons: Save, Cancel.

#### Store C-2041 Screen

![Store C-2041 Screen](../docs/ui/images/52-Store-c-2041.png)

#### Customer Harbor Point Screen

![Customer Harbor Point Screen](../docs/ui/images/53-Customer-harbor-point.png)
