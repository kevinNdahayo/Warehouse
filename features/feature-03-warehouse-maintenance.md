# Feature: Warehouse Maintenance

**Feature ID:** 3\
**Branch pattern:** `feature/03-warehouse-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Add and edit warehouses, their storage locations, and their order settings.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 2 — Company Maintenance](feature-02-company-maintenance.md)

---

## User Stories

### US-3.1: Add a warehouse

**As a** manager
**I want to** add a warehouse with its number, name, and address
**So that** stock, customers, and orders can be tracked per warehouse\
**Priority:** P1\
**Independent test:** Add warehouse "WH2" with good data; it shows up in the warehouse list\
**Acceptance Scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: Edit a warehouse

**As a** manager
**I want to** edit a warehouse's details and settings
**So that** its address and settings stay correct\
**Priority:** P1\
**Independent test:** Change the order send time; the new time is shown\
**Acceptance Scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: See the list of warehouses

**As a** manager
**I want to** see all warehouses in one list
**So that** I can find and open the one I need\
**Priority:** P2\
**Independent test:** With two warehouses saved, the list shows both sorted by number\
**Acceptance Scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Set up storage locations

**As a** manager
**I want to** add a warehouse's storage locations by aisle, slot, and bin, with a location type
**So that** stock can be tracked where it sits and found quickly\
**Priority:** P1\
**Independent test:** Add location "A1-03-B" to "WH1"; it shows in the location list for "WH1"\
**Acceptance Scenarios:** see ### US-3.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A warehouse MUST have a **warehouse number** (unique, up to 10 letters/numbers), name, street, city, state, zip code, and phone.
- **FR-002:** A warehouse MUST have three settings. If left blank they get these defaults:
  - **Order send time** — the time each day that supplier orders are emailed (default 4:00 PM)
  - **Min days of stock** — at least 1 (default 14)
  - **Max days of stock** — must be more than min days (default 60)
- **FR-003:** A warehouse number that is already used MUST NOT be saved; the screen says it is already used.
- **FR-004:** Missing or bad data MUST NOT be saved; the screen says what to fix.
- **FR-005:** The warehouse number MUST NOT change after it is saved. Everything else can be edited.
- **FR-006:** A warehouse MUST have storage **locations**. Each location has an **aisle**, a **slot**, a **bin**, and a **type**. Aisle + slot + bin MUST be unique within the warehouse, and a used combination MUST NOT be saved; the screen says it is already used.
- **FR-007:** Only managers MAY add or edit warehouses and their locations. Other employees can only see the name and number of their home warehouse and its locations.

---

## Assumptions

- **A-1:** Eagle Wholesale starts with one warehouse, but the system allows more.
- **A-2:** We do not move stock between warehouses.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Duplicate warehouse number. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-003 |
| EC-2 | Max days of stock not more than min days. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002, FR-004 |
| EC-3 | Order send time is not a real time. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002, FR-004 |
| EC-4 | Trying to change the warehouse number. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-5 | Location with the same aisle, slot, and bin in the same warehouse. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-006 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** A new warehouse gets the default settings when none are typed in.

---

## Key Entities

- **Warehouse** — A building that holds stock. Its customers, routes, stock, and orders belong to it.
- **Warehouse Settings** — Order send time, min days of stock, max days of stock
- **Location** — A storage place in a warehouse, identified by aisle, slot, and bin

---

## Data Model Requirements

### `warehouses` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `warehouseNumber` | STRING(10) | Required, unique; letters/numbers only; cannot change after save |
| `name` | STRING | Required |
| `street` | STRING | Required |
| `city` | STRING | Required |
| `state` | STRING | Required |
| `zip` | STRING | Required |
| `phone` | STRING | Required |
| `orderSendTime` | TIME | Required, default `16:00` |
| `minDaysOfStock` | INTEGER | Required, at least 1, default 14 |
| `maxDaysOfStock` | INTEGER | Required, more than `minDaysOfStock`, default 60 |

### `locations` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `aisle` | STRING | Required |
| `slot` | STRING | Required |
| `bin` | STRING | Required; `warehouseId` + `aisle` + `slot` + `bin` is unique |
| `type` | STRING(20) | Required |

---

## Gherkin AC

### US-3.1 — Add a warehouse



#### Scenario: Manager adds a warehouse with good data

- **Given** a manager is logged in
- **When** the manager adds warehouse "WH2" named "Eagle North" with a full address and phone
- **Then** the warehouse is saved
- **And** it shows order send time 4:00 PM, min days 14, and max days 60



#### Scenario: Warehouse is not saved without a name

- **Given** a manager is adding a warehouse
- **When** the manager leaves the name blank and saves
- **Then** the system does not save it and shows what to fix
- **And** no warehouse is saved



#### Scenario: Warehouse is not saved when max days is not more than min days

- **Given** a manager is adding a warehouse
- **When** the manager enters min days 30 and max days 30
- **Then** the system shows "Max days must be more than min days"
- **And** no warehouse is saved



#### Scenario: Duplicate warehouse number is rejected

- **Given** warehouse "WH1" exists
- **When** the manager adds another warehouse with number "WH1"
- **Then** the system does not save it and says it is already used



### US-3.2 — Edit a warehouse



#### Scenario: Manager changes the order send time

- **Given** warehouse "WH1" has order send time 4:00 PM
- **When** the manager changes it to 2:30 PM and saves
- **Then** warehouse "WH1" shows order send time 2:30 PM



#### Scenario: Warehouse number cannot be changed

- **Given** warehouse "WH1" exists
- **When** the manager tries to change its number to "WH9"
- **Then** the system does not save it and shows what to fix
- **And** the number stays "WH1"



### US-3.3 — See the list of warehouses



#### Scenario: Warehouse list is sorted by number

- **Given** warehouses "WH2" and "WH1" exist
- **When** the manager opens Warehouses
- **Then** "WH1" is listed before "WH2"



### US-3.4 — Set up storage locations



#### Scenario: Manager adds a location

- **Given** warehouse "WH1" exists
- **When** the manager adds a location with aisle "A1", slot "03", bin "B", and type "Shelf"
- **Then** the location "A1-03-B" is saved
- **And** it shows in the location list for "WH1"



#### Scenario: Duplicate location is rejected

- **Given** location "A1-03-B" exists in "WH1"
- **When** the manager adds another location "A1-03-B" in "WH1"
- **Then** the system does not save it and says it is already used



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Warehouse, Warehouse Settings, Location | This feature (Feature 3) | Owns | Warehouses belong to the company. Only managers change them. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /warehouses` | List warehouses. Non-managers get only their home warehouse (number and name). | Manager, Office Staff, Warehouse Staff, Driver | 200 | — | US-3.3 |
| 2 | `POST /warehouses` | Add a warehouse. Blank settings get the defaults. | Manager | 201 + Location | 400 VALIDATION_FAILED, 409 DUPLICATE | US-3.1 |
| 3 | `GET /warehouses/{warehouseId}` | Get one warehouse with its settings. | Manager, Office Staff, Warehouse Staff, Driver | 200 | 404 NOT_FOUND | US-3.2 |
| 4 | `PUT /warehouses/{warehouseId}` | Change a warehouse and its settings. The warehouse number cannot change. | Manager | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND | US-3.2 |
| 5 | `GET /warehouses/{warehouseId}/locations` | List the storage locations of a warehouse. | Manager, Office Staff, Warehouse Staff, Driver | 200 | 404 NOT_FOUND | US-3.4 |
| 6 | `POST /warehouses/{warehouseId}/locations` | Add a location. | Manager | 201 + Location | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 DUPLICATE (aisle + slot + bin) | US-3.4 |
| 7 | `PUT /warehouses/{warehouseId}/locations/{locationId}` | Change a location. | Manager | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 DUPLICATE | US-3.4 |

