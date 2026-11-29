# Feature: Reports

**Feature ID:** 17\
**Branch pattern:** `feature/17-reports`\
**Status:** Draft\
**Created:** 2026-09-28\
**Input:** Show the management reports: supplier fill rate, short picks, sales by store, delivery problems, stock status, and sales by item.\
**Depends on:** [Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md); [Feature 11 — Supplier Order Receiving](feature-11-supplier-order-receiving.md); [Feature 12 — Store Order Entry](feature-12-store-order-entry.md); [Feature 13 — Store Order Picking](feature-13-store-order-picking.md); [Feature 14 — Store Order Shipping](feature-14-store-order-shipping.md); [Feature 15 — Store Order Delivery](feature-15-store-order-delivery.md); [Feature 16 — Inventory Adjustment](feature-16-inventory-adjustment.md)

---

## User Stories

### US-17.1: See which suppliers short us

**As a** manager\
**I want** a report of ordered vs. received for each supplier\
**So that** I can decide if we should change suppliers\
**Priority:** P2\
**Independent test:** A supplier that sent 120 of 156 units shows 76.9% filled\
**Acceptance Scenarios:** see ### US-17.1 under Gherkin AC

### US-17.2: See what we ran out of and what stores bought

**As a** manager\
**I want** a report of every line we picked short, and a report of sales by store\
**So that** I can fix min/max on items we keep running out of and see which stores buy the most\
**Priority:** P2\
**Independent test:** An item short on 3 orders shows "short 3 times"; a store with 2 shipped orders shows both in its total\
**Acceptance Scenarios:** see ### US-17.2 under Gherkin AC

### US-17.3: See delivery problems by driver

**As a** manager\
**I want** a report of every line delivered short, grouped by driver\
**So that** I can follow up on damaged or missing goods\
**Priority:** P2\
**Independent test:** Driver "D7" with 2 short lines shows "2 lines short" and the reasons\
**Acceptance Scenarios:** see ### US-17.3 under Gherkin AC

### US-17.4: Stock and sales reports

