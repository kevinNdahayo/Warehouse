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

**As an** office staff member
**I want to** add a supplier with their contact details
**So that** we can buy items from it and email orders to it\
**Priority:** P1\
**Independent test:** Add a supplier with good data; it shows up in the supplier list\
**Acceptance Scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Edit a supplier

**As an** office staff member
**I want to** edit a supplier's details
**So that** orders go to the right address and email\
**Priority:** P1\
**Independent test:** Change a supplier's email; the new email is shown\
**Acceptance Scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Find a supplier

**As an** office staff member
**I want to** search suppliers by number or name
**So that** I can quickly open the one I need\
**Priority:** P2\
**Independent test:** Search "fri"; "Frito Distributors" is listed\
**Acceptance Scenarios:** see ### US-5.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A supplier MUST have: supply number (unique, up to 10 letters/numbers), name, street, city, state, zip code, phone, and email.
- **FR-002:** A supplier MAY have: contact name, fax, the supplier's own warehouse number (free text), and lead time in days.
- **FR-003:** Email is required because orders are emailed. It must look like a real email address.
- **FR-004:** A used supply number MUST NOT be saved; the screen says it is already used. Missing or bad data MUST NOT be saved; the screen says what to fix.
- **FR-005:** The supply number MUST NOT change after it is saved.
- **FR-006:** Manager and Office Staff MAY manage suppliers. Warehouse Staff MAY view suppliers.

---

## Assumptions

- **A-1:** Suppliers are never deleted, because past supplier orders point to them.

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.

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
| `email` | STRING | Required; valid email format |
| `contactName` | STRING | Optional |
| `fax` | STRING | Optional |
| `supplierWarehouseNumber` | STRING | Optional |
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
- **Then** the system does not save it and says it is already used



#### Scenario: Warehouse staff cannot add suppliers

- **Given** warehouse staff is logged in
- **When** the employee tries to add a supplier
- **Then** the system says they are not allowed



### US-5.2 — Edit a supplier



#### Scenario: Office staff changes a supplier's email

- **Given** supplier "S100" has email "[orders@frito.example](mailto:orders@frito.example)"
- **When** the employee changes it to "[po@frito.example](mailto:po@frito.example)" and saves
- **Then** "S100" shows email "[po@frito.example](mailto:po@frito.example)"



#### Scenario: Edit is not saved when the name is cleared

- **Given** supplier "S100" exists
- **When** the employee clears the name and saves
- **Then** the system does not save it and shows what to fix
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

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /suppliers` | Find suppliers. Query: `search` (supply number or name). | Manager, Office Staff, Warehouse Staff | 200 | — | US-5.3 |
| 2 | `POST /suppliers` | Add a supplier. | Manager, Office Staff | 201 + Location | 400 VALIDATION_FAILED, 409 DUPLICATE (supply number) | US-5.1 |
| 3 | `GET /suppliers/{supplierId}` | Get one supplier. | Manager, Office Staff, Warehouse Staff | 200 | 404 NOT_FOUND | US-5.3 |
| 4 | `PUT /suppliers/{supplierId}` | Change a supplier. The supply number cannot change. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND | US-5.2 |

**Request and response notes**

- Body for POST and PUT: `supplyNumber` (POST only), `name`, `street`, `city`, `state`, `zip`, `phone`, `email`, and optional `contactName`, `fax`, `supplierWarehouseNumber`, `leadTimeDays`.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-5.1 | Suppliers | Desktop | Search suppliers by number or name. | [D3 Suppliers](../docs/ui/images/49-Suppliers.png) | US-5.3 |
| SCR-5.2 | Add or Edit Supplier | Desktop | Enter or change supplier information. | [D4 Supplier Northline](../docs/ui/images/50-Supplier-northline.png) | US-5.1, US-5.2 |

### SCR-5.1 — Suppliers

#### Suppliers Screen

![Suppliers Screen](../docs/ui/images/49-Suppliers.png)

### SCR-5.2 — Add or Edit Supplier

#### Supplier Northline Screen

![Supplier Northline Screen](../docs/ui/images/50-Supplier-northline.png)
