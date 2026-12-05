# ADR-008: Run the reorder check after every stock change

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Features 9, 10, 11, 12, 14, 16

## Context

Feature 10 reorders an item automatically when its stock gets low. Stock changes in many features.

## Decision

- One function, `checkReorder(itemId, warehouseId)`, in the Feature 10 module.
- It runs in the same request after every change to on hand, on order, committed, min or max.
- Because draft lines count as on order, running it twice in a row never orders the same item twice (Feature 10 FR-009).

## Alternatives considered

- **A nightly job that checks all items:** simpler, but orders would be a day late.
- **Database triggers:** hidden from the code and hard to test.

## Consequences

- Each feature that changes stock calls `checkReorder` after its change.
- The reorder rule is tested in one place.

---

[Back to the ADR index](README.md)
