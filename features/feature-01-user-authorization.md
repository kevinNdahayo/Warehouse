# Feature: User Authorization
**Feature ID:** 1\
**Branch pattern:** `feature/01-user-authorization`\
**Status:** Draft\
**Created:** 2026-09-24\
**Input:** Let employees log in and out, and limit what each one can do by their role.\
**Depends on:** None

---

## User Stories

### US-1.1: Log in

**As an** employee (manager, warehouse staff, or driver)
**I want to** log in with my username and password
**So that** I can use the parts of the system that my role is allowed to use\
**Priority:** P1\
**Independent test:** Sign in with a real employee's username and password; their home screen opens with only the menus their role allows\
**Acceptance Scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Log out

**As an** employee who is logged in
**I want to** log out
**So that** nobody else can keep using the system as me\
**Priority:** P1\
**Independent test:** Sign in, then sign out; the Sign in screen comes back, and opening any other screen sends you back to Sign in\
**Acceptance Scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Role-based access control

**As a** manager
**I want** management and report functions to only be for managers
**So that** other employees can only do the work they are responsible for\
**Priority:** P1\
**Independent test:** Sign in as a driver and try to open Reports; it is refused. Sign in as a manager; Reports opens\
**Acceptance Scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Warehouse scope

**As a** manager
**I want** warehouse staff and drivers limited to their home warehouse
**So that** people from one warehouse cannot change another warehouse’s stock or orders\
**Priority:** P1\
**Independent test:** Sign in as warehouse staff from "WH1"; only "WH1" stock and orders are listed. Sign in as a manager; both "WH1" and "WH2" are listed\
**Acceptance Scenarios:** see ### US-1.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST let employees log in with a username and password.
- **FR-002:** The system MUST only let them in if the username and password match what we have stored.
- **FR-003:** If login fails, the system MUST show a generic error. It should not say whether the username or the password was the problem.
- **FR-004:** When someone logs out, the system MUST sign them out fully, so nobody can keep using the system as them on that computer or handheld without logging in again.
- **FR-005:** The system MUST reject log out if nobody is logged in.
- **FR-006:** Each employee MUST have exactly one role: Manager, Office Staff, Warehouse Staff, or Driver.
- **FR-007:** Each office, warehouse, and driver employee MUST have a home warehouse. A manager MAY have one, but they are not limited by it.
- **FR-008:** For non-manager roles, actions on warehouse records (inventory, customers, routes, supplier orders, customer orders, deliveries) MUST stay in that employee’s home warehouse. If they try to open a record from another warehouse, the system MUST act as if it does not exist.
- **FR-009:** There MUST be an initial manager account so the company can log in before other employees exist.
- **FR-010:** If an employee is deactivated, they MUST not be able to log in anymore.

---

## Assumptions

- **A-1:** One password per employee.
- **A-2:** Username uniquely identifies a user.
- **A-3:** The first manager account is set up when the system is installed. There is no sign-up screen.
- **A-4:** Employee accounts are created in Feature 4. This feature only logs people in and checks what they are allowed to do.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Empty username or password. | Login rejected with a validation error (400 Bad Request). | FR-001 |
| EC-2 | Unknown username, wrong password, or inactive employee. | Authentication fails (401 Unauthorized) with the generic message "Invalid username or password". | FR-002, FR-003, FR-010 |
| EC-3 | Log out when nobody is signed in. | No-op; the user is redirected to Sign in. | FR-005 |
| EC-4 | Opening a screen the role is not allowed to use. | Access denied (403 Forbidden). | FR-006 |
| EC-5 | Non-manager opening a record from another warehouse. | Returns 404 Not Found. | FR-008 |
| EC-6 | Employee is deactivated while signed in. | Session is invalidated; the next request returns 401 Unauthorized and redirects to Sign in. | FR-010 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** A wrong password or an inactive employee never gets signed in.
- **SC-3:** After logging out, no screen opens until the person signs in again.

---

## Key Entities

- **Employee** — A person who uses the system. Has a username, password, role, and home warehouse
- **Session** — The logged-in employee’s identity for one client (employeeId, username, role, home warehouseId, login time)

---

## Data Model Requirements

### `users` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `fName` | STRING | Required |
| `lName` | STRING | Required |
| `email` | STRING | Required, unique |
| `username` | STRING(100) | Required, unique; stored lowercase |
| `password` | STRING(255) | Required |
| `role` | STRING(20) | Required, default `manager`; one of `manager`, `office_staff`, `warehouse_staff`, `driver` |
| `homeWarehouseId` | INTEGER FK | References `warehouses.id`; required unless `role` is `manager` |
| `isActive` | BOOLEAN | Required, default true |

### `sessions` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `token` | STRING | Required |
| `email` | STRING | Required |
| `expirationDate` | DATE | Required |
| `userId` | INTEGER FK | Required, references `users.id` |

---

## Gherkin AC

### US-1.1 — Log in



#### Scenario: Employee logs in with the right username and password

- **Given** an active employee exists with username "office1", password, role, and home warehouse
- **When** the employee signs in with that username and password
- **Then** the employee is signed in
- **And** their home screen shows their role and home warehouse



