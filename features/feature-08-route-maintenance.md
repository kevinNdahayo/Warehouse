# Feature: Route Maintenance

**Feature ID:** 8\
**Branch pattern:** `feature/08-route-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Set up delivery routes: the customers in driving order and the assigned driver.\
**Depends on:** [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md); [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md); [Feature 7 — Customer Maintenance](feature-07-customer-maintenance.md)

---

## User Stories

### US-8.1: Add a route

**As an** office staff member
**I want to** add a route with a code, name, delivery days, and the assigned driver
**So that** shipped orders can be put on it\
**Priority:** P1\
**Independent test:** Add route "N1" with good data; it shows up in the route list\
**Acceptance Scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Set the customers on a route

**As an** office staff member
**I want to** add, remove, and reorder the customers on a route
**So that** the driver visits them in driving order\
**Priority:** P1\
**Independent test:** Add three customers, move the third to first; the stops show in the new order\
**Acceptance Scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Edit a route

**As an** office staff member
**I want to** change a route's name, delivery days, or assigned driver
**So that** the route matches how we actually deliver\
**Priority:** P1\
**Independent test:** Change the driver from "D7" to "D8"; the route shows "D8"\
**Acceptance Scenarios:** see ### US-8.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A route MUST have: a route code (unique within its warehouse, up to 10 letters/numbers), a name, and a warehouse.
- **FR-002:** A route MAY have a assigned driver (a Driver from the same warehouse) and delivery days (any of Monday–Sunday).
- **FR-003:** A route has a list of **stops**. Each stop is a customer from the same warehouse, numbered 1, 2, 3, … with no gaps.
- **FR-004:** A customer can be on **only one** route. Adding a customer that is already on another route MUST give an error naming that route.
- **FR-005:** Removing or moving a stop MUST renumber the other stops so there are no gaps.
- **FR-006:** A used route code in the same warehouse MUST NOT be saved; the screen says it is already used. Missing or bad data MUST NOT be saved; the screen says what to fix.
- **FR-007:** Manager and Office Staff MAY set up routes.

---

## Assumptions

- **A-1:** Routes are fixed.
- **A-2:** Routes are never deleted, because past deliveries point to them.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | assigned driver from another warehouse, or not a Driver. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-2 | Customer from another warehouse as a stop. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-3 | Customer already on another route. | Rejected as a conflict (409 Conflict); the message names the current route. | FR-004 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** Stop numbers are always 1, 2, 3, … with no gaps.

---

## Key Entities

- **Route** — A delivery loop from one warehouse with a assigned driver and delivery days
- **Route Stop** — A customer's place in the route order

---

## Data Model Requirements

### `routes` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeCode` | STRING(10) | Required; unique within `warehouseId` |
| `name` | STRING | Required |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `driverId` | INTEGER FK | Optional, references `users.id` |
| `deliveryDays` | STRING | Optional; any of Monday–Sunday |

### `route_stops` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeId` | INTEGER FK | Required, references `routes.id` |
| `customerId` | INTEGER FK | Required, unique, references `customers.id`; same warehouse as the route |
| `stopNumber` | INTEGER | Required; 1, 2, 3, … with no gaps; unique within `routeId` |

---

## Gherkin AC

### US-8.1 — Add a route



#### Scenario: Office staff adds a route with good data

- **Given** driver "D7" works at "WH1"
- **When** office staff from "WH1" adds route "N1" "North Loop" with driver "D7" and delivery days Tuesday and Friday
- **Then** the route is saved
- **And** it shows up in the route list for "WH1"



#### Scenario: Route is not saved without a name

- **Given** office staff is adding a route
- **When** the employee leaves the name blank and saves
- **Then** the system does not save it and shows what to fix



#### Scenario: Route is not saved with a driver from another warehouse

- **Given** driver "D9" works at "WH2"
- **When** office staff from "WH1" adds a route with driver "D9"
- **Then** the system does not save it and shows what to fix



#### Scenario: Duplicate route code is rejected

- **Given** route "N1" exists in "WH1"
- **When** the employee adds another route "N1" in "WH1"
- **Then** the system does not save it and says it is already used



### US-8.2 — Set the customers on a route



#### Scenario: Office staff adds and reorders stops

- **Given** route "N1" has stops "C001" (1) and "C002" (2)
- **When** the employee adds "C003" and moves it to stop 1
- **Then** the stops are "C003" (1), "C001" (2), "C002" (3)



#### Scenario: Customer already on another route cannot be added

- **Given** customer "C010" is on route "S1"
- **When** the employee adds "C010" to route "N1"
- **Then** the system gives an error naming route "S1"



#### Scenario: Removing a stop renumbers the rest

- **Given** route "N1" has stops "C003" (1), "C001" (2), "C002" (3)
- **When** the employee removes "C001"
- **Then** the stops are "C003" (1), "C002" (2)



### US-8.3 — Edit a route



#### Scenario: Office staff changes the assigned driver

- **Given** route "N1" has driver "D7"
- **When** the employee changes the driver to "D8" and saves
- **Then** route "N1" shows driver "D8"



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Route, Route Stop | This feature (Feature 8) | Owns | Routes belong to one warehouse. |
| Employee (Driver) | [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md) | Reads | The assigned driver must be a Driver from the same warehouse (FR-002). |
| Customer | [Feature 7 — Customer Maintenance](feature-07-customer-maintenance.md) | Reads | Each stop is a customer from the same warehouse (FR-003). |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /routes` | List routes. Query: `warehouseId`. | Manager, Office Staff | 200 | — | US-8.3 |
| 2 | `POST /routes` | Add a route. | Manager, Office Staff | 201 + Location | 400 VALIDATION_FAILED, 409 DUPLICATE (route code in the warehouse) | US-8.1 |
| 3 | `GET /routes/{routeId}` | Get one route with its stops in order. | Manager, Office Staff | 200 | 404 NOT_FOUND | US-8.3 |
| 4 | `PUT /routes/{routeId}` | Change a route: name, driver and delivery days. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND | US-8.3 |
| 5 | `PUT /routes/{routeId}/stops` | Replace the list of stops in order. Stops are numbered 1, 2, 3, … by the server. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 IN_USE (a customer is on another route; the message names it) | US-8.2 |

**Request and response notes**

- Body for a route: `routeCode` (POST only), `name`, `warehouseId`, `driverId` (optional), `deliveryDays` (list of days).
- Body for stops: `customerIds` in stop order. The whole list is saved in one transaction.

**Calls to other features (internal service calls, not public endpoints)**

- Feature 4 — Employee Maintenance: `getEmployee(driverId)` to check the driver is a Driver of the same warehouse.
- Feature 7 — Customer Maintenance: `getCustomer(customerId)` to check each stop is in the same warehouse.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-8.1 | Routes | Desktop | List the routes of the warehouse. | [P3 Routes](../docs/ui/images/56-Routes.png) | US-8.1 |
| SCR-8.2 | Add or Edit Route and Stops | Desktop | Enter a route and set its stops in driving order. | [P4 Route R-01](../docs/ui/images/57-Route-r-01.png) | US-8.1, US-8.2, US-8.3 |

### SCR-8.1 — Routes

#### Routes Screen

![Routes Screen](../docs/ui/images/56-Routes.png)

### SCR-8.2 — Add or Edit Route and Stops

#### Route R-01 Screen

![Route R-01 Screen](../docs/ui/images/57-Route-r-01.png)