**Request and response notes**

- Body for a warehouse: `warehouseNumber` (POST only), `name`, `street`, `city`, `state`, `zip`, `phone`, `orderSendTime`, `minDaysOfStock`, `maxDaysOfStock`.
- Body for a location: `aisle`, `slot`, `bin`, `type`.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-3.1 | Warehouses | Desktop | List warehouses sorted by number. | [Q1 Warehouses](../docs/ui/images/58-Warehouses.png) | US-3.3 |
| SCR-3.2 | Add or Edit Warehouse | Desktop | Enter or change a warehouse and its settings. | [Q2 Warehouse WH-02](../docs/ui/images/59-Warehouse-wh-02.png) | US-3.1, US-3.2 |
| SCR-3.3 | Warehouse Locations | Desktop | Add and list the storage locations of a warehouse. | [F3 Locations](../docs/ui/images/18-Locations.png) | US-3.4 |

### SCR-3.1 — Warehouses

#### Warehouses Screen

![Warehouses Screen](../docs/ui/images/58-Warehouses.png)

### SCR-3.2 — Add or Edit Warehouse

#### Warehouse WH-02 Screen

![Warehouse WH-02 Screen](../docs/ui/images/59-Warehouse-wh-02.png)

### SCR-3.3 — Warehouse Locations

#### Locations Screen

![Locations Screen](../docs/ui/images/18-Locations.png)
