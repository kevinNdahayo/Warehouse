# ADR-005: Change stock only through stock history entries

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Features 9, 11, 14, 16

## Context

On hand changes when stock is stocked, received, shipped, adjusted or counted. If any feature could type over the on hand number, we could not explain where stock went.

## Decision

- On hand only changes through a **stock history entry** (Starting, Adjustment, Received, Shipped), owned by Feature 16.
- Features 9, 11 and 14 call one stock service in Feature 16 to post entries. The service writes the entry and the new quantity in the same transaction.
- History entries are never changed or deleted. Mistakes are fixed with a new adjustment.
- The service refuses any entry that would make a location go below 0 (`409 NOT_ENOUGH_STOCK`).

## Alternatives considered

- **Each feature updates the quantity itself:** simpler at first, but there is no history and no single place to stop negative stock.

## Consequences

- For every inventory record, on hand equals the sum of its history entries (Feature 16 SC-2).
- Every stock change can be traced to a person, a time and an order.
- After each entry, the reorder check runs (ADR-008).

---

[Back to the ADR index](README.md)
