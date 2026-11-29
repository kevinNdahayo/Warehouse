# Feature: Supplier Maintenance

**Feature ID:** 5\
**Branch pattern:** `feature/05-supplier-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Keep a list of the suppliers Eagle Wholesale buys from.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-5.1: Add a supplier

**As an** office staff member\
**I want to** add a supplier with their contact details\
**So that** we can buy items from it and email orders to it\
**Priority:** P1\
**Independent test:** Add a supplier with good data; it shows up in the supplier list\
**Acceptance Scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Edit a supplier

**As an** office staff member\
**I want to** edit a supplier's details\
**So that** orders go to the right address and email\
**Priority:** P1\
**Independent test:** Change a supplier's email; the new email is shown\
**Acceptance Scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Find a supplier

**As an** office staff member\
**I want to** search suppliers by number or name\
**So that** I can quickly open the one I need\
**Priority:** P2\
**Independent test:** Search "fri"; "Frito Distributors" is listed\
**Acceptance Scenarios:** see ### US-5.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A supplier MUST have: supply number (unique, up to 10 letters/numbers), name, street, city, state, zip code, phone, and email.
- **FR-002:** A supplier MAY have: contact name, fax, the supplier's own warehouse number (free text), and lead time in days.
- **FR-003:** Email is required because orders are emailed. It must look like a real email address.
- **FR-004:** A used supply number MUST give a duplicate error. Missing or bad data MUST give a validation error.
- **FR-005:** The supply number MUST NOT change after it is saved.
- **FR-006:** Manager and Office Staff MAY manage suppliers. Warehouse Staff MAY view suppliers.

---

## Assumptions

- **A-1:** Removing a supplier is not in this version.

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.

---

## Key Entities

- **Supplier** — A company we buy from

---

## Data Model Requirements

### `suppliers` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `supplyNumber` | STRING(10) | Required, unique; letters/numbers only; cannot change after save |
| `name` | STRING | Required |
| `street` | STRING | Required |
| `city` | STRING | Required |
| `state` | STRING | Required |
| `zip` | STRING | Required |
| `phone` | STRING | Required |
| `email` | STRING | Required; valid email format (orders are emailed) |
| `contactName` | STRING | Optional |
| `fax` | STRING | Optional |
| `supplierWarehouseNumber` | STRING | Optional; free text |
| `leadTimeDays` | INTEGER | Optional |

---

## Gherkin AC

### US-5.1 — Add a supplier



#### Scenario: Office staff adds a supplier with good data

- **Given** office staff is logged in
- **When** the employee adds supplier "S100" "Frito Distributors" with address, phone "405-555-0111", and email "[orders@frito.example](mailto:orders@frito.example)"
- **Then** the supplier is saved
- **And** "S100" shows up in the supplier list



#### Scenario: Supplier is not saved without an email

- **Given** office staff is adding a supplier
- **When** the employee leaves the email blank and saves
- **Then** the system shows "Email is required"
- **And** no supplier is saved



#### Scenario: Duplicate supply number is rejected

- **Given** supplier "S100" exists
- **When** the employee adds another supplier with number "S100"
- **Then** the system gives a duplicate error



#### Scenario: Warehouse staff cannot add suppliers

- **Given** warehouse staff is logged in
- **When** the employee tries to add a supplier
- **Then** the system gives a not allowed error



### US-5.2 — Edit a supplier



#### Scenario: Office staff changes a supplier's email

- **Given** supplier "S100" has email "[orders@frito.example](mailto:orders@frito.example)"
- **When** the employee changes it to "[po@frito.example](mailto:po@frito.example)" and saves
- **Then** "S100" shows email "[po@frito.example](mailto:po@frito.example)"



#### Scenario: Edit is not saved when the name is cleared

- **Given** supplier "S100" exists
- **When** the employee clears the name and saves
- **Then** the system gives a validation error
- **And** "S100" keeps its old name



### US-5.3 — Find a supplier



#### Scenario: Search suppliers by part of the name

- **Given** suppliers "Frito Distributors" and "Acme Auto Parts" exist
- **When** the employee searches for "fri"
- **Then** only "Frito Distributors" is listed



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Supplier | This feature (Feature 5) | Owns | Suppliers belong to the company (all warehouses share them). |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-5.1 | Suppliers | Desktop | Search suppliers by number or name. | [D3 Suppliers](../docs/ui/images/49-Suppliers.png) | US-5.3 |
| SCR-5.2 | Add or Edit Supplier | Desktop | Enter or change supplier information. | [D4 Supplier Northline](../docs/ui/images/50-Supplier-northline.png) | US-5.1, US-5.2 |

### SCR-5.1 — Suppliers

**Device:** Desktop. **Purpose:** Search suppliers by number or name.

- Search box: number or name.
- Table columns: Supply #, Name, Phone, Email.
- Buttons: Add supplier, Edit.

#### Suppliers Screen

![Suppliers Screen](../docs/ui/images/49-Suppliers.png)

### SCR-5.2 — Add or Edit Supplier

**Device:** Desktop. **Purpose:** Enter or change supplier information.

- Fields: Supply # (locked), Name, Street, City, State, Zip, Phone, Email (required); Contact, Fax, Supplier's warehouse #, Lead time days (optional).
- Error: "Email is required", duplicate supply number.
- Buttons: Save, Cancel.

#### Supplier Northline Screen

![Supplier Northline Screen](../docs/ui/images/50-Supplier-northline.png)
