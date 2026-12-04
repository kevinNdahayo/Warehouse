# Non-Functional Requirements (NFR)

App-wide quality targets for the **Warehouse** system.

**How to use this file:** Features say what to build. This table says how good the system must be. The traceability table at the end shows which codes each feature must pass.

**Draft values:** The numbers are based on a small warehouse. Please check them with the instructor.

**Assumed size:** 1 company, 1 to 3 warehouses, 10,000 items, 50 users at the same time, about 500 customer orders and 100 supplier orders per month.

## Column meanings

| Column | Meaning |
|---|---|
| **ID** | Code used in feature files (for example, NFR-P1) |
| **Target** | The measure or bar. We use a number when we can. |
| **Approach** | How we reach the target |
| **How we verify** | How we prove it works |
| **Status** | **Accepted** = must pass. **Deferred** = good idea, not required yet. |
| **Links** | ADR (why we chose this approach) or the features it applies to |

---

## Attribute table

| ID | Attribute | Target | Approach | How we verify | Status | Links |
|---|---|---|---|---|---|---|
| **NFR-U1** | Usability (office) | Office screens work in a browser **1280 px wide or more** | Normal web layout (Vuetify) | Manual check at 1280 px | Accepted | Desktop screens; ADR-002 |
| **NFR-U2** | Usability (handheld) | Handheld screens work at **360 px** wide; tap targets **≥ 44 px** high; the scan field is focused on open | Responsive layout, large buttons | Manual check on a handheld | Accepted | Features 6, 11, 13, 14, 16; ADR-012 |
| **NFR-U3** | Usability (driver phone) | My Route works on a phone (**390 px**); a delivery with no problems is confirmed in **≤ 3 taps** | Mobile-first layout | Manual check on a phone; tap count | Accepted | Feature 15 |
| **NFR-U4** | Usability (keyboard) | A **30-line** order sheet can be typed in using **only the keyboard** | Tab order, Enter adds a line | Manual walkthrough | Accepted | Feature 12 |
| **NFR-U5** | Usability (errors) | Error messages are in **plain words**, next to the field, and what the user typed is kept | Field-level errors from the API `field` value | Manual check | Accepted | All features; ADR-003 |
| **NFR-P1** | Performance | Normal requests (list, details, save) answer in **< 1 s** for 95% of requests at the assumed size | Database indexes, paging | Load test with 50 users | Accepted | All features |
| **NFR-P2** | Performance (find) | Finding an item by SKU or UPC answers in **< 1 s** with **10,000** items | Indexes on SKU and UPC | Load test | Accepted | Feature 6 |
| **NFR-P3** | Performance (reports) | Each report loads in **< 5 s** for **10,000** items | Query tuning | Load test | Accepted | Feature 17; ADR-011 |
| **NFR-S1** | Security (sign-in) | HTTPS only; passwords stored as **salted hashes**; session ends after **8 h** idle and at log out | Server session, bcrypt | Security tests | Accepted | Feature 1; ADR-006 |
| **NFR-S2** | Security (roles) | The server checks the **role on every endpoint**; a wrong role gets **403 FORBIDDEN_ROLE** | Role check middleware | A role test for each endpoint | Accepted | All features; ADR-006 |
| **NFR-S3** | Security (warehouse scope) | Non-managers only reach records in their **home warehouse**; other records return **404 NOT_FOUND** | Warehouse filter on every query | Scope test for each endpoint | Accepted | Features 7–17; ADR-006 |
| **NFR-S4** | Security (secrets) | Passwords are **never** returned by the API, shown on a screen, or written to logs | Response and log filters | Review of responses and logs | Accepted | Features 1, 4 |
| **NFR-S5** | Security (input) | All input is **validated on the server**; database queries use parameters | Validation, prepared statements | Tests with bad input | Accepted | All features |
| **NFR-D1** | Data integrity (transactions) | Changes to several records **all succeed or all fail** | Database transaction | Test with a forced failure | Accepted | Features 8, 11, 13, 14, 15, 16; ADR-005 |
| **NFR-D2** | Data integrity (stock) | On hand **equals the sum** of its history entries and is **never negative** | One stock service | Check after each stock test | Accepted | Features 9, 11, 14, 16; ADR-005 |
| **NFR-D3** | Data integrity (history) | Records are **never deleted**; history entries and line prices **never change** | No DELETE endpoints; prices saved on lines | Gherkin scenarios | Accepted | Features 4–16; ADR-007, ADR-010 |
| **NFR-A1** | Audit (stock) | **100%** of stock changes save type, location, quantity, new quantity, date and time, employee, reason, and order number | Stock history entry | Check the history after each action | Accepted | Features 9, 11, 14, 16; ADR-005 |
| **NFR-R1** | Reliability | Available **≥ 99%** each month during warehouse hours (**06:00–20:00**) | Simple deployment, monitoring | Monthly uptime report | Accepted | All features |
| **NFR-R2** | Reliability (backup) | **Daily** backup; restore tested **every quarter**; lose **≤ 1 day** of data | Scheduled MySQL backup | Restore test | Accepted | All features |
| **NFR-R3** | Reliability (email) | Each supplier gets **at most one** order email per warehouse per day; failed emails are retried at the next send time | Scheduled job, Send Failed status | Gherkin scenarios | Accepted | Feature 10; ADR-009 |
| **NFR-M1** | Maintainability (tests) | **100%** of Gherkin scenarios are automated; the build **fails** when one fails | API tests in the build | Build result | Accepted | All features; ADR-013 |
| **NFR-M2** | Maintainability (structure) | Code follows the module boundaries; no module reads another module's tables | Architecture test | Build result | Accepted | All features; ADR-001, ADR-004 |
| **NFR-C1** | Compatibility (browsers) | Works on the **current and previous** version of Chrome, Edge and Safari | Standard web features only | Manual check in each browser | Accepted | All features |

