# Feature: Customer Order Delivery

**Feature ID:** 15\
**Branch pattern:** `feature/15-customer-order-delivery`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Let drivers see their route for the day, load the truck, and confirm each delivery at the customer.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 8 — Route Maintenance](feature-08-route-maintenance.md); [Feature 14 — Customer Order Shipping](feature-14-customer-order-shipping.md)

---

## User Stories

### US-15.1: See my route for the day

**As a** driver
**I want to** see today's orders for me, in stop order, with each customer's address and number of packages
**So that** I know where to go and in what order\
**Priority:** P1\
**Independent test:** Driver "D7" opens My Route and sees only their shipped orders for today, in stop order\
**Acceptance Scenarios:** see ### US-15.1 under Gherkin AC

### US-15.2: Load the truck

**As a** driver
**I want to** check off each order as I load it onto the truck
**So that** I don't leave the warehouse missing an order\
**Priority:** P2\
**Independent test:** Load 1 of 2 orders; the system warns that 1 order is not loaded\
**Acceptance Scenarios:** see ### US-15.2 under Gherkin AC

### US-15.3: Confirm a delivery

**As a** driver
**I want to** enter how much of each line the customer actually got, a reason for anything missing, and who signed for it
**So that** the office knows the customer got its order\
**Priority:** P1\
**Independent test:** Confirm a delivery with every line in full; the order becomes Delivered\
**Acceptance Scenarios:** see ### US-15.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** **My Route** MUST show the logged-in driver's Shipped orders for the chosen day (default today), sorted by stop number. Each shows the order number, bill of lading number, customer, address, delivery instructions, and packages.
- **FR-002:** **Load** MUST let the driver mark each order as loaded. If the driver marks the truck "ready to leave" while some orders are not loaded, the system MUST warn and list them.
- **FR-003:** For each order, the driver MUST enter a delivered quantity for each line (filled in with the shipped quantity to start), from 0 up to the shipped quantity.
- **FR-004:** If delivered is less than shipped, the driver MUST pick a reason: **Damaged**, **Refused**, **Missing**, or **Other** (Other needs a note).
- **FR-005:** The driver MUST enter the name of the person at the customer who signed. The system saves the date and time.
- **FR-006:** Confirming sets the order to **Delivered**. It happens once and cannot be changed after.
- **FR-007:** Delivery problems do NOT change stock. If goods come back to the warehouse, they are added back with an inventory adjustment (Feature 16).
- **FR-008:** If the customer is closed, the driver does not confirm. Office staff moves the order to another day or driver.
- **FR-009:** Manager and Office Staff MAY move orders between days/drivers. Drivers MAY only see, load, and confirm their own orders. Managers MAY confirm any delivery (for example, from a signed paper copy).

---

## Assumptions

- **A-1:** We do not track which truck is used. The driver and the day are enough.
- **A-2:** The signed paper bill of lading is still kept.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Delivered more than shipped. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-2 | Short line with no reason. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-3 | Blank "signed by". | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-4 | Driver opening another driver's order. | Returns 404 Not Found. | FR-009 |
| EC-5 | Confirming an order that is already Delivered. | Rejected as an invalid status transition (409 Conflict). | FR-006 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** A driver can confirm a delivery with no problems in three taps or fewer.
- **SC-3:** The My Route screen works on a phone.

---

## Key Entities

- **Delivery** — What the customer got, why anything is missing, and who signed

---

## Data Model Requirements

### `deliveries` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `customerOrderId` | INTEGER FK | Required, unique, references `customer_orders.id` |
| `isLoaded` | BOOLEAN | Required, default false |
| `signedBy` | STRING | Required to confirm |
| `confirmedAt` | DATE | Required to confirm |
| `confirmedBy` | INTEGER FK | Required to confirm, references `users.id` |

### `customer_order_lines` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Existing line from Feature 12 |
| `deliveredQuantity` | INTEGER | Required to confirm; 0 up to the shipped quantity |
| `shortReason` | STRING(10) | Required when delivered is less than shipped; one of `Damaged`, `Refused`, `Missing`, `Other` |
| `shortNote` | STRING | Required when `shortReason` is `Other` |

### `route_assignments` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeId` | INTEGER FK | Required, references `routes.id` |
| `driverId` | INTEGER FK | Required, references `users.id`; defaults to the route's usual driver |
| `date` | DATE | Required; `routeId` + `date` is unique |

---

## Gherkin AC

### US-15.1 — See my route for the day



#### Scenario: Driver sees only their orders in stop order

