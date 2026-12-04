# Quality attributes

App-wide quality targets for the **Warehouse** system, one row per quality. The detailed codes are in [nfr.md](nfr.md).

**Policy:** Feature specs say what to build. This table says how good the system should be. Only **Accepted** rows limit the build. **Deferred** rows are the quality backlog.

**Assumed size:** 1 company, 1 to 3 warehouses, 10,000 items, 50 users at the same time, about 500 customer orders and 100 supplier orders per month.

## Status values

| Status | Meaning |
|---|---|
| **Accepted** | In force. Do not make it worse. |
| **Deferred** | Written down, but not required yet |

---

## Attribute table

| Attribute | Target | Approach | How we verify | Status | Links |
|---|---|---|---|---|---|
| **Usability** | Office screens at **1280 px**; handheld screens at **360 px** with tap targets **≥ 44 px**; My Route on a phone with **≤ 3 taps** to confirm; order entry by keyboard only; errors in plain words next to the field | Vuetify responsive layout; large buttons; scan field focused on open | Manual checks on each device; tap count | Accepted | NFR-U1 to U5 |
| **Performance** | Normal requests **< 1 s**; find item **< 1 s** with 10,000 items; reports **< 5 s** | Indexes; paging; query tuning | Load test at the assumed size | Accepted | NFR-P1 to P3 |
| **Security** | HTTPS only; salted password hashes; session ends after **8 h** idle; role checked on **every** endpoint; non-managers only see their home warehouse; passwords never shown or logged | Server session; role and warehouse checks on the server; prepared statements | Role and scope tests for each endpoint; tests with bad input; log review | Accepted | NFR-S1 to S5; [ADR-006](../adr/0006-sign-in-roles-and-warehouse-scope.md) |
| **Data integrity** | Multi-record changes **all succeed or all fail**; on hand = sum of history and never negative; records never deleted; line prices never change | Database transactions; one stock service; no DELETE endpoints | Tests with forced failures; Gherkin scenarios | Accepted | NFR-D1 to D3; [ADR-005](../adr/0005-stock-history-entries.md), [ADR-007](../adr/0007-records-are-never-deleted.md), [ADR-010](../adr/0010-prices-saved-on-order-lines.md) |
| **Audit** | **100%** of stock changes have a history entry with who, when and why | Stock history entry | Check the history after each action | Accepted | NFR-A1 |
| **Reliability** | **≥ 99%** available 06:00–20:00; daily backup; at most one supplier order email per day | Monitoring; MySQL backup; scheduled email job | Uptime report; restore test; Gherkin scenarios | Accepted | NFR-R1 to R3; [ADR-009](../adr/0009-scheduled-supplier-order-email.md) |
| **Maintainability** | **100%** of Gherkin scenarios automated; module boundaries kept | API tests in the build; architecture test | Build result | Accepted | NFR-M1, M2; [ADR-001](../adr/0001-modular-monolith.md), [ADR-013](../adr/0013-test-strategy.md) |
| **Compatibility** | Current and previous Chrome, Edge and Safari | Standard web features only | Manual check | Accepted | NFR-C1 |
| **Offline use** | Handhelds keep working when Wi-Fi drops | — | — | Deferred | Not required in this version |
