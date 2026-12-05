# ADR-010: Save the price on each order line

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Features 6, 10, 12, 17

## Context

Item prices and supplier case costs change over time (Feature 6 FR-008). Old orders and reports must keep the price that was used.

## Decision

- Item prices are stored with an effective date. A change adds a new price row.
- When a line is added to a customer order, the case price or unit price at that time is saved on the line. Supplier order lines save the case cost.
- Reports use the prices saved on the lines.

## Alternatives considered

- **Look up the current price when needed:** old orders and reports would change when a price changes.

## Consequences

- Line prices never change after they are typed in (Feature 12 SC-3).
- Sales reports match what was on each order.

---

[Back to the ADR index](README.md)