- **Given** driver "D7" has Shipped orders "SO-000026" (stop 1) and "SO-000020" (stop 2) for today
- **And** driver "D8" has Shipped order "SO-000027" for today
- **When** "D7" opens My Route
- **Then** "SO-000026" and "SO-000020" are listed in that order
- **And** "SO-000027" is not listed



### US-15.2 — Load the truck



#### Scenario: Driver is warned about an order not loaded

- **Given** "D7" has orders "SO-000026" and "SO-000020" for today
- **And** "D7" has marked only "SO-000026" as loaded
- **When** "D7" selects "Ready to leave"
- **Then** the system warns that "SO-000020" is not loaded



### US-15.3 — Confirm a delivery



#### Scenario: Driver confirms a full delivery

- **Given** "SO-000026" is Shipped to driver "D7"
- **When** "D7" keeps every delivered quantity the same as shipped and enters signed by "Maria Lopez"
- **Then** "SO-000026" is Delivered



#### Scenario: Driver records a damaged case

- **Given** "SO-000020" shipped 1 case of "CH-1001" and 6 each of "CH-1002"
- **When** "D7" enters "CH-1001" delivered 0 with reason "Damaged" and "CH-1002" delivered 6
- **Then** "SO-000020" is Delivered
- **And** the "CH-1001" line shows delivered 0, reason "Damaged"
- **And** on hand for "CH-1001" does not change



#### Scenario: Short line needs a reason

- **Given** "SO-000020" shipped 6 each of "CH-1002"
- **When** "D7" enters 4 delivered with no reason
- **Then** the system does not save it and shows what to fix



#### Scenario: Delivery needs a signer

- **Given** "SO-000026" is Shipped to driver "D7"
- **When** "D7" confirms with "signed by" left blank
- **Then** the system does not save it and shows what to fix
- **And** "SO-000026" stays Shipped



#### Scenario: Driver cannot confirm another driver's order

- **Given** "SO-000027" belongs to driver "D8"
- **When** driver "D7" tries to confirm it
- **Then** the system shows it as not found



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Delivery | This feature (Feature 15) | Owns | Drivers only see their own orders. |
| Customer Order | [Feature 12 — Customer Order Entry](feature-12-customer-order-entry.md) | Updates | Sets status Delivered. |
| Route, Route Stop | [Feature 8 — Route Maintenance](feature-08-route-maintenance.md) | Reads | Stop order for My Route. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /my-route?date=` | Get the logged-in driver's Shipped orders for the day (default today), sorted by stop number. | Driver | 200 | — | US-15.1 |
| 2 | `PUT /deliveries/{deliveryId}/loaded` | Mark an order as loaded or not loaded. | Manager, Driver | 200 | 404 NOT_FOUND, 409 WRONG_STATUS (already Delivered) | US-15.2 |
| 3 | `POST /my-route/ready` | Mark the truck ready to leave. Returns the orders that are not loaded, if any. | Driver | 200 | — | US-15.2 |
| 4 | `POST /deliveries/{deliveryId}/confirm` | Confirm a delivery: delivered quantity and reason for each line, and who signed. | Manager, Driver | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS (already Delivered) | US-15.3 |
| 5 | `PUT /deliveries/{deliveryId}` | Move an order to another day or driver. | Manager, Office Staff | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 WRONG_STATUS | US-15.1 |

**Request and response notes**

- Body for confirm: `lines` (list of `lineId`, `deliveredQuantity`, `shortReason`, `shortNote`), `signedBy`. The server saves the date and time.
- Drivers only get their own deliveries; another driver's delivery returns `404 NOT_FOUND`.
- Confirming does not change stock (FR-007).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 12 — Customer Order Entry: `markDelivered(orderId)`.
- Feature 8 — Route Maintenance: stop numbers for My Route.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-15.1 | My Route | Phone | Show the driver's orders for the day in stop order. | [N1 My route](../docs/ui/images/45-My-route.png) | US-15.1 |
| SCR-15.2 | Load Truck | Phone | Check off each order as it is loaded. | [H2 Shipment SHP-20931](../docs/ui/images/43-Shipment-shp-20931.png) | US-15.2 |
| SCR-15.3 | Confirm Delivery | Phone | Enter what the customer got and who signed. | [N2 Confirm delivery](../docs/ui/images/46-Confirm-delivery.png) | US-15.3 |

### SCR-15.1 — My Route

#### My route Screen

![My route Screen](../docs/ui/images/45-My-route.png)

### SCR-15.2 — Load Truck

#### Shipment SHP-20931 Screen

![Shipment SHP-20931 Screen](../docs/ui/images/43-Shipment-shp-20931.png)

### SCR-15.3 — Confirm Delivery

#### Confirm delivery Screen

![Confirm delivery Screen](../docs/ui/images/46-Confirm-delivery.png)
