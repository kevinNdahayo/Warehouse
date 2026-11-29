# Feature: Route Maintenance

**Feature ID:** 8\
**Branch pattern:** `feature/08-route-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Set up delivery routes (a list of stores in driving order with a usual driver).\
**Depends on:** [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md); [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md); [Feature 7 — Store Maintenance](feature-07-store-maintenance.md)

---

## User Stories

### US-8.1: Add a route

**As an** office staff member\
**I want to** add a route with a code, name, delivery days, and usual driver\
**So that** shipped orders can be put on it\
**Priority:** P1\
**Independent test:** Add route "N1" with good data; it shows up in the route list\
**Acceptance Scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Set the stores on a route

**As an** office staff member\
**I want to** add, remove, and reorder the stores on a route\
**So that** the driver visits them in driving order\
**Priority:** P1\
**Independent test:** Add three stores, move the third to first; the stops show in the new order\
**Acceptance Scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Edit a route

**As an** office staff member\
**I want to** change a route's name, delivery days, or usual driver\
**So that** the route matches how we actually deliver\
**Priority:** P1\
**Independent test:** Change the driver from "D7" to "D8"; the route shows "D8"\
**Acceptance Scenarios:** see ### US-8.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** A route MUST have: a route code (unique within its warehouse, up to 10 letters/numbers), a name, and a warehouse.
- **FR-002:** A route MAY have a usual driver (a Driver from the same warehouse) and delivery days (any of Monday–Sunday).
- **FR-003:** A route has a list of **stops**. Each stop is a store from the same warehouse, numbered 1, 2, 3, … with no gaps.
- **FR-004:** A store can be on **only one** route. Adding a store that is already on another route MUST give an error naming that route.
- **FR-005:** Removing or moving a stop MUST renumber the other stops so there are no gaps.
- **FR-006:** A used route code in the same warehouse MUST give a duplicate error. Missing or bad data MUST give a validation error.
- **FR-007:** Manager and Office Staff MAY set up routes.

---

## Assumptions

- **A-1:** Routes are fixed. We do not use maps or GPS.
- **A-2:** Removing a route is not in this version.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Usual driver from another warehouse, or not a Driver. | Validation error. | FR-002 |
| EC-2 | Store from another warehouse as a stop. | Validation error. | FR-003 |
| EC-3 | Store already on another route. | Error naming that route. | FR-004 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
- **SC-2:** Stop numbers are always 1, 2, 3, … with no gaps.

---

## Key Entities

- **Route** — A delivery loop from one warehouse with a usual driver and delivery days
- **Route Stop** — A store's place in the route order

---

## Data Model Requirements

### `routes` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeCode` | STRING(10) | Required; unique within `warehouseId` |
| `name` | STRING | Required |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `driverId` | INTEGER FK | Optional, references `users.id`; must be a `driver` from the same warehouse |
| `deliveryDays` | STRING | Optional; any of Monday–Sunday |

### `route_stops` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeId` | INTEGER FK | Required, references `routes.id` |
| `customerId` | INTEGER FK | Required, unique (a store is on only one route), references `customers.id`; same warehouse as the route |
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
- **Then** the system gives a validation error



#### Scenario: Route is not saved with a driver from another warehouse

- **Given** driver "D9" works at "WH2"
- **When** office staff from "WH1" adds a route with driver "D9"
- **Then** the system gives a validation error



#### Scenario: Duplicate route code is rejected

- **Given** route "N1" exists in "WH1"
- **When** the employee adds another route "N1" in "WH1"
- **Then** the system gives a duplicate error



### US-8.2 — Set the stores on a route



#### Scenario: Office staff adds and reorders stops

- **Given** route "N1" has stops "C001" (1) and "C002" (2)
- **When** the employee adds "C003" and moves it to stop 1
- **Then** the stops are "C003" (1), "C001" (2), "C002" (3)



#### Scenario: Store already on another route cannot be added

- **Given** store "C010" is on route "S1"
- **When** the employee adds "C010" to route "N1"
- **Then** the system gives an error naming route "S1"



#### Scenario: Removing a stop renumbers the rest

- **Given** route "N1" has stops "C003" (1), "C001" (2), "C002" (3)
- **When** the employee removes "C001"
- **Then** the stops are "C003" (1), "C002" (2)



### US-8.3 — Edit a route



#### Scenario: Office staff changes the usual driver

- **Given** route "N1" has driver "D7"
- **When** the employee changes the driver to "D8" and saves
- **Then** route "N1" shows driver "D8"



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Route, Route Stop | This feature (Feature 8) | Owns | Routes belong to one warehouse. |
| Employee (Driver) | [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md) | Reads | The usual driver must be a Driver from the same warehouse (FR-002). |
| Customer (Store) | [Feature 7 — Store Maintenance](feature-07-store-maintenance.md) | Reads | Each stop is a store from the same warehouse (FR-003). |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-8.1 | Routes | Desktop | List the routes of the warehouse. | [P3 Routes](../docs/ui/images/56-Routes.png) | US-8.1 |
| SCR-8.2 | Add or Edit Route and Stops | Desktop | Enter a route and set its stops in driving order. | [P4 Route R-01](../docs/ui/images/57-Route-r-01.png) | US-8.1, US-8.2, US-8.3 |

### SCR-8.1 — Routes

**Device:** Desktop. **Purpose:** List the routes of the warehouse.

- Table columns: Code, Name, Usual driver, Delivery days.
- Buttons: Add route, Edit.

#### Routes Screen

![Routes Screen](../docs/ui/images/56-Routes.png)

### SCR-8.2 — Add or Edit Route and Stops

**Device:** Desktop. **Purpose:** Enter a route and set its stops in driving order.

- Fields: Code, Name, Usual driver, Delivery days (Mon–Sun toggles).
- Stops list numbered 1..n: add, remove, reorder.
- Error naming the other route when a store is already on one.
- Buttons: Save, Cancel.

#### Route R-01 Screen

![Route R-01 Screen](../docs/ui/images/57-Route-r-01.png)
