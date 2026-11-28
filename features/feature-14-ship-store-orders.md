# Feature: Ship Store Orders

**Feature ID:** 14
**Branch pattern:** `feature/14-ship-store-orders`
**Status:** Draft
**Created:** 2026-09-28
**Input:** Check, package, and ship picked store orders with a bill of lading.
**Depends on:** [Feature 1 — Authorize Users](feature-01-authorize-users.md); [Feature 8 — Maintain Routes](feature-08-maintain-routes.md); [Feature 13 — Pick Store Orders](feature-13-pick-store-orders.md); [Feature 16 — Adjust Inventory](feature-16-adjust-inventory.md)

---

## User Stories

### US-14.1: Check, package, and ship an order

**As a** warehouse staff member (shipping)
**I want to** check the picked order, enter the number of packages, pick the route, driver, and delivery date, and print the bill of lading
**So that** the order goes on the right truck and stock goes down
**Priority:** P1
**Independent test:** Ship an order; it is Shipped, on hand goes down, and a bill of lading prints
**Acceptance Scenarios:** see ### US-14.1 under Gherkin AC

---

## Functional Requirements

- **FR-001:** Only Picked orders can be shipped. First the shipping worker checks each line and can fix the picked quantity if the cart does not match.
- **FR-002:** The worker MUST enter the number of packages (1 or more), a route, a driver (from that warehouse), and a delivery date (today or later). The store's route and that route's driver are filled in for them.
- **FR-003:** Shipping MUST, all at once: take the shipped units off on hand (Feature 16), remove the order from committed, set it to Shipped, and create the bill of lading.
- **FR-004:** If on hand is less than what is being shipped, the system MUST stop with a message naming the item. The worker fixes the count first (Feature 16).
- **FR-005:** The **bill of lading** MUST have its own number and show: company and warehouse, store name and delivery address, delivery instructions, order number, ship date, delivery date, route, driver, number of packages, each line (ordered, shipped, short), and signature lines for the driver and the store.
- **FR-006:** Manager and Warehouse Staff MAY ship. Non-managers only see their own warehouse.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Shipping with 0 packages. | Validation error. | FR-002 |
| EC-2 | Shipping with a driver from another warehouse. | Validation error. | FR-002 |

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
- **SC-2:** After shipping, on hand went down by exactly what shipped.

---

## Key Entities

- **Customer Order** — One store's order. Moves Entered → Released → Picked → Shipped → Delivered.
- **Bill of Lading** — The paper that goes with the order on the truck

---

## Gherkin AC

### US-14.1 — Check, package, and ship an order



#### Scenario: Worker ships an order

- **Given** Picked order "SO-000020" has 48 units of "CH-1001" picked
- **And** "CH-1001" in "WH1" has 100 on hand
- **When** the worker checks the order, enters 2 packages, route "N1", driver "D7", delivery date Oct 2, and ships
- **Then** "SO-000020" is Shipped
- **And** "CH-1001" has 52 on hand
- **And** a bill of lading prints with its own number, the store's address, route "N1", driver "D7", 2 packages, and signature lines



#### Scenario: Worker fixes a picked quantity while checking

- **Given** Picked order "SO-000020" shows 2 cases of "CH-1001" picked
- **When** the worker finds only 1 case on the cart and changes it to 1
- **Then** the line shows picked 1, short 2



#### Scenario: Route and driver are filled in from the store

- **Given** store "C001" is on route "N1" whose driver is "D7"
- **When** the worker gets to the ship step for an order for "C001"
- **Then** route "N1" and driver "D7" are already filled in



#### Scenario: Order cannot ship when on hand is too low

- **Given** Picked order "SO-000025" has 30 units of "CH-1006" and "CH-1006" has 20 on hand
- **When** the worker ships it
- **Then** the system stops with a message naming "CH-1006"
- **And** on hand stays 20



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Bill of Lading | This feature (Feature 14) | Owns | Created when the order ships. |
| Customer Order | [Feature 12 — Enter Store Orders](feature-12-enter-store-orders.md) | Updates | Sets status Shipped and removes the order from committed. |
| Route | [Feature 8 — Maintain Routes](feature-08-maintain-routes.md) | Reads | The store's route and that route's driver are filled in. |
| Stock History Entry | [Feature 16 — Adjust Inventory](feature-16-adjust-inventory.md) | Creates (via owner) | Shipped units are taken off on hand as a Shipped history entry. |
