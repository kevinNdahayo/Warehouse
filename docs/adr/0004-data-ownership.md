# ADR-004: Each piece of data has one owning feature

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** All features

## Context

Several features read and change the same records. For example, picking, shipping and delivery all change a customer order.

## Decision

- Each table belongs to exactly one feature. The **Data Ownership** section of each feature says which data it owns, reads or updates.
- Only the owning module writes to its tables. Other features change that data by calling the owner's module functions (listed under "Calls to other features" in each API Requirements section).
- Reading another feature's data for a report or a screen also goes through the owner's functions or a read-only view.

## Alternatives considered

- **Any module can read and write any table:** fast, but rules such as "on hand only changes through a history entry" can be skipped by mistake.

## Consequences

- Business rules live in one place.
- A change to a table only affects one module.
- An architecture test checks that no module touches another module's tables (NFR-M2).

---

[Back to the ADR index](README.md)
