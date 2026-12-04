# ADR-007: Records are never deleted

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Features 4–9

## Context

Past orders, deliveries and stock history point to employees, suppliers, items, customers and routes. Deleting them would break that history.

## Decision

- The API has no `DELETE` endpoints for business records.
- Employees are marked **inactive** to stop them from logging in (Feature 4).
- The company cannot be added or deleted (Feature 2). Orders are cancelled with a reason, not deleted.

## Alternatives considered

- **Hard delete:** keeps tables small, but loses history.
- **Soft delete with an inactive flag on every record:** more flexible, but more rules to test than this version needs.

## Consequences

- History and reports always find the records they point to.
- Lists may grow over time, so they are paged (ADR-003).

---

[Back to the ADR index](README.md)