**As a** manager\
**I want** a stock status report (what we have vs. min/max, and what it is worth) and a sales by item report\
**So that** I know where each warehouse stands and what sells\
**Priority:** P2\
**Independent test:** The stock report flags items below min; sales by item adds up shipped lines\
**Acceptance Scenarios:** see ### US-17.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The supplier report MUST show, for a warehouse and date range, every received order line where received ≠ ordered, plus a summary per supplier: orders, lines short, units ordered, units received, and **% filled = received ÷ ordered**.
- **FR-002:** The **short picks report** MUST list, for a warehouse and date range, every order line picked short (order, store, item, ordered, picked, short), plus a summary per item: times short, units short, and the item's current min and max.
- **FR-003:** The **sales by store report** MUST show, for a warehouse and date range, each store's number of shipped orders, units shipped, and sales total (shipped quantity × line price).
- **FR-004:** The **delivery problems report** MUST list, for a warehouse and date range, every line delivered short (order, store, driver, item, shipped, delivered, difference, reason), plus a summary per driver: lines short, units short, and a count for each reason.
- **FR-005:** The **stock status report** MUST list each stocked item in a warehouse with on hand, on order, committed, available, min, max, below min, and **value = on hand × (primary supplier's case cost ÷ units per case)**. It can show only below-min items. Totals: item count, below-min count, total value.
- **FR-006:** The **sales by item report** MUST show, for a warehouse and date range, each item's units shipped, number of orders, and sales total (from shipped store orders, Feature 14).
- **FR-007:** All six reports are for Manager and Office Staff. Non-managers only see their own warehouse.

---

## Success Criteria

- **SC-1:** Every Gherkin scenario has at least one automated test before merge.
- **SC-2:** The stock status report for 10,000 items loads in under 5 seconds.

---

## Key Entities

- **Supplier Order** — Source of ordered and received units
- **Customer Order** — Source of short picks and shipped sales
- **Delivery** — Source of lines delivered short
- **Inventory Record** — Source of on hand, min, max, and value

---

## Data Model Requirements

This feature stores no data. Reports are read-only and use these tables:

| Table | Owner | Used for |
|---|---|---|
| `supplier_orders, supplier_order_lines` | Feature 10, Feature 11 | Supplier report |
| `customer_orders, customer_order_lines` | Feature 12, Feature 13, Feature 14 | Short picks, sales by store, sales by item |
| `deliveries, customer_order_lines` | Feature 15 | Delivery problems |
| `inventory, items, supplier_items` | Feature 9, Feature 6 | Stock status |

---

## Gherkin AC

### US-17.1 — See which suppliers short us



#### Scenario: Supplier report shows short lines and % filled

- **Given** in "WH1" this month, "S100" orders were received: "PO-000118" (4 of 4 cases, 24 per case) and "PO-000121" (2 of 5 cases, 12 per case)
- **When** the manager runs the supplier report for "WH1" for this month
- **Then** one line is listed: "PO-000121" ordered 60, received 24, difference -36
- **And** "S100" shows units ordered 156, units received 120, 76.9% filled



### US-17.2 — See what we ran out of and what stores bought



#### Scenario: Short picks report groups by item

- **Given** this month "CH-1005" was picked short on 3 orders by 24, 12, and 24 units
- **And** "CH-1005" has min 20 and max 60
- **When** the manager runs the short picks report for "WH1"
- **Then** it lists 3 lines for "CH-1005"
- **And** the summary shows "CH-1005" short 3 times, 60 units, min 20, max 60



#### Scenario: Sales by store adds up shipped orders

- **Given** this month store "C001" had shipped orders of 19.99 and 45.32
- **When** the manager runs sales by store for "WH1"
- **Then** "C001" shows 2 orders and a total of 65.31



### US-17.3 — See delivery problems by driver



#### Scenario: Delivery problems are grouped by driver

- **Given** this month "D7" delivered "SO-000020" with "CH-1001" 0 of 24 units (Damaged) and "SO-000030" with "CH-1002" 4 of 6 units (Missing)
- **When** the manager runs the delivery problems report for "WH1"
- **Then** both lines are listed with their reasons
- **And** "D7" shows 2 lines short, 26 units short, Damaged 1, Missing 1



### US-17.4 — Stock and sales reports



#### Scenario: Stock status shows numbers, flag, and value

- **Given** "CH-1001" (case cost 14.40, 24 per case) in "WH1" has on hand 48, on order 0, committed 10, min 50, max 100
- **When** the manager runs the stock status report for "WH1"
- **Then** "CH-1001" shows available 38, below min, and value 28.80



#### Scenario: Sales by item adds up shipped lines

- **Given** this month "SO-000020" shipped 1 case of "CH-1001" at 19.99, and "SO-000031" shipped 2 cases at 19.99 and 6 each at 0.89
- **When** the manager runs sales by item for "WH1"
- **Then** "CH-1001" shows 78 units, 2 orders, and a total of 65.31



---

## Data Ownership

| Data | Owner | This feature | Notes |
|---|---|---|---|
| Supplier Order, Supplier Order Line | [Feature 10 — Supplier Order Creation](feature-10-supplier-order-creation.md) | Reads | Received lines for the supplier report. |
| Customer Order, Customer Order Line | [Feature 12 — Store Order Entry](feature-12-store-order-entry.md) | Reads | Short picks, sales by store, and sales by item. |
| Delivery | [Feature 15 — Store Order Delivery](feature-15-store-order-delivery.md) | Reads | Delivery problems report. |
| Inventory Record | [Feature 9 — Inventory Maintenance](feature-09-inventory-maintenance.md) | Reads | Stock status report. |

---

## Screen Requirements

The screens come from the Figma Warehouse – Screens page. Each screen is shown full size in its section below the table.

| Screen | Name | Device | Purpose | Screens | Stories |
|---|---|---|---|---|---|
| SCR-17.1 | Report – Supplier Fill | Desktop | Ordered against received for each supplier. | [K1 Reports](../docs/ui/images/70-Reports.png)<br>[U1 Supplier fill report](../docs/ui/images/71-Supplier-fill-report.png) | US-17.1 |
| SCR-17.2 | Report – Short Picks | Desktop | Every line picked short, with a summary per item. | [U2 Short picks report](../docs/ui/images/72-Short-picks-report.png) | US-17.2 |
| SCR-17.3 | Report – Sales by Store | Desktop | Shipped orders, units, and sales for each store. | [U3 Sales by store report](../docs/ui/images/73-Sales-by-store-report.png) | US-17.2 |
| SCR-17.4 | Report – Delivery Problems | Desktop | Lines delivered short, grouped by driver. | [U4 Delivery problems report](../docs/ui/images/74-Delivery-problems-report.png) | US-17.3 |
| SCR-17.5 | Report – Stock Status | Desktop | Stock against min/max, with value. | [U5 Stock status report](../docs/ui/images/75-Stock-status-report.png) | US-17.4 |
| SCR-17.6 | Report – Sales by Item | Desktop | Units shipped and sales for each item. | [U6 Sales by item report](../docs/ui/images/76-Sales-by-item-report.png) | US-17.4 |

### SCR-17.1 — Report – Supplier Fill

**Device:** Desktop. **Purpose:** Ordered against received for each supplier.

- Filters: Warehouse, Date range.
- Short lines and a summary per supplier: Orders, Lines short, Units ordered, Units received, % filled.

#### Reports Screen

![Reports Screen](../docs/ui/images/70-Reports.png)

#### Supplier fill report Screen

![Supplier fill report Screen](../docs/ui/images/71-Supplier-fill-report.png)

### SCR-17.2 — Report – Short Picks

**Device:** Desktop. **Purpose:** Every line picked short, with a summary per item.

- Lines: Order, Store, Item, Ordered, Picked, Short.
- Summary per item: Times short, Units short, Min, Max.

#### Short picks report Screen

![Short picks report Screen](../docs/ui/images/72-Short-picks-report.png)

### SCR-17.3 — Report – Sales by Store

**Device:** Desktop. **Purpose:** Shipped orders, units, and sales for each store.

- Columns: Store, Shipped orders, Units shipped, Sales total.

#### Sales by store report Screen

![Sales by store report Screen](../docs/ui/images/73-Sales-by-store-report.png)

### SCR-17.4 — Report – Delivery Problems

**Device:** Desktop. **Purpose:** Lines delivered short, grouped by driver.

- Lines: Order, Store, Driver, Item, Shipped, Delivered, Difference, Reason.
- Summary per driver: Lines short, Units short, count per reason.

#### Delivery problems report Screen

![Delivery problems report Screen](../docs/ui/images/74-Delivery-problems-report.png)

### SCR-17.5 — Report – Stock Status

**Device:** Desktop. **Purpose:** Stock against min/max, with value.

- Columns: Item, On hand, On order, Committed, Available, Min, Max, Below min, Value.
- Filter: Below min only. Totals: Items, Below min, Total value.

#### Stock status report Screen

![Stock status report Screen](../docs/ui/images/75-Stock-status-report.png)

### SCR-17.6 — Report – Sales by Item

**Device:** Desktop. **Purpose:** Units shipped and sales for each item.

- Columns: Item, Units shipped, Orders, Sales total.

#### Sales by item report Screen

![Sales by item report Screen](../docs/ui/images/76-Sales-by-item-report.png)
