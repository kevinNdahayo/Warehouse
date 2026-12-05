# Feature: Company Maintenance

**Feature ID:** 2\
**Branch pattern:** `feature/02-company-maintenance`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Keep the company's name, address, and contact details, which print on supplier orders and bills of lading.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-2.1: View company profile

**As a** manager
**I want to** see the company’s name, address, and contact details
**So that** I can check what will print on supplier orders and bills of lading\
**Priority:** P1\
**Independent test:** Sign in as a manager and open Settings > Company profile; the company's name, address, phone, and email are shown\
**Acceptance Scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Edit company profile

**As a** manager
**I want to** edit the company profile
**So that** documents and emails always show the current company information\
**Priority:** P1\
**Independent test:** Change the company phone number and save; the profile shows the new number after the page is reopened\
**Acceptance Scenarios:** see ### US-2.2 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST have exactly **one** company. It is set up when the system is first installed, at the same time as the first manager account (Feature 1 FR-009).
- **FR-002:** Company MUST have: name, street address, city, state, postal code, phone, and email. All of these are required.
- **FR-003:** Company MAY also have a fax number and a logo reference.
- **FR-004:** Managers MUST be able to edit every company field. Other roles MUST only be able to see the company name (for headers).
- **FR-005:** The system MUST check that the email looks like an email, and that the phone has 10 digits (ignore things like dashes and parentheses).
- **FR-006:** The system MUST NOT let anyone add a second company or delete the company.
- **FR-007:** The company email MUST be used as the reply-to address on emailed supplier orders ([Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md)).
- **FR-008:** The company name and address MUST show up on supplier orders ([Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md)) and bills of lading ([Feature 14 — Customer Order Shipping](feature-14-customer-order-shipping.md)).

---

## Assumptions

- **A-1:** Eagle Wholesale is one legal company. Multiple warehouses belong to it.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Required field left blank. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-2 | Invalid email or phone. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-3 | Trying to add or delete a company. | Not supported; there is no create or delete action. | FR-006 |
| EC-4 | A non-manager tries to edit the company. | Access denied (403 Forbidden). | FR-004 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** The company profile exists as soon as the system is installed.
- **SC-3:** A saved change shows up on the next supplier order or bill of lading that gets generated.

---

## Key Entities

- **Company** — The wholesaler itself; it owns all the warehouses

---

## Data Model Requirements

### `companies` table

| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required |
| `street` | STRING | Required |
| `city` | STRING | Required |
| `state` | STRING | Required |
| `postalCode` | STRING | Required |
| `phone` | STRING | Required; 10 digits, ignoring dashes and parentheses |
| `email` | STRING | Required; valid email format |
| `fax` | STRING | Optional |
| `logoRef` | STRING | Optional |

---

## Gherkin AC

### US-2.1 — View company profile



#### Scenario: Manager views the company profile

- **Given** the company is "Eagle Wholesale"
- **When** a manager opens Company Profile
- **Then** the company name, address, phone, and email are shown



### US-2.2 — Edit company profile



#### Scenario: Manager saves a valid company change

- **Given** a manager is on Company Profile
- **When** the manager changes the phone to "(405) 555-0100" and saves
- **Then** the company is saved
- **And** the profile shows phone "(405) 555-0100"



#### Scenario: Company is not saved when a required field is blank

- **Given** a manager is on Company Profile
- **When** the manager clears the company name and saves
- **Then** the system shows "Name is required"
- **And** the stored company is unchanged



#### Scenario: Company is not saved with an invalid email

- **Given** a manager is on Company Profile
- **When** the manager enters email "eagle-at-mail" and saves
- **Then** the system does not save it and shows what to fix
- **And** the stored company is unchanged



#### Scenario: Office user cannot edit the company

- **Given** an employee with role "Office Staff" is logged in
- **When** the employee tries to edit the company profile
- **Then** the system says they are not allowed



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Company | This feature (Feature 2) | Owns | The company is global. Only managers can change it. |

---

## API Requirements

Base path: `/api/v1`. All endpoints follow [ADR-003](../docs/adr/0003-rest-api-conventions.md) (JSON, error codes). Roles are checked on the server for every call ([NFR-S2](../docs/nfr/nfr.md)).

| # | Method and path | Purpose | Allowed roles | Success | Errors | Supports |
|---|---|---|---|---|---|---|
| 1 | `GET /company` | Get the company. Non-managers get the name only. | Manager, Office Staff, Warehouse Staff, Driver | 200 | — | US-2.1 |
| 2 | `PUT /company` | Change the company. | Manager | 200 | 400 VALIDATION_FAILED | US-2.2 |

**Request and response notes**

- Body for PUT: `name`, `street`, `city`, `state`, `postalCode`, `phone`, `email`, and optional `fax` and `logoRef`.
- There is no POST or DELETE: the company is created when the system is installed and cannot be deleted (FR-006).

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-2.1 | Company Profile | Desktop | View and edit the one company profile. | [S2 Company profile](../docs/ui/images/60-Company-profile.png)<br>[S2b Company profile editing](../docs/ui/images/61-Company-profile-editing.png)<br>[S2c Company profile errors](../docs/ui/images/62-Company-profile-errors.png)<br>[S2d Company profile saved](../docs/ui/images/63-Company-profile-saved.png) | US-2.1, US-2.2 |

### SCR-2.1 — Company Profile

#### Company profile Screen

![Company profile Screen](../docs/ui/images/60-Company-profile.png)

#### Company profile editing Screen

![Company profile editing Screen](../docs/ui/images/61-Company-profile-editing.png)

#### Company profile errors Screen

![Company profile errors Screen](../docs/ui/images/62-Company-profile-errors.png)

#### Company profile saved Screen

![Company profile saved Screen](../docs/ui/images/63-Company-profile-saved.png)
