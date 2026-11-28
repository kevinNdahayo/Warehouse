# Feature: Employee Maintenance

**Feature ID:** 4
**Branch pattern:** `feature/04-employee-maintenance`
**Status:** Draft
**Created:** 2026-09-28
**Input:** Add and edit employees: managers, office staff, warehouse staff, and truck driver including their log-in, role, and home warehouse.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md); [Feature 3 — Warehouse Maintenance](feature-03-warehouse-maintenance.md)

---

## User Stories

### US-4.1: Add an employee

**As a** manager
**I want to** add an employee with a role, home warehouse, and log-in
**So that** they can use the system for their job
**Priority:** P1
**Independent test:** Add an employee with good data; that employee can log in
**Acceptance Scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Edit an employee

**As a** manager
**I want to** change an employee's details, role, or home warehouse, or reset their password
**So that** their access matches their current job
**Priority:** P1
**Independent test:** Change a role from Warehouse Staff to Office Staff; the next log in opens the Office menu
**Acceptance Scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Find an employee

**As a** manager
**I want to** list employees and filter by role or warehouse
**So that** I can quickly find someone, like all the drivers at one warehouse
**Priority:** P2
**Independent test:** Filter by role "Driver" and warehouse "WH1"; only those drivers are listed
**Acceptance Scenarios:** see ### US-4.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** An employee MUST have: employee number (unique), first name, last name, phone, role, username (unique), and a starting password.
- **FR-002:** Home warehouse MUST be filled in for Office Staff, Warehouse Staff, and Drivers. It is optional for Managers.
- **FR-003:** Drivers MUST have a driver's license number. Other roles do not need one.
- **FR-004:** Email is optional. If it is filled in, it must look like a real email address.
- **FR-005:** Passwords MUST be at least 8 characters.
- **FR-006:** A used employee number or username MUST give a duplicate error. Usernames are compared without caring about capital letters ("ARuiz" = "aruiz").
- **FR-007:** Missing or bad data MUST give a validation error, and nothing is saved.
- **FR-008:** The employee number MUST NOT change after it is saved.
- **FR-009:** A manager MUST NOT be able to remove their own Manager role (so there is always a manager).
- **FR-010:** The starting menu comes from the role (Feature 1). Changing the role changes the menu at the next log in.
- **FR-011:** Only managers MAY see or change employees. Office staff MAY see the list of drivers for their warehouse (to pick a driver for a route).

---

## Assumptions

- **A-1:** One employee = one log-in.
- **A-2:** No payroll or time clock.
- **A-3:** Removing an employee is not in this version.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Driver without a license number. | Validation error. | FR-003 |
| EC-2 | Office staff, warehouse staff, or driver without a home warehouse. | Validation error. | FR-002 |
| EC-3 | Username already used with different capital letters. | Duplicate error. | FR-006 |
| EC-4 | Manager changes their own role. | Not allowed error. | FR-009 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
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
| `username` | STRING(100) | Required, unique; stored lowercase (case-insensitive match) |
| `password` | STRING(255) | Required; at least 8 characters before hashing; bcrypt hash only; never shown |
| `role` | STRING(20) | Required, default `manager`; one of `manager`, `office_staff`, `warehouse_staff`, `driver` |
| `homeWarehouseId` | INTEGER FK | References `warehouses.id`; required for `office_staff`, `warehouse_staff`, `driver`; optional for `manager` |
| `driverLicenseNumber` | STRING | Required when `role` is `driver`; otherwise optional |
| `isActive` | BOOLEAN | Required, default true |

---

## Gherkin AC

### US-4.1 — Add an employee



#### Scenario: Manager adds a warehouse employee with good data

- **Given** warehouse "WH1" exists
- **When** the manager adds employee "E105" Ana Ruiz, role "Warehouse Staff", home warehouse "WH1", username "aruiz", password "Start#2026"
- **Then** the employee is saved
- **And** "aruiz" can log in and sees the Warehouse Floor menu



#### Scenario: Driver is not saved without a license number

- **Given** the manager is adding an employee with role "Driver"
- **When** the manager leaves the license number blank and saves
- **Then** the system gives a validation error
- **And** no employee is saved



#### Scenario: Office staff is not saved without a home warehouse

- **Given** the manager is adding an employee with role "Office Staff"
- **When** the manager leaves the home warehouse blank and saves
- **Then** the system gives a validation error



#### Scenario: Duplicate username is rejected

- **Given** an employee with username "aruiz" exists
- **When** the manager adds another employee with username "ARuiz"
- **Then** the system gives a duplicate error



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
- **Then** the system gives a not allowed error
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

## Screen Requirements

The screens are on the Figma [Warehouse – Screens page](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=0-1). Each frame link opens the frame.

| Screen | Name | Device | Purpose | Figma frames | Stories |
|---|---|---|---|---|---|
| SCR-4.1 | Employees | Desktop | Find employees, filtered by role and warehouse. | [4.1](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=13-2034), [4.1m Role menu](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=38-8100) | US-4.3 |
| SCR-4.2 | Add or Edit Employee | Desktop | Enter or change an employee and their log-in. | [4.2 Driver license missing](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=13-2262), [4.3 Edit](https://www.figma.com/design/65XqUNvJgTBWh7pjSiBIos/Warehouse?node-id=13-2514) | US-4.1, US-4.2 |

### SCR-4.1 — Employees

**Device:** Desktop. **Purpose:** Find employees, filtered by role and warehouse.

- Filters: Role, Warehouse.
- Table columns: Employee #, Name, Role, Home warehouse, Username.
- Buttons: Add employee, Edit.

### SCR-4.2 — Add or Edit Employee

**Device:** Desktop. **Purpose:** Enter or change an employee and their log-in.

- Fields: Employee # (locked), First name, Last name, Phone, Email, Role, Home warehouse (required except Manager), Driver license # (Drivers), Username, Starting password (8+).
- Password is never shown.
- Errors: missing license, missing home warehouse, duplicate username, cannot remove own Manager role.
- Buttons: Save, Reset password, Cancel.