---

## Traceability

| Feature | NFR codes (prefix NFR-) |
|---|---|
| [1 — User Authorization](../../features/feature-01-user-authorization.md) | U1, U5, P1, S1, S2, S4, S5, M1, C1 |
| [2 — Company Maintenance](../../features/feature-02-company-maintenance.md) | U1, U5, P1, S2, S5, M1, C1 |
| [3 — Warehouse Maintenance](../../features/feature-03-warehouse-maintenance.md) | U1, U5, P1, S2, S5, M1, C1 |
| [4 — Employee Maintenance](../../features/feature-04-employee-maintenance.md) | U1, U5, P1, S2, S4, S5, D3, M1, C1 |
| [5 — Supplier Maintenance](../../features/feature-05-supplier-maintenance.md) | U1, U5, P1, S2, S5, D3, M1, C1 |
| [6 — Item Maintenance](../../features/feature-06-item-maintenance.md) | U1, U2, U5, P1, P2, S2, S5, D3, M1, C1 |
| [7 — Customer Maintenance](../../features/feature-07-customer-maintenance.md) | U1, U5, P1, S2, S3, S5, D3, M1, C1 |
| [8 — Route Maintenance](../../features/feature-08-route-maintenance.md) | U1, U5, P1, S2, S3, S5, D1, D3, M1, C1 |
| [9 — Inventory Maintenance](../../features/feature-09-inventory-maintenance.md) | U1, U5, P1, S2, S3, S5, D2, A1, M1, C1 |
| [10 — Supplier Order Creation](../../features/feature-10-supplier-order-creation.md) | U1, U5, P1, S2, S3, S5, D3, R3, M1, C1 |
| [11 — Supplier Order Receiving](../../features/feature-11-supplier-order-receiving.md) | U2, U5, P1, S2, S3, S5, D1, D2, A1, M1 |
| [12 — Customer Order Entry](../../features/feature-12-customer-order-entry.md) | U1, U4, U5, P1, S2, S3, S5, D3, M1, C1 |
| [13 — Customer Order Picking](../../features/feature-13-customer-order-picking.md) | U2, U5, P1, S2, S3, S5, D1, M1 |
| [14 — Customer Order Shipping](../../features/feature-14-customer-order-shipping.md) | U2, U5, P1, S2, S3, S5, D1, D2, A1, M1 |
| [15 — Customer Order Delivery](../../features/feature-15-customer-order-delivery.md) | U3, U5, P1, S2, S3, S5, D1, M1 |
| [16 — Inventory Adjustment](../../features/feature-16-inventory-adjustment.md) | U2, U5, P1, S2, S3, S5, D1, D2, A1, M1 |
| [17 — Reports](../../features/feature-17-reports.md) | U1, P1, P3, S2, S3, M1, C1 |