#### Scenario: Employee logs in with a wrong password

- **Given** an active employee exists with username "office1"
- **When** the employee signs in as "office1" with a wrong password
- **Then** the system shows "Invalid username or password"
- **And** the employee is not signed in



#### Scenario: Unknown user cannot log in

- **Given** no employee exists with username "ghost"
- **When** someone signs in as "ghost" with any password
- **Then** the system shows "Invalid username or password"
- **And** the employee is not signed in



#### Scenario: Inactive employee cannot log in

- **Given** employee "driver7" has been deactivated
- **When** "driver7" signs in with the correct password
- **Then** the system shows "Invalid username or password"
- **And** the employee is not signed in



### US-1.2 — Log out



#### Scenario: Logged-in employee logs out

- **Given** an employee is logged in
- **When** the employee selects Log out
- **Then** the employee is signed out and sees the Sign in screen
- **And** opening any other screen sends them back to Sign in



#### Scenario: Log out with no one logged in

- **Given** no employee is logged in
- **When** someone tries to log out
- **Then** nothing happens and the Sign in screen is shown



### US-1.3 — Role-based access control



#### Scenario: Manager uses a manager-only function

- **Given** an employee is logged in with role "Manager"
- **When** the employee opens Warehouse maintenance
- **Then** the system allows access



#### Scenario: Driver is denied a manager-only function

- **Given** an employee is logged in with role "Driver"
- **When** the employee tries to open Warehouse maintenance
- **Then** the system says they are not allowed



#### Scenario: Menu shows only permitted functions

- **Given** an employee is logged in with role "Warehouse Staff"
- **When** the home screen is shown
- **Then** the menu includes Receive, Pick, Ship, and Inventory Adjustments
- **And** the menu does not include Employee Maintenance or Reports



### US-1.4 — Warehouse scope



#### Scenario: Office user is limited to their warehouse

- **Given** an employee with role "Office Staff" and home warehouse "WH1" is logged in
- **And** customer "C200" belongs to warehouse "WH2"
- **When** the employee looks up customer "C200"
- **Then** the system shows it as not found



#### Scenario: Manager can access every warehouse

- **Given** an employee with role "Manager" is logged in
- **And** customers exist in warehouses "WH1" and "WH2"
- **When** the manager opens the customer list for all warehouses
- **Then** customers from both warehouses are listed



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Session | This feature (Feature 1) | Owns | A session belongs to one employee. It never acts as someone else. |
| Employee | [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md) | Reads | Role and home warehouse are read from the employee record at log in and checked again on each protected action. |
| All warehouse records | Owning features | Reads (scope check) | Managers can see all warehouses. Everyone else only sees their home warehouse. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `POST /auth/login` | Log in with `username` and `password`. Starts a session and returns the employee, role and home warehouse. | Anyone | 200 | 400 VALIDATION_FAILED, 401 NOT_AUTHENTICATED | US-1.1 |
| 2 | `POST /auth/logout` | Log out and end the session. | Manager, Office Staff, Warehouse Staff, Driver | 204 | 401 NOT_AUTHENTICATED (nobody is logged in) | US-1.2 |
| 3 | `GET /auth/me` | Get the logged-in employee, role, home warehouse and allowed menus. | Manager, Office Staff, Warehouse Staff, Driver | 200 | 401 NOT_AUTHENTICATED | US-1.3, US-1.4 |

**Request and response notes**

- The session is a secure, HTTP-only cookie ([ADR-006](../docs/adr/0006-sign-in-roles-and-warehouse-scope.md)). Passwords are never returned.
- A wrong username, wrong password and inactive employee all get the same `401` message "Invalid username or password" (FR-003).
- Every other endpoint in the system returns `401 NOT_AUTHENTICATED` without a session, `403 FORBIDDEN_ROLE` for a role that is not allowed, and `404 NOT_FOUND` for a record outside a non-manager's home warehouse (FR-008).

**Calls to other features (internal service calls, not public endpoints)**

- Feature 4 — Employee Maintenance: `findByUsername(username)` and `getEmployee(employeeId)` to check the password, role, home warehouse and active flag on log in and on every request.

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-1.1 | Log in | Desktop and phone | Sign in with username and password. | [A1 Sign in](../docs/ui/images/65-Sign-in.png) | US-1.1 |
| SCR-1.2 | Home by role | Desktop | Show only the functions the role may use, plus the role and home warehouse. | [A2 Overview](../docs/ui/images/66-Overview.png)<br>[A3 My tasks](../docs/ui/images/67-My-tasks.png)<br>[S1 Settings](../docs/ui/images/64-Settings.png) | US-1.2, US-1.3, US-1.4 |

### SCR-1.1 — Log in

#### Sign in Screen

![Sign in Screen](../docs/ui/images/65-Sign-in.png)

### SCR-1.2 — Home by role

#### Overview Screen

![Overview Screen](../docs/ui/images/66-Overview.png)

#### My tasks Screen

![My tasks Screen](../docs/ui/images/67-My-tasks.png)

#### Settings Screen

![Settings Screen](../docs/ui/images/64-Settings.png)
