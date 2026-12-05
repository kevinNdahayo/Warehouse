# ADR-001: Use a modular monolith

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** All features

## Context

The Warehouse system has 17 features, a small team, and one company with a few warehouses. Many features work on the same data, for example receiving, shipping and adjustments all change stock.

## Decision

- Build **one** Warehouse API (Node, Express) and **one** Warehouse UI (Vue, Vuetify), with one MySQL database. See the [C4 diagrams](../arch_diagrams/README.md).
- Inside the API, each feature is its own module (folder) with its routes, rules and data access: `auth`, `company`, `warehouses`, `employees`, `suppliers`, `items`, `customers`, `routes`, `inventory`, `supplier-orders`, `receiving`, `customer-orders`, `picking`, `shipping`, `deliveries`, `stock`, `reports`.
- A module calls another module through its exported functions, never by reading the other module's tables (see ADR-004).

## Alternatives considered

- **Microservices:** each feature could be deployed alone, but that adds network calls, more servers, and harder multi-record transactions for a small system.
- **One big module with no boundaries:** fastest to start, but any change can break any feature.

## Consequences

- One deployment on one AWS EC2 server.
- Multi-record changes (receive, ship) can use one database transaction.
- Module boundaries must be kept by code review and an architecture test.

---

[Back to the ADR index](README.md)
