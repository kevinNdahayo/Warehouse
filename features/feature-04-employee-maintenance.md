# Feature: Employee Maintenance

**Feature ID:** 4\
**Branch pattern:** `feature/04-employee-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Add and edit employees, including their login, role, and home warehouse.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md)

---

## User Stories

### US-4.1: Add an employee

**As a** manager
**I want to** add an employee with a role, home warehouse, and log-in
**So that** they can use the system for their job\
**Priority:** P1\
**Independent test:** Add an employee with good data; that employee can log in\
**Acceptance Scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Edit an employee

**As a** manager
**I want to** change an employee's details, role, or home warehouse, or reset their password
**So that** their access matches their current job\
**Priority:** P1\
**Independent test:** Change an employee's role from Warehouse Staff to Office Staff; the next time they sign in, they see the Office menu\
**Acceptance Scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Find an employee

**As a** manager
**I want to** list employees and filter by role or warehouse
**So that** I can quickly find someone, like all the drivers at one warehouse\
**Priority:** P2\
**Independent test:** Filter by role "Driver" and warehouse "WH1"; only those drivers are listed\
**Acceptance Scenarios:** see ### US-4.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** An employee MUST have: employee number (unique), first name, last name, phone, role, username (unique), and a starting password.
- **FR-002:** Home warehouse MUST be filled in for Office Staff, Warehouse Staff, and Drivers. It is optional for Managers.
- **FR-003:** Email is optional. If it is filled in, it must look like a real email address.
- **FR-004:** Passwords MUST be at least 8 characters.
- **FR-005:** A used employee number or username MUST NOT be saved; the screen says it is already used. Usernames are compared without caring about capital letters ("ARuiz" = "aruiz").
- **FR-006:** Missing or bad data MUST NOT be saved; the screen says what to fix.
- **FR-007:** The employee number MUST NOT change after it is saved.
- **FR-008:** A manager MUST NOT be able to remove their own Manager role (so there is always a manager).
- **FR-009:** The starting menu comes from the role (Feature 1). Changing the role changes the menu at the next log in.
- **FR-010:** Only managers MAY see or change employees. Office staff MAY see the list of drivers for their warehouse (to pick a driver for a route).

---

## Assumptions

- **A-1:** One employee = one log-in.
- **A-2:** No payroll or time clock.
- **A-3:** Employees are never deleted, because past orders and stock history point to them. To stop someone from logging in, mark them inactive.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Office staff, warehouse staff, or driver without a home warehouse. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-2 | Username already used with different capital letters. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-005 |
| EC-3 | Manager changes their own role. | Access denied (403 Forbidden). | FR-008 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** A new employee can log in right away with the starting password.
- **SC-3:** Passwords are never shown on any screen.

---

## Key Entities

- **Employee** — A person who works for Eagle Wholesale and uses the system. Has a role and (except managers) a home warehouse.

---

## Data Model Requirements

### `users` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `employeeNumber` | STRING | Required, unique; cannot change after save |
| `fName` | STRING | Required |
| `lName` | STRING | Required |
| `phone` | STRING | Required |
| `email` | STRING | Required, unique; valid email format |
| `username` | STRING(100) | Required, unique; stored lowercase |
| `password` | STRING(255) | Required; at least 8 characters before hashing; never shown |
| `role` | STRING(20) | Required, default `manager`; one of `manager`, `office_staff`, `warehouse_staff`, `driver` |
| `homeWarehouseId` | INTEGER FK | References `warehouses.id`; required for `office_staff`, `warehouse_staff`, `driver` |
| `isActive` | BOOLEAN | Required, default true |

---

## Gherkin AC

### US-4.1 — Add an employee



#### Scenario: Manager adds a warehouse employee with good data

- **Given** warehouse "WH1" exists
- **When** the manager adds employee "E105" Ana Ruiz, role "Warehouse Staff", home warehouse "WH1", username "aruiz", password "Start#2026"
- **Then** the employee is saved
- **And** "aruiz" can log in and sees the Warehouse Floor menu



#### Scenario: Office staff is not saved without a home warehouse

- **Given** the manager is adding an employee with role "Office Staff"
- **When** the manager leaves the home warehouse blank and saves
- **Then** the system does not save it and shows what to fix



#### Scenario: Duplicate username is rejected

- **Given** an employee with username "aruiz" exists
- **When** the manager adds another employee with username "ARuiz"
- **Then** the system does not save it and says it is already used



### US-4.2 — Edit an employee



#### Scenario: Manager changes an employee's role

- **Given** "aruiz" has role "Warehouse Staff"
- **When** the manager changes the role to "Office Staff" and saves
- **Then** the next time "aruiz" logs in, the Office menu opens



#### Scenario: Manager resets a password

- **Given** employee "aruiz" exists
- **When** the manager resets the password to "NewPass#1"
- **Then** "aruiz" can log in with "NewPass#1"
- **And** the old password no longer works



#### Scenario: Manager cannot remove their own manager role

- **Given** manager "boss1" is logged in
- **When** "boss1" changes their own role to "Office Staff"
- **Then** the system says they are not allowed
- **And** "boss1" is still a manager



### US-4.3 — Find an employee



#### Scenario: Filter employees by role and warehouse

- **Given** drivers "D7" and "D8" work at "WH1" and driver "D9" works at "WH2"
- **When** the manager filters by role "Driver" and warehouse "WH1"
- **Then** only "D7" and "D8" are listed



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Employee | This feature (Feature 4) | Owns | Employees belong to the company. Only managers can list or change them. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /employees` | Find employees. Query: `search` (number, name or username), `role`, `warehouseId`, `active`. Office Staff may only list Drivers of their warehouse (FR-010). | Manager, Office Staff | 200 | — | US-4.3 |
| 2 | `POST /employees` | Add an employee with a starting password. | Manager | 201 + Location | 400 VALIDATION_FAILED, 409 DUPLICATE (employee number or username) | US-4.1 |
| 3 | `GET /employees/{employeeId}` | Get one employee. | Manager | 200 | 404 NOT_FOUND | US-4.2 |
| 4 | `PUT /employees/{employeeId}` | Change an employee, including the role, home warehouse and active flag. The employee number cannot change. | Manager | 200 | 400 VALIDATION_FAILED, 404 NOT_FOUND, 409 DUPLICATE, 409 IN_USE (a manager removes their own Manager role) | US-4.2 |
| 5 | `PUT /employees/{employeeId}/password` | Set a new password (8 or more characters). | Manager | 204 | 400 VALIDATION_FAILED, 404 NOT_FOUND | US-4.2 |

**Request and response notes**

- Body for POST and PUT: `employeeNumber` (POST only), `firstName`, `lastName`, `phone`, `email` (optional), `role`, `homeWarehouseId`, `username`, `isActive`, and `password` (POST only).
- Usernames are compared without letter case. Passwords are never returned ([NFR-S4](../docs/nfr/nfr.md)).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 3 — Warehouse Maintenance: `getWarehouse(warehouseId)` to check the home warehouse.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-4.1 | Employees | Desktop | Find employees, filtered by role and warehouse. | [P1 Employees](../docs/ui/images/54-Employees.png) | US-4.3 |
| SCR-4.2 | Add or Edit Employee | Desktop | Enter or change an employee and their log-in. | [P2 Employee EMP-1014](../docs/ui/images/55-Employee-emp-1014.png) | US-4.1, US-4.2 |

### SCR-4.1 — Employees

#### Employees Screen

![Employees Screen](../docs/ui/images/54-Employees.png)

### SCR-4.2 — Add or Edit Employee

#### Employee EMP-1014 Screen

![Employee EMP-1014 Screen](../docs/ui/images/55-Employee-emp-1014.png)
