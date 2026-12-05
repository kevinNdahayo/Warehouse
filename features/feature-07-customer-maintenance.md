# Feature: Customer Maintenance

**Feature ID:** 7\
**Branch pattern:** `feature/07-customer-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Keep a list of the customers Eagle Wholesale sells to.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md)

---

## User Stories

### US-7.1: Add a customer

**As an** office staff member
**I want to** add a customer with its delivery address and contact
**So that** we can take and deliver its orders\
**Priority:** P1\
**Independent test:** Add a customer with good data; it shows up in the customer list for its warehouse\
**Acceptance Scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Edit a customer

**As an** office staff member
**I want to** edit a customer's details
**So that** deliveries and paperwork use current information\
**Priority:** P1\
**Independent test:** Change the delivery instructions; the new text is shown\
**Acceptance Scenarios:** see ### US-7.2 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A customer MUST have: customer number (unique, up to 10 letters/numbers), customer name, delivery street, city, state, zip code, phone, and the warehouse that serves it.
- **FR-002:** A customer MAY have: contact name, email, and delivery instructions (for example, "back door before 10am").
- **FR-003:** A used customer number MUST NOT be saved; the screen says it is already used. Missing or bad data MUST NOT be saved; the screen says what to fix.
- **FR-004:** The customer number MUST NOT change after it is saved. Only a manager MAY change which warehouse serves a customer.
- **FR-005:** Manager and Office Staff MAY manage customers. Non-managers only see their own warehouse.

---

## Assumptions

- **A-1:** Customers are never deleted, because past orders and deliveries point to them.

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.

---

## Key Entities

- **Customer** — A convenience store that buys from us. Served by one warehouse.

---

## Data Model Requirements

### `customers` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `customerNumber` | STRING(10) | Required, unique; letters/numbers only; cannot change after save |
| `customerName` | STRING | Required |
| `street` | STRING | Required |
| `city` | STRING | Required |
| `state` | STRING | Required |
| `zip` | STRING | Required |
| `phone` | STRING | Required |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `contactName` | STRING | Optional |
| `email` | STRING | Optional |
| `deliveryInstructions` | STRING | Optional |

---

## Gherkin AC

### US-7.1 — Add a customer



#### Scenario: Office staff adds a customer with good data

- **Given** office staff from warehouse "WH1" is logged in
- **When** the employee adds customer "C001" "Quick Stop #4" with delivery address and phone
- **Then** the customer is saved with warehouse "WH1"
- **And** "C001" shows up in the customer list



#### Scenario: Customer is not saved without a delivery address

- **Given** office staff is adding a customer
- **When** the employee leaves the street blank and saves
- **Then** the system does not save it and shows what to fix



#### Scenario: Duplicate customer number is rejected

- **Given** customer "C001" exists
- **When** the employee adds another customer with number "C001"
- **Then** the system does not save it and says it is already used



### US-7.2 — Edit a customer



#### Scenario: Office staff edits delivery instructions

- **Given** customer "C001" exists
- **When** the employee sets delivery instructions to "Back door before 10am" and saves
- **Then** "C001" shows the new instructions



#### Scenario: Office staff cannot move a customer to another warehouse

- **Given** office staff from "WH1" is logged in
- **When** the employee changes the warehouse of "C001" to "WH2"
- **Then** the system says they are not allowed



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Customer | This feature (Feature 7) | Owns | Customers belong to one warehouse. Non-managers only see their own warehouse. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /customers` | Find customers. Query: `search` (customer number or name), `warehouseId`. | Manager, Office Staff | 200 | — | US-7.2 |
| 2 | `POST /customers` | Add a customer. | Manager, Office Staff | 201 + Location | 400 VALIDATION_FAILED, 409 DUPLICATE (customer number) | US-7.1 |
| 3 | `GET /customers/{customerId}` | Get one customer. | Manager, Office Staff | 200 | 404 NOT_FOUND | US-7.2 |
| 4 | `PUT /customers/{customerId}` | Change a customer. The customer number cannot change. Only a Manager may change `warehouseId`. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 403 FORBIDDEN_ROLE (Office Staff changes the warehouse) | US-7.2 |

**Request and response notes**

- Body for POST and PUT: `customerNumber` (POST only), `name`, `street`, `city`, `state`, `zip`, `phone`, `warehouseId`, and optional `contactName`, `email`, `deliveryInstructions`.

**Calls to other features (internal service calls, not public endpoints)**

- Feature 3 — Warehouse Maintenance: `getWarehouse(warehouseId)`.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-7.1 | Customers | Desktop | List the customers of the warehouse. | [Q3 Customers](../docs/ui/images/51-Stores.png) | US-7.1 |
| SCR-7.2 | Add or Edit Customer | Desktop | Enter or change a customer. | [Q4 Customer C-2041](../docs/ui/images/52-Store-c-2041.png)<br>[E5 Customer Harbor Point](../docs/ui/images/53-Customer-harbor-point.png) | US-7.1, US-7.2 |

### SCR-7.1 — Customers

#### Customers Screen

![Customers Screen](../docs/ui/images/51-Stores.png)

### SCR-7.2 — Add or Edit Customer

#### Customer C-2041 Screen

![Customer C-2041 Screen](../docs/ui/images/52-Store-c-2041.png)

#### Customer Harbor Point Screen

![Customer Harbor Point Screen](../docs/ui/images/53-Customer-harbor-point.png)
